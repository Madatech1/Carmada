# CARMADA — Public Booking Tracking Security Design Proposal v1.6

**Document Type:** Pre-implementation security and technical design proposal  
**Version:** 1.6
**Status:** Updated under DEC-049; exact schema, implementation, and production gates remain open
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1` after merged PR #34 (secondary-throttle proposal); DEC-044–DEC-047 remain the decision authorities  
**Authorities:** Decision Register v3.1 (DEC-044–DEC-049); Public Tracking Physical Schema Proposal v1.5

---

## 1. Purpose and decision boundary

This document closes the design analysis for public booking tracking verification before implementation. It focuses on the abuse boundary, rolling-window correctness, atomic enforcement, privacy-safe identity, shared persistence, scoped tracking access, and the approved secondary network throttle.

This document records the directions approved under DEC-045–DEC-049, including the primary/secondary throttle policies, exact rolling-window boundary, cross-throttle accounting, session lifecycle, HMAC construction/rotation, and phone-normalization direction. It does not approve exact physical schema, authorize migrations/SQL, select a production cache service, or claim that tracking has been implemented.

### 1.2 Approved secondary network throttle — DEC-047

- Aggregate only the secondary throttle by canonical IPv4 /24 and IPv6 /64 prefixes.
- Trigger a 15-minute cooldown at 30 failed verifications within a rolling 15-minute window for the same prefix.
- During an active cooldown, do not append failure events for that bucket and do not extend/reset the cooldown.
- Return a generic customer-facing response; never disclose the prefix, counter, threshold, or throttle state.
- Use a separate HMAC purpose/key namespace. Raw IP addresses and prefixes must not be persisted or logged.
- The secondary throttle must not create, clear, shorten, or extend the primary DEC-044 seven-day block.
- Before production activation, execute `PUBLIC_TRACKING_SHARED_NETWORK_IMPACT_VALIDATION_PLAN_v1.1.md`, validate collateral impact on shared NAT/CGNAT, enterprise, school, public Wi-Fi, and IPv6 address-rotation scenarios; document findings and obtain explicit owner acceptance. Unsatisfactory results require a proposed decision revision, not silent parameter changes.

### 1.1 Approved policy — unchanged

- Verification requires booking code plus WhatsApp value.
- Five failed attempts within a rolling 15-minute window trigger a block.
- The block lasts 7 days (168 hours) from imposition and expires automatically.
- Attempts during an active block do not extend or reset the block.
- Failure responses must not disclose whether the booking code or WhatsApp value was incorrect.
- MVP does not use OTP, SMS, or WhatsApp API.
- Public tracking must not expose protected personal, payment, or document information.

### 1.2 Owner-approved technical directions (DEC-045–DEC-046, 2026-12-27)

The Project Owner approved the following directions:

1. Seven-day block identity is composite: normalized booking-code digest plus the full canonical client IP address derived only through trusted proxy configuration. The primary network identity is one address (/32 for IPv4, /128 for IPv6), not a broader subnet. Neither booking code alone nor network alone is the block identity. The address is used only as HMAC input and is never persisted raw.
2. A separate network-level abuse throttle is a distinct defense against bucket rotation. It must not silently create or extend the seven-day DEC-044 block.
3. PostgreSQL is the preferred persistence direction for an exact rolling-window attempt ledger and atomic enforcement.
4. Successful verification does not clear failure events or reset an active block.
5. Successful verification issues an opaque random server-side session bound to one booking; only its digest is stored, with server-side expiry/revocation.
6. Client/network identity is trusted-proxy-derived; raw IP is not persisted in the attempt ledger.
7. Attempt identity uses a dedicated versioned HMAC secret outside source control and database rows; rotation must preserve active blocks.
8. Persistence failure fails closed; verification must not bypass the controls.
9. Raw booking codes, WhatsApp values, IP addresses, verification credentials, and tracking tokens are excluded from logs, analytics, and rate-limit records.

### 1.3 Parameters and physical details still unresolved

The following remain subject to further design review before implementation:
1. Execute the approved shared-network impact validation plan and obtain explicit owner acceptance under DEC-047; policy parameters are approved, but production activation remains gated.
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

The approved seven-day block scope is the composite identity defined by DEC-045/DEC-046: normalized booking-code input plus the full canonical trusted client IP (/32 IPv4, /128 IPv6). It is not a booking-code-only, IP-only, or global booking-level ban.

### 3.2 Recommended separation of controls

**Primary seven-day verification block (approved policy and technical direction; DEC-044–DEC-046):**
- Scope the block to a composite, privacy-preserving identity derived from normalized booking-code input and the full canonical client IP obtained through explicitly trusted proxy configuration (/32 IPv4, /128 IPv6).
- Do not key the seven-day block on booking code alone.
- Do not key the seven-day block on IP/network alone; raw IP is HMAC input only and must never be persisted or logged.
- Do not expose the identity or lockout reason to the customer.

**Secondary abuse control (approved policy; implementation and shared-network validation remain gated):**
- Add an independent network-level request throttle to reduce distributed guessing and bucket rotation.
- This control must not silently create or extend the seven-day booking-verification block.
- Apply DEC-047: aggregate IPv4 /24 and IPv6 /64; trigger at 30 failed verifications in a rolling 15-minute prefix window; impose a 15-minute non-extending cooldown; use a generic response and separate HMAC purpose/key namespace. No operational exemptions are approved.

DEC-046 resolves the primary identity granularity: use the full canonical address (/32 IPv4, /128 IPv6). This reduces collateral blocking across a broad shared subnet compared with /24 or /64 identities. It does not eliminate sharing behind one public IP and may produce a new primary identity when an IPv6 privacy address or client network changes. The independent network-level abuse throttle remains the complementary control under DEC-047. Its policy parameters are approved; physical schema, operational validation, and implementation remain gated.

---

### 3.3 Secondary network throttle — approved policy under DEC-047; validation and implementation gated

The secondary control slows automated guessing that rotates among individual addresses without changing the DEC-044 seven-day composite block. The following parameters are approved by DEC-047; shared-network impact validation remains mandatory before production activation:

| Parameter | Approved value | Reason / boundary |
|---|---|---|
| Aggregation key | IPv4 /24 and IPv6 /64 network prefix | Groups nearby address rotation while avoiding an ISP-wide or larger aggregation. This is separate from the primary /32 and /128 identity. |
| Counted event | Failed public-tracking verification only | Successful requests do not consume the abuse-failure budget. Count one event per completed verification failure, not page loads or unrelated requests. |
| Window | Exact rolling 15 minutes | Consistent with the existing verification-abuse observation horizon and avoids fixed-window boundary bursts. |
| Threshold | 30 failed verifications per prefix/window | A conservative initial ceiling for automated traffic; requires validation against expected legitimate shared-network traffic before production. |
| Temporary cooldown | 15 minutes from the first threshold crossing | Bounded, temporary friction only; not a booking-specific or seven-day block. |
| During cooldown | Do not append failure events and do not extend/reset the cooldown | Prevents attacker traffic from keeping the prefix throttled indefinitely. |
| Customer response | Same generic verification-failure response shape/status; no public throttle reason or Retry-After detail | Avoids disclosing whether a booking exists or which control was activated. Operational metrics may record aggregate throttle activations. |
| Keying/privacy | Separate domain-separated, versioned HMAC over canonical prefix; raw IP/prefix never persisted | Prevents cross-purpose correlation with primary identity digests and avoids raw network data retention. |

**Mandatory validation gate:** /24 and /64 aggregation can affect unrelated customers sharing the same prefix. The approved 30/15-minute threshold and 15-minute cooldown must be validated against expected customer traffic, carrier-grade NAT, office/school Wi-Fi, mobile carrier address allocation, and IPv6 delegation behavior before production activation. Record collateral-impact findings and obtain explicit owner acceptance. Do not widen to /16 or /48 as a quick response to false positives.

**Failure and lifecycle rules:**
- The secondary throttle is independent from the primary composite bucket. It never writes or modifies the primary `blocked_until` state.
- A secondary cooldown is temporary and prefix-scoped. It expires automatically and must not be extended by requests received while active.
- The exact rolling-window event ledger must be atomic across workers. If authoritative persistence is unavailable, fail closed for verification using the existing generic temporary-unavailable behavior.
- Do not create customer/account allowlists or operational exemptions in MVP without a separately reviewed abuse and privacy policy.
- The secondary HMAC purpose/key namespace must be distinct from primary composite identity derivation. Rotation must preserve active cooldowns.
- Prefix canonicalization must be deterministic: mask IPv4 to /24 and IPv6 to /64 only for this secondary key. The primary identity remains full-address /32 or /128.
- Do not count successful verification as a failure and do not clear historical failures on success.

This proposal does not establish a new customer-visible seven-day lockout, does not change DEC-044/DEC-045/DEC-046, and does not authorize schema or implementation.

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

### 4.3 Candidate PostgreSQL ledger model (logical proposal; exact physical schema not approved)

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

**Candidate logical relations for the next physical-design review:**

| Relation (candidate name) | Candidate attributes | Purpose / invariants |
|---|---|---|
| `public_tracking_attempt_buckets` | `id`, unique `identity_digest`, `hmac_key_version`, nullable `blocked_until`, timestamps | One row per composite attempt identity. Parent row is the serialization point. No raw booking code, phone, or IP. |
| `public_tracking_attempt_failures` | `id`, `attempt_bucket_id`, `failed_at` | One event per failed verification. FK to bucket; index by (`attempt_bucket_id`, `failed_at`). No submitted values. |
| `public_tracking_sessions` | `id`, `booking_id`, unique `token_digest`, `expires_at`, nullable `revoked_at`, timestamps | Opaque booking-scoped session. Only token digest is persisted. Session lifetime remains TBD. |

These are logical candidates, not approved table names or DDL. A physical proposal must define deletion/retention behavior, unique/index strategy, FK delete behavior, token-digest algorithm, HMAC rotation overlap, and cleanup concurrency before migration authorization.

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
12. For a successful verification, do not delete failure events or reset an active block. DEC-045 approves no success-based reset.

The parent-row lock serializes requests for one bucket. The fifth failure and block timestamp must be committed atomically. Requests for unrelated buckets must not block one another.

For the candidate algorithm, the rolling window is evaluated as `failed_at > now - 15 minutes` and `failed_at <= now`; this makes the cutoff exclusive. This boundary is a proposed implementation convention and must be explicitly confirmed in the physical-design review and tests. The block expiry boundary is inactive at `now >= blocked_until`. The block expiry boundary is inactive at `now >= blocked_until`.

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

**Unresolved:** session lifetime, idle timeout, renewal, logout/revocation, and the exact revocation triggers. Success-based clearing is not allowed under DEC-045.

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

### 8.5 Detailed case-level specification

Use `PUBLIC_TRACKING_SECURITY_TEST_SPECIFICATION_v1.0.md` as the traceable case-level QA catalogue for the policy and test matrix in this section. The specification distinguishes approved behavior from conditional/blocked cases and does not claim tests have run.

## 9. Recommended implementation sequence (after approval)

1. Review and approve the exact physical tables, columns, indexes, FK/delete behavior, retention, and cleanup rules in the companion Physical Schema Proposal.
2. Resolve network-bucket granularity and validate trusted-proxy configuration against the actual hosting topology.
3. Validate the approved DEC-047 secondary throttle against shared-network and IPv6-rotation scenarios; document false-positive/collateral impact and obtain explicit owner acceptance before production activation. Keep it separate from the seven-day block.
4. Select and validate phone-number normalization and the treatment of ambiguous legacy contact values.
5. Define HMAC secret provisioning, rotation overlap, and emergency rotation procedures.
6. Define tracking-session lifetime, idle timeout, renewal, logout/revocation triggers, and concurrent-session policy.
7. Freeze the rolling-window cutoff convention and finalize deterministic time/concurrency/privacy tests.
8. Obtain separate explicit authorization for PostgreSQL migrations/SQL and application implementation.
9. Only after authorization, implement the atomic verification service, scoped session middleware, and generic public response; test against the actual deployment topology before enabling tracking.

No implementation step should be marked complete solely because routes or UI render.

---

## 10. Open owner decisions

| ID | Decision required | Recommended direction | Why it remains open |
|---|---|---|---|
| PTD-01 | Seven-day block identity scope | **Approved:** composite booking-code digest + full canonical trusted client IP (/32 IPv4, /128 IPv6), per DEC-045/DEC-046 | Trusted proxy deployment configuration remains unresolved. |
| PTD-02 | Primary persistence | **Approved direction:** PostgreSQL-backed atomic attempt ledger | Exact physical schema and migrations remain separately gated. |
| PTD-03 | Secondary network throttle | **Approved by DEC-047:** IPv4 /24 + IPv6 /64; 30 failed verifications per rolling 15 minutes; 15-minute non-extending cooldown; generic response; separate HMAC namespace; no effect on DEC-044 | Shared-network collateral-impact validation and explicit owner acceptance remain mandatory before production activation. |
| PTD-04 | Success semantics | **Approved:** successful verification does not clear failure events or reset a block | No success-based reset. |
| PTD-05 | Tracking session | **Approved direction:** opaque random token, digest-only persistence, one-booking binding, server-side expiry/revocation | Lifetime, idle timeout, renewal, and revocation triggers remain unresolved. |
| PTD-06 | Network identity | **Approved:** trusted-proxy-derived full canonical address (/32 IPv4, /128 IPv6), HMAC input only; no raw IP persisted | Actual trusted proxy list and hosting topology remain unresolved. |
| PTD-07 | Retention/key rotation | **Approved direction:** dedicated versioned HMAC secret; preserve active blocks across rotation; minimal retention | Exact retention, cleanup cadence, secret provisioning, and overlap duration remain unresolved. |

---

## 11. Implementation and authorization gate

The approved directions are sufficient to proceed with a detailed physical-schema proposal and test design. They are not sufficient to run migrations or implement production behavior. Before implementation, separately review and authorize the exact table/column/index/FK design, cleanup/retention, phone normalization, proxy configuration, HMAC key provisioning/rotation, and session lifecycle values. Complete DEC-047 shared-network collateral-impact validation and obtain explicit owner acceptance before production activation.

## 12. Explicit non-claims

This proposal does not claim that:
- Public booking tracking routes, controllers, middleware, or views exist.
- Any Carmada-specific migration or rate-limit ledger exists.
- Redis is provisioned or required.
- Laravel's generic cache counter alone satisfies atomic rolling-window enforcement.
- A phone-number normalization dependency has been installed.
- A tracking token/session has been implemented.
- Any database schema, SQL, migration, deployment change, or customer-facing behavior beyond approved policy has been authorized.

---

## 13. Change history

| Version | Date | Change |
|---|---|---|
| 1.5 | 2026-12-27 | Added traceable case-level security test specification reference; unresolved schema, proxy, HMAC lifecycle, retention, normalization, and session decisions remain gated. |
| 1.4 | 2026-12-27 | Recorded DEC-047 approval of secondary throttle parameters (IPv4 /24, IPv6 /64, 30 failures/15m, 15m non-extending cooldown), independent HMAC namespace and primary-block isolation; added mandatory shared-network impact validation before production activation. |
| 1.3 | 2026-12-27 | Added the secondary network-throttle proposal for owner review; parameters were not yet approved. |
| 1.2 | 2026-12-27 | Incorporated DEC-046: primary composite identity uses full canonical client IP (/32 IPv4, /128 IPv6), HMAC input only with no raw-IP persistence; updated open items and residual IPv6/network-rotation risks. Physical schema and implementation remain gated. |
| 1.1 | 2026-12-27 | Recorded owner-approved DEC-045 technical directions: composite attempt identity, PostgreSQL ledger, separate network throttle, no success reset, opaque booking-scoped session, trusted-proxy identity, versioned HMAC, and fail-closed persistence. Added candidate logical relations; physical schema and implementation remain gated. |
| 1.0 | 2026-12-27 | Initial pre-implementation proposal covering threat model, composite lockout identity, exact rolling-window semantics, PostgreSQL atomic-ledger recommendation, privacy boundaries, tracking session, operational controls, tests, and open owner decisions. |



## DEC-049 owner-approved technical contract amendments

On 2026-12-27 the Project Owner approved all five P0 recommendations. This section is authoritative for the behavior described below and supersedes conflicting candidate/TBD wording in this document only where the same topic is addressed. It does not authorize implementation.

### Rolling-window time
- Active window: event_at > decision_time - 15 minutes AND event_at <= decision_time (exclusive lower boundary, inclusive upper boundary).
- Acquire required serialization locks first, then capture PostgreSQL clock_timestamp() once and reuse that instant for threshold decisions and event timestamps in the transaction.
- Block/cooldown expiry remains inactive at now >= blocked_until.

### Cross-throttle ordering and accounting
1. Check primary DEC-044 block first. If active, return a generic rejection and append no event to either ledger.
2. If primary is inactive, check secondary DEC-047 cooldown. If active, return a generic rejection and append no event to either ledger.
3. Only if both controls are inactive, verify credentials. An actual credential failure appends exactly one event to each independent ledger atomically; evaluate thresholds independently.
4. Valid credentials append no failure events and do not clear/reset existing state.

### Session lifecycle
- Booking-scoped opaque token with 256 bits of cryptographically secure randomness; persist only SHA-256(token).
- Absolute TTL 30 minutes from issuance. No idle timeout, sliding renewal, or concurrency cap in MVP.
- Enforce expiry and server-side revocation on every tracking request; recheck booking scope.
- Cookie: Secure, HttpOnly, SameSite=Lax, host-only (no Domain), Path scoped to the final public-tracking route prefix. Never expose token in URL, referrer, logs, or analytics.

### HMAC and rotation
- HMAC-SHA-256 with purpose-separated keys derived through HKDF.
- Canonical fields use an unambiguous versioned length-prefixed binary encoding; no delimiter concatenation.
- New key becomes write-active; old key becomes read-only during planned rotation. Maintain overlap for at least 168 hours plus a safety margin; do not retire while active blocks/cooldowns depend on old aliases.
- Emergency rotation must preserve active state or fail closed. Exact HKDF parameters, secret source, key IDs, provisioning, and runbook remain review gates.

### WhatsApp normalization
- Evaluate giggsey/libphonenumber-for-php and compare valid, unambiguous values in E.164 canonical form.
- Do not guess ambiguous country codes or silently rewrite historical booking snapshots. Invalid/ambiguous behavior and legacy compatibility must be documented before implementation.
- No package installation or version pinning is authorized.

### Gates that remain open
- Trusted proxy topology and anti-spoofing evidence.
- Exact physical schema approval and transaction/locking review.
- Secret provisioning, exact HKDF parameters, emergency rotation runbook.
- Phone dependency/version review and historical snapshot compatibility.
- Retention and cleanup policy.
- Shared-network impact validation and explicit residual-risk acceptance.
- Security test execution and reproducible PASS evidence.
- Deployment configuration and production activation.





## 13. Change history

| Version | Date | Change |
|---|---|---|
| 1.6 | 2026-12-27 | Approved DEC-049 contracts: exclusive/inclusive rolling window, post-lock clock capture, cross-throttle ordering/atomicity, 30-minute session, HKDF purpose separation/rotation, and E.164 normalization evaluation. |
| 1.5 | 2026-12-27 | Added traceable case-level security test specification reference; unresolved schema, proxy, HMAC lifecycle, retention, normalization, and session decisions remain gated. |
| 1.4 | 2026-12-27 | Recorded DEC-047 approval of secondary throttle parameters (IPv4 /24, IPv6 /64, 30 failures/15m, 15m non-extending cooldown), independent HMAC namespace and primary-block isolation; added mandatory shared-network impact validation before production activation. |
| 1.3 | 2026-12-27 | Added the secondary network-throttle proposal for owner review; parameters were not yet approved. |
| 1.2 | 2026-12-27 | Incorporated DEC-046: primary composite identity uses full canonical client IP (/32 IPv4, /128 IPv6), HMAC input only with no raw-IP persistence; updated open items and residual IPv6/network-rotation risks. Physical schema and implementation remain gated. |
| 1.1 | 2026-12-27 | Recorded owner-approved DEC-045 technical directions: composite attempt identity, PostgreSQL ledger, separate network throttle, no success reset, opaque booking-scoped session, trusted-proxy identity, versioned HMAC, and fail-closed persistence. Added candidate logical relations; physical schema and implementation remain gated. |
| 1.0 | 2026-12-27 | Initial pre-implementation proposal covering threat model, composite lockout identity, exact rolling-window semantics, PostgreSQL atomic-ledger recommendation, privacy boundaries, tracking session, operational controls, tests, and open owner decisions. |

