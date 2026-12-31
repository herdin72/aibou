# Pre-Launch Testing Checklist for a Small Public API

For a small team launching a public API. Work top-down: the must-fix section blocks launch; the rest is ordered by risk.

## Must fix before launch

- [ ] No endpoint returns another user's data when called with a different user's token (IDOR check on every `/{id}` route).
- [ ] Unauthenticated calls to protected endpoints return `401`, never `200` or `500`.
- [ ] Rate limiting is active on auth and write endpoints, and returns `429` with `Retry-After`.
- [ ] Malformed/oversized input returns `4xx` with a clean error body — no stack traces, SQL errors, or internal paths.
- [ ] A database or third-party outage returns a controlled `503`, not a hang or a crash loop.
- [ ] You can roll back the deploy and restore the database from backup, and you have actually timed both.
- [ ] Alerts fire to a human (not just a dashboard) for 5xx spikes and failed health checks.
- [ ] Smoke tests for the top endpoints pass against production config, not only staging.

## 1. Authentication and authorization

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Call each protected endpoint with no token, an expired token, and a revoked token | Broken auth is the most common launch-day breach | Pass: all return `401`. Fail: any returns data |
| Call user A's resources (`GET /users/{A}/...`) with user B's valid token | IDOR leaks private data even with working login | Pass: `403` or `404` on every route. Fail: any `200` with A's data |
| Try admin-only endpoints with a normal user token | Privilege escalation | Pass: `403`. Fail: any admin action succeeds |
| Check tokens/secrets never appear in URLs, logs, or error bodies | Leaked keys get scraped within hours of launch | Pass: grep of logs/responses finds no secrets |

## 2. Rate limits and abuse protection

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Hammer login / password-reset endpoints from one IP | Credential stuffing and account takeover | Pass: throttled/locked after a small number of failures, `429` returned |
| Exceed the documented per-key quota on a normal endpoint | One abusive client must not starve everyone else | Pass: `429` + `Retry-After`; other keys unaffected |
| Send very large payloads and slow/partial requests | Cheap denial-of-service against a small team | Pass: rejected with `413`/timeout; server stays responsive |
| Check CORS allows only intended origins (if browser clients exist) | Wildcard CORS exposes authenticated responses | Pass: only allow-listed origins reflected |

## 3. Input validation and error handling

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Wrong types, missing required fields, negative/huge numbers, invalid enum values | Bad input should never reach the database or crash a handler | Pass: `400` with field-level message. Fail: any `500` |
| SQL/NoSQL injection strings and `../` path traversal in IDs and search fields | Classic, still-exploited holes | Pass: treated as literal values, `400`/`404`, no data returned |
| Duplicate create (same idempotency key / same unique field twice) | Retries from real clients will double-charge/double-create | Pass: second call returns the original result or `409`, no duplicate row |
| Error response shape is consistent (`code`, `message`, request id) across endpoints | Clients code against your errors; inconsistency breaks them | Pass: every sampled error matches the documented schema |

## 4. Database and third-party dependency failures

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Stop/pause the database in staging; call read and write endpoints | Launch traffic finds the failure you didn't rehearse | Pass: fast `503`, no partial writes, recovery automatic when DB returns |
| Make each third-party API time out or return `500` (mock or block egress) | A vendor outage must not cascade into your outage | Pass: your API degrades gracefully (cached/fallback/`503`), timeouts are bounded (seconds, not minutes) |
| Kill a worker mid-request / mid-transaction | Deploys and crashes happen during launch week | Pass: no half-written records; transaction rolled back or completed |
| Connection-pool exhaustion: hold many slow queries, then call a normal endpoint | Small APIs die by pool starvation, not CPU | Pass: normal endpoint still answers or fails fast with `503`, recovers after |

## 5. Logging, monitoring, and alerting

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Trigger a `500` and find it in logs by request id within a minute | You cannot fix what you cannot find | Pass: one search finds the full trace; no secrets/PII in the log line |
| Health endpoint reflects real dependencies (DB, critical vendors), not just "process up" | Load balancers route to dead instances otherwise | Pass: health fails when DB is down, recovers when back |
| Force an error spike and confirm an alert reaches a named human | Dashboards don't wake anyone up | Pass: alert delivered in minutes, with a link to the failing endpoint |
| Dashboards show request rate, error rate, and p95 latency per endpoint | Baseline before launch makes launch-day anomalies obvious | Pass: all three visible and updating |

## 6. Backup and rollback readiness

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Restore the latest backup into a scratch database and run smoke tests on it | Untested backups are not backups | Pass: restore completes, data present, time recorded |
| Roll back to the previous release in staging (or production, off-peak) | A bad launch deploy needs an exit in minutes | Pass: rollback works without manual DB surgery; time recorded |
| Check migrations are backward-compatible (old code runs on new schema) | Rollback is useless if old code can't read new data | Pass: previous version serves traffic on migrated schema |
| Confirm who can deploy/rollback and that credentials work today | Access discovered missing during an incident is too late | Pass: named person + backup both verified |

## 7. Documentation accuracy

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Run every documented example (curl/code) exactly as written against staging/production | First users copy-paste; broken examples read as a broken API | Pass: every example returns the documented status and shape |
| Verify auth instructions, base URL, versioning, and rate-limit numbers match reality | Wrong limits/URLs generate support load on day one | Pass: no mismatches; `429` behavior documented |
| Document error codes, pagination, and idempotency behavior | Undocumented behavior becomes a breaking change later | Pass: each is described with an example |
| Changelog/version policy states what counts as a breaking change | Sets expectations before external users depend on you | Pass: policy published where developers will find it |

## 8. Smoke tests for the most important endpoints

| What to test | Why it matters | Pass / fail |
|---|---|---|
| Automated happy-path test for each top endpoint (auth, create, read, update, delete, list) | Catches deploy/config breakage in minutes, not user reports | Pass: suite green against production config; runs on every deploy |
| One full user journey end-to-end (sign up → key → first call → result) | Individual endpoints can pass while the journey fails | Pass: journey completes with a fresh account |
| Check p95 latency of top endpoints under modest load (e.g. 2–5× expected launch traffic) | Launch spikes are when slow endpoints fall over | Pass: p95 within your stated budget, error rate near zero |
| Synthetic monitor hits a read-only endpoint every few minutes from outside your network | Detects DNS/TLS/cert outages your internal checks miss | Pass: monitor green; a forced failure pages a human |

## Sign-off

- [ ] Every must-fix item passes, or a named owner has accepted the risk in writing.
- [ ] Known limitations are documented for external users.
- [ ] On-call human for launch day is named, with rollback steps at hand.
