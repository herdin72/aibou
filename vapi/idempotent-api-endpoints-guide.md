# A Practical Guide to Idempotent API Endpoints

For small teams building APIs where clients retry — and clients always retry.

## What idempotency means, and why it matters

An operation is **idempotent** when performing it more than once has the same effect as performing it once. `GET`, `PUT`, and `DELETE` are idempotent by HTTP semantics. `POST` is not: sending `POST /payments` twice normally creates two payments.

That gap is where real money and real data get duplicated. A client sends a request, the network drops the response, and the client cannot tell whether the server processed it. If it does not retry, work is lost. If it retries a plain `POST`, work may happen twice: double charges, duplicate orders, two emails, two shipments.

Idempotency keys close that gap. The client attaches a unique key to one logical operation. The server remembers the key and its result. A retry with the same key returns the original result instead of doing the work again. The client can then retry aggressively and safely.

Rule of thumb: any `POST` that creates something, charges something, or sends something should accept an idempotency key.

## How the client sends the key

- Generate one random, unguessable key per **logical operation** — a UUID v4 is fine. Not per HTTP attempt: retries of the same operation reuse the same key; a new operation gets a new key.
- Send it in a header, conventionally `Idempotency-Key: <uuid>`. (The IETF draft `draft-ietf-httpapi-idempotency-key-header` standardises this header name.)
- Persist the key with the pending operation on the client (database row, outbox record, job payload) **before** the first attempt, so a crash-and-restart retry reuses the same key instead of minting a new one.
- Keep the request body identical across retries of the same key. Changing the body under the same key is a client bug (see below).

```http
POST /payments HTTP/1.1
Host: api.example.com
Content-Type: application/json
Idempotency-Key: 9b2f6c1e-4a7d-4c2f-9e51-2f0a1b3c4d5e
Authorization: Bearer <token>

{"amount": 2500, "currency": "USD", "order_id": "ord_123"}
```

## How the server stores the key and response

Store one record per key, scoped to the caller (account/API key), never globally across tenants:

```text
idempotency_keys
  account_id        -- scope: keys only collide within one account
  key               -- the Idempotency-Key value
  request_hash      -- hash of method + path + canonical body
  status            -- in_progress | completed
  response_status   -- e.g. 201
  response_body     -- exact body to replay
  created_at
  expires_at
  PRIMARY KEY (account_id, key)
```

The flow that avoids race conditions:

1. **Claim the key atomically.** Insert the row with `status = in_progress` relying on the unique constraint. If the insert succeeds, you own the operation. If it conflicts, someone already claimed this key — go to step 4. Do not do a `SELECT` then `INSERT`; two concurrent retries will both pass the select.
2. **Do the work and record the result in the same transaction** where possible: create the payment, then update the key row to `completed` with the response status/body, then commit. If the work and the key record commit together, there is no window where the payment exists but the key does not.
3. **Return the response.**
4. **On a conflicting key:** if `completed`, replay the stored status and body exactly (optionally adding a header like `Idempotency-Replayed: true`). If `in_progress`, either wait briefly and re-check, or return `409 Conflict` with `Retry-After` so the client retries shortly. Never start the work a second time.
5. **On failure of the work itself:** decide deliberately. If the operation definitively failed validation (e.g. `422`), storing and replaying that response is usually correct. If it failed transiently (database down, downstream timeout), delete/release the key so a retry can actually try again — replaying a stored 500 forever makes the key a poison pill.

If the side effect lives outside your database (a payment provider, an email service), pass your idempotency key through to that provider if it supports one (Stripe, for example, accepts its own `Idempotency-Key` header), and record the provider's object ID on your key row as soon as you have it.

## How long to keep keys

