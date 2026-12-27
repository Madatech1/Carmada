# CARMADA — Public Booking Tracking Security Design Proposal v1.0

**Document Type:** Pre-implementation security and technical design proposal  
**Version:** 1.0  
**Status:** Proposed — owner review required; no schema, implementation, or deployment authorization  
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1` after merged PR #28  
**Authorities:** Business Rules v1.3.5, Decision Register v2.5 (DEC-044), Technical Design Readiness Audit v1.2 §6, Laravel configuration currently in repository

---

## 1. Purpose and decision boundary

This document closes the design analysis for public booking tracking verification before implementation. It focuses on the abuse boundary, rolling-window correctness, atomic enforcement, privacy-safe identity, shared persistence, and scoped tracking access.

This is a technical proposal only. It does not amend approved business policy, approve a database schema, authorize migrations/SQL, select a production cache service, or claim that tracking has been implemented.

### 1.1 Approved policy — unchanged

- Verification requires booking code plus WhatsApp value.
- Five failed attempts within a rolling 15-minute window trigger a block.
- The block lasts 7 days (168 hours) from imposition and expires automatically.
- Attempts during an active block do not extend or reset the block.
- Failure responses must not disclose whether the booking code or WhatsApp value was incorrect.
- MVP does not use OTP, SMS, or WhatsApp API.
- Public tracking must not expose protected personal, payment, or document information.

### 1.2 Decisions not made by this document

The following remain subject to owner approval before implementation:
1. Exact lockout identity scope and its interaction with network-level abuse controls.
2. Persistence mechanism and any new physical schema.
3. Canonical phone normalization library/rules and treatment of legacy/nonstandard stored numbers.
4. Successful-verification counter semantics.
5. Tracking-session lifetime, revocation, and renewal policy.
6. Trusted-proxy and client-IP extraction configuration for deployment.

---

## 2. Repository facts verified

At the baseline named above:

- `.env.example` sets `CACHE_STORE=database` and `SESSION_DRIVER=database`.
- `config/cache.php` supports database and Redis stores; its default is the `CACHE_STORE` environment value, falling back to `database`.
- The standard Laravel cache migration exists at `database/migrations/0001_01_01_000001_create_cache_table.php`.
- Redis connection configuration exists, but repository configuration alone does not prove a Redis service is provisioned, reachable, monitored, or shared across production workers.
- `composer.json` requires Laravel `^13.17`; no phone-number normalization dependency is declared in the inspected manifest.
- The inspected migration directory contains only the three standard Laravel migrations (users, cache, jobs). No Carmada tracking/rate-limit schema is present in that directory.
- The inspected `routes/web.php` is still minimal; no public tracking route implementation was found in that file.
- No open pull requests were present when this proposal branch was started.

These are repository observations, not proof about uninspected deployment infrastructure or local uncommitted work.

---

## 3. Threat model and key design correction

### 3.1 Risks in a naive key

A counter keyed only by a booking-code digest can let someone who knows or guesses a booking code impose a seven-day block on the legitimate customer. A counter keyed only by IP/network can let unrelated customers behind the same NAT or network interfere with one another.

A composite identity reduces both risks, but it does not eliminate them:
- A shared public IP can still cause collateral lockout for users behind the same NAT.
- A changing IP/network can let a determined attacker distribute attempts across buckets.
- A broad network prefix can increase collateral lockout.
- Trusting arbitrary forwarded-IP headers lets clients forge the network identity.

Therefore, the seven-day lockout must not be interpreted as a global booking-level ban until its scope is explicitly approved.

### 3.2 Recommended separation of controls

**Primary seven-day verification block (proposed):**
- Scope the block to a composite, privacy-preserving attempt identity derived from the normalized booking-code input and a trusted client/network bucket.
- Do not key the seven-day block on booking code alone.
- Do not key the seven-day block on IP/network alone.
- Do not expose the identity or lockout reason to the customer.

**Secondary abuse control (proposed, policy/configuration still required):**
- Add an independent network-level request throttle to reduce distributed guessing and bucket rotation.
- This control must not silently create or extend the seven-day booking-verification block.
- Its thresholds, response behavior, and operational exemptions must be specified separately before implementation.

The composite identity is the safer interpretation of the existing audit proposal, but its exact network bucket granularity remains an explicit decision. Do not choose IPv4 /24, IPv6 /64, full IP, or another prefix without reviewing NAT collateral, IPv6 privacy addressing, proxy topology, and hosting behavior.

---

## 4. Recommended persistence and atomicity

### 4.1 Recommendation

For the current project baseline, prefer a **PostgreSQL-backed dedicated attempt ledger** over assuming that the generic Laravel cache counter is sufficient.

Reasons:
1. PostgreSQL is the project's approved primary database and is already a required deployment dependency.
2. The policy is a true rolling window; correctness requires evaluating individual failure timestamps or an equivalent exact sliding-window representation.
3. The fifth failure and block creation must be serialized for one attempt identity.
4. A dedicated ledger can make failure events, block creation, and audit behavior explicit and testable.
5. No provisioned Redis deployment has been verified. Redis remains a valid future option if it is deliberately provisioned and its atomic script/availability/operations are tested.

This recommendation does **not** mean that a new table is approved. A schema proposal and migration authorization must be reviewed separately.

### 4.2 Why a generic cache counter is not enough by itself

A generic counter with a 15-minute TTL commonly behaves like a counter anchored to its first increment, not necessarily an exact rolling window of the most recent 15 minutes. Also, a sequence such as read count → increment → check threshold → set block can race when multiple requests execute concurrently.

Laravel's database cache store being configured does not by itself prove that a multi-step rate-limit state transition is atomic. Do not rely on a series of cache calls as the sole correctness boundary for the five-failure rule.

A Redis design could be correct using one atomic server-side operation (for example, a sorted-set sliding window plus block key), but only after Redis availability, shared topology, persistence/eviction behavior, failover, and operational monitoring are approved and tested.

### 4.3 Candidate PostgreSQL ledger model (logical only)

Candidate records, not approved physical schema:

**Attempt identity/bucket**
- Keyed digest of the normalized booking-code input plus the approved privacy-preserving client/network bucket.
- HMAC key version identifier.
- Optional `blocked_until` timestamp.
- Created/updated timestamps.

**Failure event**
- Attempt bucket reference.
- Server-generated `failed_at` timestamp.
- No raw booking code, WhatsApp number, IP address, or submitted credential.
- Indexed by bucket and failure timestamp.

The attempt events are necessary to evaluate the exact rolling 15-minute interval. A single `failure_count` plus `window_started_at` is not an exact sliding window and must not be described as one.

Potential physical implementation may use a bucket parent row plus append-only failure-event rows. Exact table names, FK behavior, indexes, retention, and constraints require a separate database design review.

### 4.4 Atomic request algorithm

Within one short database transaction for the composite attempt identity:

1. Canonicalize input before deriving the identity. Reject malformed values through the same generic customer-facing failure path.
2. Derive the keyed attempt identity; never persist raw credentials or raw network address as a rate-limit key.
3. Ensure the bucket parent exists using a concurrency-safe insert/upsert pattern.
4. Lock the bucket parent row with `SELECT ... FOR UPDATE`.
5. Read the authoritative server time once for the decision.
6. If `blocked_until > now`, return the generic blocked/failure result without appending a failure event and without changing `blocked_until`.
7. If the block has expired, treat it as inactive. Do not extend it based on the blocked requests that occurred during the block.
8. For a failed verification, append one server-timestamped failure event.
9. Count events for this bucket where `failed_at > now - 15 minutes` and `failed_at <= now`.
10. If the count reaches five, set `blocked_until = now + 168 hours` exactly once in the same transaction.
11. Commit before returning the generic response.
12. For a successful verification, do not mutate failure/block state until success-clearing semantics are explicitly approved.

The parent-row lock serializes requests for one bucket. The fifth failure and block timestamp must be committed atomically. Requests for unrelated buckets must not block one another.

The exact interval boundary convention (strictly greater than vs greater-than-or-equal to the 15-minute cutoff) must be fixed in implementation tests and documented consistently. The block expiry boundary is inactive at `now >= blocked_until`.

### 4.5 Failure-safe behavior

- If the persistence store is unavailable, do not silently bypass the lockout and continue verification without protection.
- Fail closed for the verification operation with a generic temporary-unavailable response; do not misreport the customer as blocked or as having entered incorrect details.
- Emit an operational alert without logging credentials or raw personal values.
- Do not hold database locks while performing external calls, file operations, or notification delivery.

---

## 5. Privacy-safe identity and credential handling

### 5.1 Booking-code identity

- Normalize booking-code input according to the eventual booking-code format contract (case, separators, whitespace).
- Derive a keyed HMAC digest using a dedicated secret distinct from `APP_KEY` where practical.
- Keep the secret outside source control and database rows.
- Include a key-version identifier so rotation can be planned.
- Never log or store the raw submitted code in rate-limit records, application logs, analytics, exception context, or tracing spans.

### 5.2 Client/network bucket

- Determine the client address only from the web server/proxy chain explicitly configured as trusted.
- Ignore client-supplied forwarded headers from untrusted sources.
- Canonicalize the address before deriving its keyed digest.
- Do not persist raw IP addresses in the rate-limit ledger.
- Decide prefix granularity only after reviewing hosting, reverse proxies, IPv6 behavior, and shared-network collateral.
- Avoid storing user-agent strings or other high-entropy fingerprinting data as a substitute for a defensible identity policy.

### 5.3 WhatsApp value

- Normalize submitted and stored values to the same canonical format before comparison.
- Do not place raw WhatsApp values in rate-limit keys or logs.
- Prefer comparing a keyed digest of the normalized value, with constant-time comparison (for example, PHP `hash_equals`) where applicable.
- Keep any immutable contact snapshot needed for booking operations under the existing personal-data access controls.
- A normalization failure must not reveal whether the booking code exists.

A phone-number package may be evaluated later, but no dependency is selected by this proposal. The chosen approach must handle Indonesian local/international forms and must not guess country codes for ambiguous legacy values.

---

## 6. Verification response and tracking session

### 6.1 Generic response

The following conditions must have indistinguishable customer-facing failure semantics:
- Unknown booking code.
- Incorrect WhatsApp value.
- Active verification block.
- Malformed input.
- Expired or otherwise non-trackable booking where policy requires non-disclosure.

Use one response structure and avoid revealing which field failed. Avoid promising strict constant-time end-to-end execution; instead prevent obvious response-shape and timing distinctions, avoid early-exit branches that disclose record existence, and test observable behavior.

### 6.2 Successful tracking session

After successful verification:
- Issue an opaque cryptographically random token.
- Persist only a digest of the token.
- Bind it to exactly one booking and the intended public-tracking scope.
- Enforce server-side expiry and revocation.
- Deliver it in a Secure, HttpOnly, SameSite cookie over HTTPS; do not put it in a URL or referrer.
- Re-authorize every tracking endpoint against the stored booking binding and expiry.
- Never treat a public URL or client-provided booking ID as authorization.
- Do not expose internal storage paths or direct evidence-file URLs.

**Unresolved:** session lifetime, idle timeout, renewal, logout/revocation, and whether successful verification clears prior failure events. These values must not be invented in implementation.

---

## 7. Retention and operational maintenance

- Keep failure events only as long as needed to evaluate the rolling window and support narrowly defined security operations.
- Define a short, explicit retention period and scheduled cleanup before production; do not retain raw credentials or raw IP values.
- Keep active block state until expiry; cleanup must not remove an active block.
- Cleanup must be bounded/batched and safe under concurrent verification.
- Record operational metrics as aggregate counts only; do not include booking codes, phone numbers, IP addresses, or token values.
- Monitor store availability, transaction failures, lock waits, unexpected bucket growth, and cleanup failures.
- Document HMAC key rotation and the behavior of active buckets across rotation. Do not invalidate active blocks accidentally during key rotation.

Exact retention duration, cleanup cadence, and key rotation overlap are still pending.

---

## 8. Required test matrix

### 8.1 Policy and time boundaries
- Four failures in the rolling window do not block.
- Fifth failure inside the rolling 15-minute window imposes the block.
- Failures outside the rolling window do not count.
- A failure just inside and just outside the cutoff behaves according to the documented boundary convention.
- Block expires exactly when `now >= blocked_until`.
- Requests during an active block do not append failure events or extend the expiry.
- A new failure after block expiry starts a new rolling window.

### 8.2 Concurrency and shared persistence
- Concurrent requests for one identity cannot pass the fifth-failure threshold without a block.
- Exactly one block timestamp is committed.
- Requests for different identities proceed independently.
- Multiple application workers/processes observe the same block state.
- Database deadlock/serialization failures are bounded and safely retried only where idempotent.
- Store outage fails closed without leaking credentials or claiming a false customer error.
- Cleanup racing with verification cannot remove an active block or corrupt the rolling count.

### 8.3 Identity, privacy, and response
- Equivalent booking-code and phone-number formats normalize consistently.
- Invalid and unknown values produce generic failures.
- HMAC key version changes are handled according to the approved rotation plan.
- Untrusted forwarded headers cannot select an arbitrary client bucket.
- Shared-network scenarios are tested for collateral lockout.
- Network changes and IPv6 privacy-address changes are tested against the chosen identity scope.
- Logs, traces, analytics, and error reports contain no raw booking code, WhatsApp value, IP address, or tracking token.

### 8.4 Tracking-session isolation
- Token is unpredictable and only its digest is stored.
- Token expires and can be revoked.
- Booking A token cannot access Booking B.
- Expired, revoked, malformed, or unknown tokens receive safe generic handling.
- Cookie flags and HTTPS requirements are verified.
- Public responses never include protected personal, payment, document, or internal storage data.

---

## 9. Recommended implementation sequence (after approval)

1. Approve lockout identity scope and secondary network-throttle policy.
2. Approve the persistence architecture and physical schema proposal.
3. Approve phone normalization and trusted-proxy deployment rules.
4. Approve success-clearing and tracking-session lifetime/revocation semantics.
5. Add reviewed PostgreSQL migrations and indexes only after schema authorization.
6. Implement a dedicated verification service with one atomic persistence boundary.
7. Add generic controller responses and scoped tracking-session middleware.
8. Add deterministic time-boundary, concurrency, multi-worker, privacy, and isolation tests.
9. Verify behavior against the actual deployment topology before enabling public tracking.

No implementation step should be marked complete solely because routes or UI render.

---

## 10. Open owner decisions

| ID | Decision required | Recommended direction | Why it remains open |
|---|---|---|---|
| PTD-01 | Seven-day block identity scope | Composite booking-code digest + privacy-preserving trusted client/network bucket | Prevents a booking-code-only global lockout while limiting unrelated users sharing one IP; network granularity still needs threat-model review. |
| PTD-02 | Primary persistence | PostgreSQL-backed atomic attempt ledger | Fits current stack and exact rolling-window semantics; requires a separate physical schema approval. |
| PTD-03 | Secondary network throttle | Separate short-lived network abuse throttle; never silently impose the seven-day booking block | Helps mitigate bucket rotation without changing DEC-044; thresholds and response policy are not approved. |
| PTD-04 | Success semantics | Do not clear failure events until an explicit rule is approved | Prevents an implementation from silently resetting security state. |
| PTD-05 | Tracking session lifetime | Short-lived opaque server-side session with explicit expiry/revocation | Exact duration and renewal behavior are not in the approved business rules. |
| PTD-06 | Network identity | Trusted-proxy-derived canonical address, then keyed digest; prefix granularity chosen after deployment review | Avoids spoofed forwarded headers and unnecessary raw IP retention. |
| PTD-07 | Retention/key rotation | Minimal event retention and versioned HMAC key overlap | Exact operational values and rotation procedure remain undefined. |

---

## 11. Explicit non-claims

This proposal does not claim that:
- Public booking tracking routes, controllers, middleware, or views exist.
- Any Carmada-specific migration or rate-limit ledger exists.
- Redis is provisioned or required.
- Laravel's generic cache counter alone satisfies atomic rolling-window enforcement.
- A phone-number normalization dependency has been installed.
- A tracking token/session has been implemented.
- Any database schema, SQL, migration, deployment change, or customer-facing behavior beyond approved policy has been authorized.

---

## 12. Change history

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-27 | Initial pre-implementation proposal covering threat model, composite lockout identity, exact rolling-window semantics, PostgreSQL atomic-ledger recommendation, privacy boundaries, tracking session, operational controls, tests, and open owner decisions. |
