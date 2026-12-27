# CARMADA — Public Tracking P0 Technical Closure Recommendation

**Document Type:** Technical recommendation for owner review  
**Version:** 1.0  
**Status:** Proposed — no new policy decision approved  
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1` at commit `9b4ef83fe8a0170b9320972f2e093fac6be4f536`  
**Authorities:** DEC-044–DEC-048; Public Tracking MVP Readiness Closure v1.0; Security Design Proposal v1.5; Physical Schema Proposal v1.4; Security Test Specification v1.0; Shared Network Impact Validation Plan v1.1

---

## 1. Purpose and decision boundary

This document proposes the smallest coherent technical rules needed to close selected Public Tracking P0 ambiguities before implementation.

It does not change approved business/security policy, approve the candidate physical schema, authorize migrations/SQL/application code, provision secrets, configure Render, activate public tracking, or accept shared-network residual risk.

The proposals below are recommendations for explicit Project Owner review. Until accepted and recorded in the Decision Register, their status remains **Proposed**.

## 2. Recommended closure summary

| Readiness item | Recommended rule | Owner status |
|---|---|---|
| MVP-04 — rolling-window boundary | Exclusive lower boundary: `event_at > decision_time - 15 minutes`; inclusive upper boundary: `event_at <= decision_time` | Proposed |
| MVP-05 — cross-throttle ordering | Check primary block first, then secondary cooldown; if either is active, reject generically and append no failure event to either ledger; only an actual failed verification when neither is active increments both ledgers atomically | Proposed |
| MVP-07 — session lifetime | 30-minute absolute lifetime; no idle timeout or sliding renewal in MVP; server-side expiry and revocation; host-only Secure/HttpOnly/SameSite=Lax cookie; no bearer URL | Proposed |
| HMAC contract | HMAC-SHA-256 with purpose-separated derived keys, versioned aliases, canonical length-prefixed input encoding, no raw input persistence | Technical recommendation; detailed review required |
| WhatsApp normalization | Evaluate maintained `libphonenumber-for-php`; canonical comparison format E.164; do not guess ambiguous legacy values or rewrite historical snapshots | Candidate dependency; compatibility review required |

The recommended rules preserve DEC-044–DEC-047 thresholds and separation.

## 3. MVP-04 — exact rolling-window boundary

### Recommendation

Use one exclusive lower boundary and inclusive upper boundary for both primary and secondary rolling windows:

```text
window_start = decision_time - 15 minutes
event_at > window_start AND event_at <= decision_time
```

An event exactly 15 minutes old is outside the current window. An event even slightly newer than the boundary remains inside. Events later than the transaction's captured decision time are excluded.

### Time source and transaction rule

- Use PostgreSQL as the authoritative clock for enforcement.
- Acquire all required bucket locks in the reviewed deterministic order before capturing the decision timestamp.
- Capture one database timestamp after lock acquisition and use that same timestamp for all checks and writes in that transaction.
- Use PostgreSQL `clock_timestamp()` after all required bucket locks are acquired, capture that value once, and do not rely on an application-server clock. This avoids using a transaction-start timestamp that may predate lock waiting.
- Persist event timestamps from the authoritative database clock.
- Use the same convention in primary and secondary SQL predicates, implementation, and tests.

### Test oracle

- Event exactly at `decision_time - 15 minutes`: excluded.
- Event just newer than the lower boundary: included.
- Event exactly at `decision_time`: included.
- Event after `decision_time`: excluded.
- Apply identical boundary semantics to DEC-044 and DEC-047 windows without changing their thresholds or durations.

**Reason:** The exclusive boundary matches the candidate already documented in the security and schema proposals, avoids counting an event that has aged out of the full 15-minute interval, and gives deterministic equality tests.

## 4. MVP-05 — cross-throttle event ordering

### Recommendation: gate before counting

Process a verification attempt in this order:

1. Validate basic request shape and canonicalize inputs without revealing which value is invalid.
2. Derive the primary identity and secondary network-prefix identity using their separate HMAC purposes.
3. Begin one PostgreSQL transaction; resolve/create the required bucket rows using concurrency-safe unique aliases.
4. Acquire parent bucket locks in one globally consistent order: **primary bucket first, secondary bucket second**. Every request path must use this same order.
5. Capture one authoritative database decision timestamp after both locks have been acquired.
6. If the DEC-044 primary block is active (`blocked_until > decision_time`), reject with the generic failure response. Append no event to either ledger and do not change either expiry.
7. Otherwise, if the DEC-047 secondary cooldown is active (`cooldown_until > decision_time`), reject with the same generic failure response. Append no event to either ledger and do not change either expiry.
8. Only when neither control is active, perform the credential verification.
9. If credentials are wrong or the booking is not verifiable, append exactly one failure event to each applicable primary and secondary ledger in the same transaction. Evaluate the two policies independently and impose whichever threshold is reached. A primary block must not modify secondary state; a secondary cooldown must not modify primary block state.
10. If credentials are correct, append no failure event, do not clear or reset prior failures/blocks, and create the booking-scoped tracking session in the same authoritative transaction.
11. Commit before returning the generic result. If any required persistence operation fails, roll back and fail closed.

### State/event matrix

| Primary block active | Secondary cooldown active | Credential check | New failure events | Result |
|---|---|---|---|---|
| Yes | No | Not performed | None | Generic rejection |
| No | Yes | Not performed | None | Generic rejection |
| Yes | Yes | Not performed | None | Generic rejection |
| No | No | Invalid | One in each ledger | Generic rejection; evaluate both thresholds |
| No | No | Valid | None | Issue scoped session |

### Why this is recommended

- A request already rejected by an active control is not a new failed credential verification and must not pollute the other control's counter.
- DEC-044 active-block requests do not append primary failures or extend the block.
- DEC-047 active-cooldown requests do not append secondary failures or extend the cooldown.
- A failed credential attempt that is actually evaluated contributes to both independent controls, allowing the secondary prefix control to mitigate address rotation without coupling its expiry to the primary block.
- A single transaction prevents partial accounting where one ledger records a failure and the other does not.
- One fixed lock order reduces deadlock risk.

### Required tests to add or clarify

- Primary active / secondary inactive: no event in either ledger.
- Primary inactive / secondary active: no event in either ledger.
- Both active: no event in either ledger; neither expiry changes.
- Neither active + failed credentials: exactly one event in each ledger.
- Neither active + successful credentials: no event; existing events remain.
- Failure at threshold: each control changes only its own state.
- Concurrent requests using the same pair of identities: no lost event, duplicate event, inconsistent threshold, or deadlock-induced partial commit.
- Persistence failure between attempted ledger writes: transaction rolls back both.

## 5. MVP-07 — minimum tracking-session policy

### Recommendation

Use a short **30-minute absolute lifetime** from successful verification.

- Session expiry is fixed at issuance and is not extended by page views or API requests.
- No idle timeout, sliding renewal, refresh token, or session-concurrency cap is required for the first MVP.
- Multiple independently verified sessions may coexist; each token remains bound to exactly one booking.
- Re-verification creates a new token/session and does not reset either throttle.
- Enforce expiry server-side on every tracking request; the session is expired when `now >= expires_at`.
- Re-check booking scope and tracking eligibility on every endpoint, not only when the token is first issued.
- A non-null `revoked_at` immediately invalidates the session. Provide a server-side revocation path for explicit logout and security/admin revocation; do not rely on cookie deletion alone.
- A session token must be generated from a cryptographically secure random source with at least 256 bits of entropy. Persist only a SHA-256 token digest (32-byte binary digest preferred), never the raw token.
- Never put the token in a URL, query string, HTML link, analytics event, referrer, or log.

### Cookie recommendation

| Attribute | Recommendation |
|---|---|
| Secure | Always true; HTTPS only |
| HttpOnly | true |
| SameSite | Lax |
| Domain | Omit Domain; host-only cookie |
| Path | Restrict to the final public-tracking route prefix once that route is defined |
| Lifetime | 30 minutes, matching absolute server-side expiry |

The exact cookie Path cannot be finalized until the public tracking route prefix is established. Do not broaden it unnecessarily.

### Expiry and revocation behavior

- Database/server-side expiry is authoritative; browser cookie expiry is only a client-side convenience.
- Every protected endpoint must reject unknown, expired, or revoked tokens with generic handling.
- Revocation must update server-side state. Clearing the browser cookie is not sufficient.
- Booking tracking eligibility must be evaluated against the authoritative booking state on every request. Do not invent new booking statuses in this proposal.
- Logout should be a CSRF-protected state-changing request; GET must not revoke a session.

### Why this is recommended

Thirty minutes is long enough for a customer to review a booking without leaving a reusable long-lived bearer credential. Absolute expiry is simpler to reason about and test than a sliding idle timeout. Omitting renewal and concurrency limits keeps the MVP small while preserving booking isolation, server-side revocation, and short credential lifetime.

### Required tests to add or clarify

- Issued session expires at exactly 30 minutes; at `now >= expires_at` it is rejected.
- Repeated reads do not extend expiry.
- A token is booking-scoped and cannot read another booking.
- Raw token is absent from all persisted rows and logs.
- Unknown, expired, and revoked tokens are rejected.
- Revocation is effective on the next authorization check.
- Cookie flags and route-scoped Path are correct under HTTPS.
- GET logout does not revoke; valid CSRF-protected logout does.
- Parallel sessions for one booking do not cross-bind or overwrite one another.

## 6. HMAC identity and key lifecycle — technical recommendation

### Key derivation and purpose separation

- Use HMAC-SHA-256 for digests.
- Provision one dedicated high-entropy root secret per key version outside source control and database rows. Do not reuse Laravel `APP_KEY`.
- Derive distinct purpose-specific keys with HKDF-SHA-256 and explicit fixed context labels for:
  - primary attempt identity;
  - secondary network-prefix identity;
  - WhatsApp verification comparison.
- Never reuse a digest or derived key across these purposes.
- Store only a non-secret key-version identifier beside each digest/alias.

### Canonical input encoding

Use an explicit versioned domain label and unambiguous length-prefixed components; do not concatenate variable-length strings without delimiters/lengths.

- Primary identity input: normalized booking-code bytes + address family + packed full canonical IP bytes. Preserve DEC-046 full-address identity: IPv4 /32 and IPv6 /128.
- Secondary identity input: address family + packed canonical network-prefix bytes. Preserve DEC-047 aggregation: IPv4 /24 and IPv6 /64.
- WhatsApp comparison input: canonical E.164 bytes.
- Canonicalize IPs with a standards-based parser before packing; never use the raw textual IP as a persisted value.
- Booking-code canonicalization must be fixed against the actual booking-code format before implementation. Do not invent case/separator rules here.

### Planned key rotation

- Each primary/secondary identity digest alias is keyed by `(key_version, digest)` and points to the same logical attempt bucket.
- Use a staged planned rotation: the new key is write-active; the previous key is read-only during the overlap. For each request, derive the new digest and any still-supported old digest. If the old alias is found, attach the new-version alias to that same bucket in the transaction. New buckets receive only the new-version alias.
- Keep the old key available for lookup for at least 168 hours after cutover, plus an operational safety margin. This covers any primary block that could have been imposed immediately before cutover; the secondary cooldown is shorter. Retire only after the overlap has elapsed and evidence confirms no active state depends on the old key.
- Do not delete or recreate active buckets merely because a key version changes.
- Emergency compromise handling requires a separate incident runbook; never silently disable active protections or claim ordinary overlap is sufficient after compromise.

This is a design recommendation, not secret provisioning authorization. Exact encoding test vectors, environment-variable names, key custody, rotation procedure, and emergency response must be reviewed before implementation.

## 7. WhatsApp normalization — dependency candidate

Evaluate `giggsey/libphonenumber-for-php` as a PHP implementation candidate; verify its current maintenance status and compatibility before adoption.

Recommended behavior:

- Parse international numbers and Indonesian local numbers using an explicit Indonesia default region only where the input is not already international.
- Require a valid parse and canonicalize to E.164 before comparison.
- Never guess a country code for ambiguous input.
- Normalize submitted input and the stored booking contact snapshot using the same library/version and rules.
- Do not rewrite immutable historical contact snapshots as a side effect of tracking verification.
- If a legacy snapshot cannot be parsed unambiguously, fail through the same generic customer-facing path; provide an authorized administrative correction path only if an existing business workflow permits it.
- Pin and review the package version, license, PHP compatibility, metadata update process, and Indonesian-number test fixtures before adding the dependency.

No package has been installed or selected as final by this proposal.

## 8. Items deliberately not closed by this proposal

The following remain blocked and must not be treated as solved:

1. **MVP-01 trusted proxy:** verify actual Render proxy topology, forwarded-header behavior, trusted source ranges, and spoof resistance before enabling tracking.
2. **MVP-03 final normalization dependency:** inspect current package maintenance/compatibility and test actual legacy contact formats before approval.
3. **MVP-06 physical schema:** review exact table/column names, types, constraints, indexes, FK behavior, unique aliases, lock order, transaction boundaries, and cleanup interaction. Candidate relations remain outside `PHYSICAL_DATABASE_DESIGN.md`.
4. **Retention and cleanup:** define bounded retention, safe batching, concurrency, and deletion policy before production data accumulates.
5. **Shared-network residual risk:** execute the synthetic validation plan and obtain explicit owner acceptance before production activation.
6. **Test evidence:** the current test specification remains NOT RUN. No PASS status may be inferred from this proposal.

## 9. Owner review required

The Project Owner is asked to review and explicitly accept or reject these proposed MVP defaults:

- [ ] MVP-04: exclusive rolling-window lower boundary.
- [ ] MVP-05: gate-before-count cross-throttle ordering and atomic dual-ledger accounting.
- [ ] MVP-07: 30-minute absolute session TTL, no idle timeout/renewal/concurrency cap, with server-side revocation.
- [ ] HMAC: purpose-separated HKDF-derived HMAC-SHA-256 keys and versioned alias overlap.
- [ ] WhatsApp normalization: proceed with compatibility review of `libphonenumber-for-php` and E.164 comparison.

If accepted, record each approved outcome in the Decision Register before implementation. A partial approval is valid; unresolved items remain blocked.

## 10. Authorization boundary

This proposal authorizes documentation review only. It does not authorize:

- Laravel routes, controllers, middleware, services, UI, or dependency installation;
- PostgreSQL migrations, SQL DDL, tables, indexes, extensions, or data changes;
- creation, rotation, or deployment of HMAC secrets;
- Render account configuration, trusted-proxy settings, production telemetry, or public tracking activation;
- use of real customer information or network telemetry.

Any implementation requires a separate reviewed scope and explicit authorization.

---

## Revision history

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-12-27 | Initial technical recommendations for exact rolling-window boundary, cross-throttle ordering, session lifecycle, HMAC contract, and WhatsApp normalization candidate. No new policy decision or implementation authorization. |

**End of Document**
