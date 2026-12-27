# CARMADA — Public Tracking MVP Readiness Closure v1.1

**Document Type:** Prioritized implementation-readiness register  
**Version:** 1.1
**Status:** Updated under DEC-049; exact schema, implementation, and production gates remain open
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1`, after PR #38  
**Authorities:** DEC-044–DEC-049; Public Tracking Security Design Proposal v1.6; Public Tracking Physical Schema Proposal v1.5; Public Tracking Security Test Specification v1.1

---

## 1. Purpose and scope

This document reduces the remaining public-tracking work to the smallest safe MVP. It does not reopen or change approved policy. It separates decisions that must be closed before implementation, production-only gates, and capabilities that can wait.

**Current conclusion:** Public tracking is not yet implementation-ready. The approved policy is sufficiently defined; the remaining blockers are technical contracts and owner/deployment facts. No migrations, SQL, application code, secret provisioning, or production configuration are authorized by this document.

## 2. Approved policy — retain unchanged

The following values are already approved and must not be silently changed:

| Control | Approved rule |
|---|---|
| Verification | Booking code + WhatsApp value |
| Primary failure threshold | 5 failures in a rolling 15-minute window |
| Primary block | 168 hours from imposition; expires automatically |
| Primary identity | Normalized booking-code input + full canonical client IP (/32 IPv4, /128 IPv6), privacy-preserving HMAC |
| Primary active block | Attempts do not extend or reset the block |
| Secondary aggregation | IPv4 /24 and IPv6 /64, separate from primary identity |
| Secondary threshold | 30 failures in a rolling 15-minute window |
| Secondary cooldown | 15 minutes, non-extending |
| Customer response | Generic; do not disclose which value or throttle failed |
| Persistence direction | PostgreSQL-backed atomic attempt ledger |
| Successful verification | Opaque server-side session, bound to one booking; only token digest persisted |
| Failure mode | Fail closed if authoritative persistence is unavailable |
| MVP exclusions | No OTP, SMS, WhatsApp API, or customer account requirement |

## 3. P0 — close before implementation

Only these items remain on the critical path for a safe first implementation.

| ID | Required closure | Minimum acceptable outcome | Status |
|---|---|---|---|
| MVP-01 | Trusted proxy and client-IP extraction | Confirm actual hosting/proxy topology; list exact trusted proxy hops/ranges and behavior when the source is absent, malformed, or untrusted. Never trust arbitrary forwarded headers. | BLOCKED — deployment facts required |
| MVP-02 | HMAC contract and key lifecycle | Freeze canonical byte encoding, domain separation for primary vs secondary purposes, key-version identifier, secret source outside repository/database, rotation overlap, and emergency rotation. Preserve active blocks/cooldowns across rotation. | BLOCKED — technical review |
| MVP-03 | WhatsApp normalization | Select one maintained normalization implementation and explicit canonical format; define invalid/ambiguous input behavior and treatment of existing booking contact snapshots. Do not silently rewrite legacy customer data. | BLOCKED — dependency/rule review |
| MVP-04 | Rolling-window boundary | Confirm one exact lower-boundary convention and use it consistently in SQL, implementation, and tests. Candidate proposal is exclusive lower bound: event time > now − 15 minutes; this is not yet approved. | BLOCKED — owner/technical confirmation |
| MVP-05 | Cross-throttle event ordering | Define the request sequence and event accounting when primary block and secondary cooldown are active simultaneously. In particular, decide whether a request rejected by one active control may add an event to the other. Preserve DEC-044/DEC-047 independence. | BLOCKED — explicit rule required |
| MVP-06 | Minimum physical schema and atomic transaction | Review/approve the minimum primary and secondary ledger, aliases, failure events, session table, constraints, indexes, lock order, and server-authoritative timestamp behavior. Keep candidate relations outside Physical Database Design until approved. | BLOCKED — schema review |
| MVP-07 | Minimum session lifecycle | Set an absolute session TTL, expiry enforcement, revocation behavior, cookie attributes, and booking-scope checks. Idle timeout, renewal, and concurrent-session limits may be omitted from MVP if absolute expiry and revocation are enforced. | BLOCKED — minimum policy confirmation |

### MVP implementation boundary after P0 closure

The first implementation should contain only:
1. Booking-code + WhatsApp verification with generic responses.
2. Primary five/15-minute rolling failure ledger and 168-hour block.
3. Independent secondary 30/15-minute prefix throttle and 15-minute cooldown.
4. Trusted-proxy-derived network identity and versioned purpose-separated HMAC.
5. Atomic PostgreSQL enforcement shared across workers; fail closed on persistence failure.
6. Booking-scoped opaque tracking session with absolute expiry and revocation.
7. Strict public response allowlist and secret/PII-safe logging.
8. Automated tests for policy boundaries, concurrency, cross-worker behavior, booking isolation, privacy, and failure handling.

No customer registration, OTP, WhatsApp API, Redis dependency, advanced analytics, or security dashboard is required to deliver this MVP.

## 4. P0 production gate — do not bypass

| ID | Gate | Minimum evidence |
|---|---|---|
| PROD-01 | Shared-network collateral validation | Execute the approved Shared Network Impact Validation Plan v1.1 using representative shared NAT/CGNAT, enterprise/school Wi-Fi, public Wi-Fi, and IPv6 address-rotation scenarios. |
| PROD-02 | Explicit residual-risk acceptance | Record the validation results and obtain explicit Project Owner acceptance. If results are unacceptable, propose a DEC revision; do not silently alter approved thresholds or prefix sizes. |
| PROD-03 | Security test evidence | All applicable P0 test cases have reproducible PASS evidence against the reviewed application commit and schema revision. No inferred PASS. |
| PROD-04 | Deployment configuration | Verify trusted proxy configuration, secret availability/permissions, HTTPS cookie behavior, PostgreSQL availability, and fail-closed behavior in the target environment. |

These gates do not require building advanced monitoring or a production experiment. Synthetic/offline validation and isolated test environments should be used where specified by the validation plan. No production traffic experiment is authorized here.

## 5. P1 — minimal operational follow-up

These items should be completed before or shortly after a controlled release, according to their risk, but must not expand the MVP implementation unnecessarily:

- Define retention periods for tracking attempt events, HMAC aliases, and expired/revoked sessions; implement bounded cleanup before retained data becomes excessive.
- Define a simple scheduled cleanup process with safe batching, concurrency behavior, and audit-safe failure reporting.
- Add only essential aggregate operational signals: verification failures, primary blocks, secondary cooldown activations, persistence failures, session issuance/revocation, and cleanup outcomes. Never log raw IP, prefix, booking code, WhatsApp value, HMAC input, or bearer token.
- Document key-rotation runbook and incident response steps.

Retention is not optional as a privacy obligation; the detailed schedule and cleanup mechanism must be finalized before production data accumulates. Advanced dashboards and alerting polish can follow later.

## 6. Pengembangan Lanjutan — explicitly out of MVP

The following do not block the first safe MVP unless a new requirement makes them necessary:

- OTP, SMS, WhatsApp API delivery, and automated customer notifications.
- Customer accounts, saved tracking history, and self-service account management.
- Security analytics dashboard, data warehouse, advanced anomaly detection, and automated risk scoring.
- Redis migration or a second rate-limit infrastructure; PostgreSQL remains the approved preferred direction unless measured evidence justifies review.
- Idle session timeout, sliding renewal, device/session management, and concurrent-session policy beyond the minimum absolute expiry and revocation.
- Advanced operational allowlists/exemptions; none are approved for MVP.
- Automated production traffic experiments.

Deferred items must not be represented as implemented or approved requirements.

## 7. Acceptance and handoff

Public tracking may move to implementation planning only when MVP-01 through MVP-07 are closed and the exact physical schema has a separate review outcome. Production activation additionally requires PROD-01 through PROD-04.

The test specification v1.0 remains the source of test-case status. All tests are currently unexecuted; this document does not mark any test PASS.

### Explicitly not authorized

- Laravel routes/controllers/middleware/services or UI changes.
- Database migrations, SQL DDL, indexes, extension installation, or data changes.
- HMAC secret generation, deployment secret changes, or proxy configuration changes.
- Production telemetry/traffic experiments or production activation.
- Changes to DEC-044, DEC-045, DEC-046, or DEC-047.

## 8. Revision history

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-12-27 | Consolidated remaining public-tracking readiness into a minimal MVP critical path, production-only gates, and explicitly deferred enhancements. Preserves DEC-044–DEC-047 and all implementation authorization boundaries. |



## DEC-049 readiness update

| MVP item | Status after owner approval |
|---|---|
| MVP-01 Trusted proxy | BLOCKED — actual hosting topology, trusted hops/ranges, private-network exposure, and spoofing tests remain required |
| MVP-02 HMAC contract | PARTIALLY CLOSED — HKDF-derived purpose-separated HMAC-SHA-256, versioned length-prefixed encoding, new-key-write/old-key-read rotation, and minimum 168h plus safety-margin overlap approved; exact parameters, secret source/provisioning, emergency runbook, and verification remain open |
| MVP-03 WhatsApp normalization | PARTIALLY CLOSED — evaluate libphonenumber-for-php and valid/unambiguous E.164 comparison approved; dependency/version, invalid/ambiguous handling, and legacy snapshot compatibility remain open |
| MVP-04 Rolling-window boundary | CLOSED AS POLICY — exclusive lower/inclusive upper boundary approved; post-lock database clock capture still requires implementation and test |
| MVP-05 Cross-throttle ordering | CLOSED AS POLICY — primary first; if either control is active, no event to either ledger; otherwise credential failure writes one event to each ledger atomically |
| MVP-06 Physical schema | BLOCKED — exact relations, constraints, indexes, lock/alias model, and cleanup concurrency require separate review |
| MVP-07 Session lifecycle | CLOSED AS POLICY — 30-minute absolute TTL, 256-bit token, SHA-256 digest-only, revocation, and cookie policy approved; implementation/tests remain outstanding |

## Remaining gates

1. Verify actual trusted-proxy topology and anti-spoofing behavior.
2. Separately approve exact physical schema and transaction/locking design.
3. Review exact HKDF parameters, secret provisioning, rotation runbook, and emergency handling.
4. Review phone dependency/version and compatibility with historical contact snapshots; no package installation is implied.
5. Approve retention and bounded cleanup.
6. Execute shared-network impact validation and obtain explicit residual-risk acceptance.
7. Produce reproducible PASS evidence for applicable P0 security tests; no test execution is asserted here.
8. Verify deployment configuration, HTTPS cookie behavior, PostgreSQL availability, and fail-closed behavior.

DEC-049 is a policy/design approval only. It does not authorize app code, migrations, SQL, package installation, secrets, proxy changes, production telemetry, or activation.



## 8. Revision history

| Version | Date | Description |
|---|---|---|
| 1.1 | 2026-12-27 | Incorporated owner-approved DEC-049 technical contracts; preserved outstanding implementation and production gates. |
| 1.0 | 2026-12-27 | Consolidated remaining public-tracking readiness into a minimal MVP critical path, production-only gates, and explicitly deferred enhancements. Preserves DEC-044–DEC-047 and all implementation authorization boundaries. |

