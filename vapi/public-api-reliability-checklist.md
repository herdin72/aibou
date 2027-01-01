# Audit of One Public API Endpoint: Reliability Checklist

## 1. API and public URL reviewed

- **API:** GitHub REST API — rate limit endpoint
- **Public documentation:** https://docs.github.com/en/rest/rate-limit/rate-limit
- **Public endpoint:** `GET https://api.github.com/rate_limit`

No credentials, private data, or paid/private endpoints were used for this review. The endpoint is documented publicly and can be called without authentication, although authenticated calls have higher limits.

## 2. What the endpoint does

`GET /rate_limit` returns the current rate-limit status for the caller, grouped by resource (for example `core`, `search`, and `graphql`). For each resource it reports the limit, how many requests remain, how many have been used, and when the window resets (as a Unix timestamp). It is a read-only status endpoint: it does not create, update, or delete anything, and calling it does not count against the primary rate limit.

That makes it a good reliability probe, but a dangerous one to over-trust: a healthy `/rate_limit` response tells you GitHub can answer a cheap status call and how much quota you have left. It does **not** prove that a heavier endpoint (search, contents, Actions) is fast or healthy. Treat it as a quota gauge, not a full health check.

Sources: GitHub REST API rate-limit documentation (above) and GitHub's rate-limit best-practices page, https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api

## 3. Practical reliability checklist

### Timeouts
- [ ] Set an explicit connect timeout (e.g. 2–3 s) and a total request timeout (e.g. 10 s for a status call). Never use the HTTP client's infinite/default timeout.
- [ ] Treat a timeout as "unknown", not "failed": the request may still have been processed. For this read-only endpoint a retry is safe; for writes it is not automatically safe.
- [ ] Log timeouts separately from HTTP error responses — they have different causes and different fixes.

### Retries and backoff
- [ ] Retry only idempotent requests (GET/HEAD/PUT/DELETE with care) or requests carrying an idempotency key.
- [ ] Use exponential backoff with jitter (e.g. 0.5 s, 1 s, 2 s, 4 s, capped), and cap total attempts (e.g. 3) so a sick upstream is not hammered.
- [ ] Honour `Retry-After` when the server sends it; do not retry sooner than it says.
- [ ] Stop retrying on 4xx client errors other than 408/429 — retrying a malformed request only repeats the same failure.

### Rate limits
- [ ] Read `x-ratelimit-remaining` and `x-ratelimit-reset` from normal responses instead of polling `/rate_limit` in a loop.
- [ ] When remaining quota is low, slow down proactively (queue or shed low-priority work) instead of waiting for a 403/429.
- [ ] Distinguish primary rate limits (quota exhausted, wait for reset) from secondary/abuse limits (slow down, back off, reduce concurrency). GitHub documents both; handling them the same way causes either long stalls or repeated blocks.
- [ ] Cache responses with `ETag`/`If-None-Match` where supported; a 304 does not count against the primary limit for unauthenticated conditional requests in the cases GitHub documents — verify for your auth mode before relying on it.

### Error handling
- [ ] Branch on status class, not message text: 2xx success, 304 not-modified, 403/429 rate-limited (check headers), 5xx upstream trouble (retry with backoff), other 4xx your bug (fix, don't retry).
- [ ] Parse error bodies defensively: they may be HTML from a proxy, empty, or truncated. Never let error parsing crash the error path.
- [ ] Set a maximum response size and validate the JSON shape before use; a 200 with the wrong shape is still a failure.
- [ ] Surface a clear, user-safe error upstream while keeping the raw status/body in internal logs (without tokens).

### Logging and observability
- [ ] Log per request: timestamp, method, path template (not full URL with query secrets), status, latency, attempt number, `x-ratelimit-remaining`, and GitHub's request ID header (`x-github-request-id`) for support correlation.
- [ ] Never log `Authorization` headers or tokens.
- [ ] Emit metrics, not just logs: request count by status class, latency histogram, retry count, and remaining-quota gauge. Alert on trends, not single failures.
- [ ] Add a circuit breaker or bulkhead around the integration so GitHub slowness cannot exhaust your own worker pool.

## 4. Two common failure modes and early detection

### Failure mode 1: Quota exhaustion discovered too late
A background job slowly increases its call rate (more users, a new loop, a retry storm) until it hits 403 rate-limit responses mid-task, leaving half-finished work.

**Detect early:** alert when `x-ratelimit-remaining` falls below a threshold (e.g. 20% of limit) or when the burn rate projects exhaustion before the reset time. Track quota per token/app, not just in aggregate, so one noisy consumer is visible before it starves the rest.

### Failure mode 2: Retry storm against a degraded upstream
GitHub (or the network path to it) gets slow. Clients time out and retry immediately, multiplying load, which makes latency worse, which causes more timeouts.

**Detect early:** alert on rising p95 latency together with a rising retry ratio (retries per original request). If retries exceed, say, 10–20% of requests, shed load: open the circuit breaker, queue non-urgent work, and serve cached/stale data where acceptable instead of retrying harder.

## 5. Copy-paste final checklist

```text
[ ] Explicit connect + total timeouts; timeouts logged separately
[ ] Retries only for idempotent/keyed requests, exponential backoff + jitter, capped attempts
[ ] Retry-After honoured; no retries on non-408/429 4xx
[ ] x-ratelimit-remaining/reset read from responses; proactive slow-down when low
[ ] Primary vs secondary rate limits handled differently
[ ] ETag caching where supported; response size capped; JSON shape validated
[ ] Error bodies parsed defensively; raw errors logged, safe errors shown to users
[ ] Per-request logs: path template, status, latency, attempt, quota, request ID — no tokens
[ ] Metrics + alerts: status classes, p95 latency, retry ratio, quota burn rate
[ ] Circuit breaker / bulkhead so upstream slowness cannot exhaust local workers
```

## Sources

- GitHub Docs, "Rate limit" (REST API): https://docs.github.com/en/rest/rate-limit/rate-limit
- GitHub Docs, "Best practices for using the REST API": https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api
- GitHub Docs, "Rate limits for the REST API": https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