- Keep keys at least as long as clients may plausibly retry: **24 hours is a common floor** (Stripe's keys are pruned after at least 24 hours); 48–72 hours is safer for queued/background clients.
- Match retention to your client's maximum retry window plus clock skew, and document it. A key replayed after expiry will be treated as new — clients must know the window.
- Expire with a background job deleting rows past `expires_at`; keep an index on `expires_at` so cleanup stays cheap.
- Do not keep keys forever "just in case": unbounded growth, and stale keys can mask genuine new operations if a client reuses keys badly.

## Same key, different body

This is a client bug and must not silently succeed. Compare the stored `request_hash` with the new request's hash:

- **Same key, same body:** normal retry — replay the stored response.
- **Same key, different body:** return `422 Unprocessable Entity` (some APIs use `409`) with a clear error code such as `idempotency_key_reused_with_different_parameters`. Do not execute the new body, and do not replay the old response as if it matched — either choice hides a bug that will eventually charge the wrong amount.

Hash a canonical form of the body (stable key ordering for JSON) plus method and path, so harmless formatting differences do not trigger false mismatches, while real parameter changes do.

## Worked example

First attempt — processed, but the response is lost in the network:

```http
POST /payments
Idempotency-Key: 9b2f6c1e-4a7d-4c2f-9e51-2f0a1b3c4d5e

{"amount": 2500, "currency": "USD", "order_id": "ord_123"}
```

Retry — same key, same body. The server finds the completed key and replays:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Idempotency-Replayed: true

{"id": "pay_789", "amount": 2500, "currency": "USD",
 "order_id": "ord_123", "status": "succeeded"}
```

No second payment is created; the client gets the original `pay_789`.

Same key, changed amount — rejected:

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{"error": {"code": "idempotency_key_reused_with_different_parameters",
           "message": "This Idempotency-Key was already used with different parameters."}}
```

## Common mistakes

1. **Generating a new key per retry.** The most common client bug; it defeats the entire mechanism. One key per logical operation, persisted before the first attempt.
2. **Check-then-insert races.** `SELECT` for the key, then `INSERT` if absent, lets concurrent retries both execute. Rely on a unique constraint and handle the conflict.
3. **Storing the key after the side effect, in a separate transaction.** A crash between the two leaves an executed operation with no key record; the retry executes again. Commit them together, or claim the key first.
4. **Not scoping keys per account.** Two tenants choosing the same key (e.g. both using an order ID) must not replay each other's responses — that is also a data leak.
5. **Replaying transient 5xx responses.** Store definitive outcomes; release the key on transient failures so retries can succeed.
6. **Accepting keys but ignoring body mismatches.** Same key + different body must be an error, never a silent replay or silent re-execution.
7. **Retention shorter than the client's retry window.** If a queued job can retry after 3 days, 24-hour keys are not enough. Document the window and align both sides.
8. **Using predictable keys as authorisation.** A key is a deduplication token, not a credential. Still authenticate and authorise every request, including replays.
9. **Forgetting non-database side effects.** Emails, webhooks, and provider charges need the same treatment: pass keys downstream or record external IDs immediately.
10. **No observability.** Log key replays, in-progress conflicts, and body-mismatch rejections. A spike in mismatches means a client bug is shipping; a spike in replays may mean your responses are being lost somewhere.

## Minimal implementation checklist

```text
[ ] POST endpoints that create/charge/send accept Idempotency-Key
[ ] Keys scoped per account, unique constraint on (account_id, key)
[ ] Key claimed atomically before work; work + stored response commit together
[ ] Completed key -> exact replay; in-progress -> 409 + Retry-After or brief wait
[ ] Same key + different body hash -> 422, never execute
[ ] Transient failures release the key; definitive failures stored and replayed
[ ] Retention >= client retry window (24h floor), documented, expired by job
[ ] Keys passed through to downstream providers that support them
[ ] Replays/conflicts/mismatches logged and metered
```

## Sources

- IETF HTTPAPI draft, "The Idempotency-Key HTTP Header Field": https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- Stripe Docs, "Idempotent requests": https://docs.stripe.com/api/idempotent_requests
- RFC 9110, HTTP Semantics (method idempotency): https://www.rfc-editor.org/rfc/rfc9110
