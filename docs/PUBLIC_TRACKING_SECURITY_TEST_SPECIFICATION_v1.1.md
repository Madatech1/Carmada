# CARMADA — Public Tracking Security Test Specification v1.1

**Document Type:** Security / backend QA test specification  
**Version:** 1.1
**Status:** Updated under DEC-049; exact schema, implementation, and production gates remain open
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1`; DEC-044–DEC-047; Shared Network Impact Validation Plan v1.1  
**Companion Documents:** Public Tracking Security Design Proposal v1.6; Public Tracking Physical Schema Proposal v1.5; Technical Design Readiness Audit v1.7; Shared Network Impact Validation Plan v1.1

---

## 1. Purpose and test authority

This specification converts the approved public-tracking security policy and existing design proposals into identifiable, reviewable test cases for future implementation.

It is a test specification, not test execution evidence. No test in this document is claimed to have passed. No route, service, table, migration, SQL statement, deployment setting, or production behavior is authorized by this document.

### 1.1 Authority order

1. DEC-044 through DEC-047 define approved customer-facing policy and technical directions.
2. The companion Security Design and Physical Schema Proposal describe candidate implementation behavior; they do not approve exact schema or implementation.
3. The Shared Network Impact Validation Plan v1.1 defines the pre-production shared-network impact exercise.
4. This document defines test coverage and expected outcomes within those boundaries.

Where a candidate design detail remains unresolved, the test is marked **BLOCKED — decision required** or **CONDITIONAL — execute after the prerequisite is approved**. A test specification must not silently turn a proposal into an approved project decision.

### 1.2 Status vocabulary

| Status | Meaning |
|---|---|
| SPECIFIED | Expected behavior follows an approved decision and can be tested once implementation exists |
| CONDITIONAL | Test can be finalized/executed only after a named technical prerequisite is approved |
| BLOCKED | A required decision or implementation artifact is not yet available |
| NOT RUN | No execution evidence has been produced |
| PASS / FAIL | Reserved for a future recorded test run with reproducible evidence |

All cases below begin as **NOT RUN**. Conditional and blocked cases must not be reported as passed.

## 2. Approved policy test oracle

| ID | Rule | Required expected behavior |
|---|---|---|
| POL-044-01 | Primary failed-attempt threshold | Five failed verifications in a rolling 15-minute window trigger a seven-day / 168-hour block |
| POL-044-02 | Primary block identity | Normalized booking-code identity combined with full canonical trusted client IP; IPv4 /32, IPv6 /128 |
| POL-044-03 | Primary active block | Active block rejects verification; attempts do not append failure events or extend/reset expiry |
| POL-044-04 | Primary expiry | Block is inactive at `now >= blocked_until` |
| POL-045-01 | Success behavior | Successful verification does not clear failure events or reset an active block |
| POL-045-02 | Persistence | Authoritative shared PostgreSQL ledger direction; fail closed if authoritative persistence is unavailable |
| POL-045-03 | Session | Successful verification issues an opaque random server-side session bound to exactly one booking; only token digest is persisted; expiry/revocation enforced |
| POL-046-01 | Primary network granularity | Full canonical address only: /32 IPv4 and /128 IPv6 |
| POL-047-01 | Secondary aggregation | Canonical IPv4 /24 and IPv6 /64; secondary only |
| POL-047-02 | Secondary threshold | 30 failed public-tracking verifications in a rolling 15-minute window for the same prefix |
| POL-047-03 | Secondary cooldown | 15 minutes from imposition; requests during cooldown append no failure event and do not extend/reset expiry |
| POL-047-04 | Secondary response | Generic; does not disclose prefix, counter, threshold, or which throttle caused rejection |
| POL-047-05 | Namespace/privacy | Separate HMAC purpose/key namespace; no raw IP/prefix in persistence, logs, analytics, or exception context |
| POL-047-06 | Independence | Secondary throttle cannot create, clear, shorten, or extend the primary seven-day block |
| POL-047-07 | Production gate | Shared-network impact evidence and explicit Project Owner acceptance are required before production activation |

## 3. Test environment, fixtures, and evidence rules

### 3.1 Environment

- Use an isolated non-production test environment.
- Use synthetic booking records, synthetic contact snapshots, synthetic network addresses, and synthetic session tokens only.
- Use a controllable clock for deterministic policy tests.
- Use PostgreSQL integration tests for transaction, locking, and authoritative-time behavior once a reviewed schema exists.
- Never send test requests to production or use real customer traffic under this specification.
- Record application commit, schema revision, database version, test-run ID, harness version, and environment for each execution.

### 3.2 Fixture catalogue

Fixtures must be referenced by opaque labels, not by raw values in test reports:

| Fixture label | Meaning |
|---|---|
| `BOOKING-A`, `BOOKING-B` | Distinct synthetic bookings |
| `CUSTOMER-A`, `CUSTOMER-B` | Distinct synthetic customer identities |
| `IPV4-PREFIX-A` | Synthetic IPv4 /24 test prefix |
| `IPV4-PREFIX-B` | Adjacent or unrelated IPv4 /24 test prefix |
| `IPV6-PREFIX-A` | Synthetic IPv6 /64 test prefix |
| `IPV6-PREFIX-B` | Adjacent or unrelated IPv6 /64 test prefix |
| `IPV6-ADDR-A1/A2` | Distinct synthetic full IPv6 addresses within one /64 |
| `IPV6-ADDR-B1` | Synthetic full IPv6 address in another /64 |
| `KEY-V1`, `KEY-V2` | Test-only HMAC key versions; never production secrets |
| `TOKEN-A`, `TOKEN-B` | Synthetic session token fixtures; raw token must not enter logs/reports |

Raw fixture values may exist only in isolated test setup where required. They must not be copied into evidence reports, logs, traces, metric labels, or exception output.

### 3.3 Evidence requirements

Each test result must include:
- Test case ID and specification version.
- Run ID, timestamp, environment, application commit, schema revision, DB version, and harness version.
- Fixture labels and clock setup.
- Preconditions and action sequence.
- Expected and actual result.
- Pass/fail/blocked status.
- Sanitized diagnostic reference for failures.
- No raw address, prefix, booking code, WhatsApp value, HMAC key, session token, or personal data.

A test is not PASS merely because an endpoint returns an HTTP response. Assertions must inspect the authoritative persisted state and externally observable response behavior where relevant.

## 4. Test case catalogue

### 4.1 Primary verification policy — DEC-044 / DEC-045 / DEC-046

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-PRI-001 | P0 | Four failed verifications for one primary composite identity within the active rolling window | No seven-day block is imposed | NOT RUN |
| PT-PRI-002 | P0 | Fifth failed verification within the active rolling window | Exactly one primary block is imposed for 168 hours from imposition | NOT RUN |
| PT-PRI-003 | P0 | Five failures where one or more events are outside the active rolling window | Only qualifying in-window events count; no block unless five remain in-window | NOT RUN |
| PT-PRI-004 | P0 | Submit attempts while primary block is active | Generic rejection; no new failure event; `blocked_until` unchanged | NOT RUN |
| PT-PRI-005 | P0 | Advance authoritative time to just before primary expiry | Block remains active | NOT RUN |
| PT-PRI-006 | P0 | Evaluate at exactly `now == blocked_until` | Block is inactive at the approved expiry boundary | NOT RUN |
| PT-PRI-007 | P0 | Evaluate after primary expiry and submit a new failed verification | Expired block does not remain active; new failure is evaluated under the rolling-window policy | NOT RUN |
| PT-PRI-008 | P0 | Produce prior failure events, then perform successful verification | Success does not delete prior failure events or reset an active block | NOT RUN |
| PT-PRI-009 | P0 | Submit unknown booking and known booking with mismatched contact value | Customer-visible failure shape/content does not reveal booking existence or which field mismatched | NOT RUN |
| PT-PRI-010 | P1 | Submit malformed booking/contact values | Safe generic handling; no raw submitted value in logs or errors | NOT RUN |
| PT-PRI-011 | P0 | Submit equivalent booking-code representations after normalization contract is approved | Same normalized identity maps consistently; test is CONDITIONAL on approved normalization rules | CONDITIONAL |
| PT-PRI-012 | P0 | Submit equivalent phone/contact representations | Comparison follows the approved canonicalization contract; test is BLOCKED until normalization library/rules and legacy-data handling are approved | BLOCKED |

### 4.2 Primary network identity and trusted proxy — DEC-045 / DEC-046

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-NET-001 | P0 | Same synthetic IPv4 address and same normalized booking-code identity | Same primary composite identity is derived | NOT RUN |
| PT-NET-002 | P0 | Different IPv4 addresses inside one /24, same booking identity | Primary full-address inputs remain distinct (/32); no /24 aggregation in primary identity | NOT RUN |
| PT-NET-003 | P0 | Different IPv6 addresses inside one /64, same booking identity | Primary full-address inputs remain distinct (/128); no /64 aggregation in primary identity | NOT RUN |
| PT-NET-004 | P0 | Equivalent textual representations of one IPv6 address | Canonical full-address identity is stable | NOT RUN |
| PT-NET-005 | P0 | Forwarded address header supplied by an untrusted immediate peer | Caller-controlled header cannot choose the primary client identity | CONDITIONAL |
| PT-NET-006 | P0 | Trusted proxy chain with known test topology | Client identity is derived only according to explicitly configured trusted proxies | BLOCKED — actual proxy topology and trusted-proxy configuration are not approved |
| PT-NET-007 | P1 | Missing, malformed, or ambiguous proxy-chain metadata | Safe fail-closed or other explicitly approved handling; no untrusted fallback | BLOCKED — exact proxy failure behavior requires technical approval |

### 4.3 Secondary network throttle — DEC-047

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-SEC-001 | P0 | Multiple IPv4 addresses within `IPV4-PREFIX-A` | All map to one secondary /24 bucket | NOT RUN |
| PT-SEC-002 | P0 | Address in `IPV4-PREFIX-B` | Maps to a distinct secondary bucket | NOT RUN |
| PT-SEC-003 | P0 | Multiple IPv6 addresses within `IPV6-PREFIX-A` | All map to one secondary /64 bucket | NOT RUN |
| PT-SEC-004 | P0 | Address in `IPV6-PREFIX-B` | Maps to a distinct secondary bucket | NOT RUN |
| PT-SEC-005 | P0 | 29 qualifying failed verifications in one prefix window | No secondary cooldown | NOT RUN |
| PT-SEC-006 | P0 | 30th qualifying failure in the same prefix window | One 15-minute secondary cooldown is imposed | NOT RUN |
| PT-SEC-007 | P0 | Failures distributed across distinct booking identities but same secondary prefix | They contribute to the same secondary prefix-level threshold, as DEC-047 specifies | NOT RUN |
| PT-SEC-008 | P0 | Failures distributed across distinct prefixes | Events from another prefix do not contribute to this prefix's threshold | NOT RUN |
| PT-SEC-009 | P0 | Requests during active secondary cooldown | No failure event is appended to that secondary bucket | NOT RUN |
| PT-SEC-010 | P0 | Repeated requests during active cooldown | Cooldown expiry is not extended or reset | NOT RUN |
| PT-SEC-011 | P0 | Request immediately before cooldown expiry | Cooldown remains active | NOT RUN |
| PT-SEC-012 | P0 | Request at `now == secondary_blocked_until` | Cooldown is inactive at the approved expiry boundary | NOT RUN |
| PT-SEC-013 | P0 | New qualifying failure after cooldown expiry | New event is evaluated under the active rolling window; prior cooldown does not remain active | NOT RUN |
| PT-SEC-014 | P0 | Rotate IPv6 privacy addresses within one /64 | Secondary bucket remains the same while primary /128 inputs remain distinct | NOT RUN |
| PT-SEC-015 | P0 | Rotate IPv6 address across a /64 boundary | Secondary bucket changes according to canonical /64 | NOT RUN |
| PT-SEC-016 | P0 | Inspect persisted rows and telemetry after secondary requests | No raw IP or raw prefix appears in DB, logs, analytics, traces, or exception context | NOT RUN |

### 4.4 Primary and secondary independence

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-ISO-001 | P0 | Trigger secondary cooldown while primary identity has no active block | Secondary cooldown does not create a primary block | NOT RUN |
| PT-ISO-002 | P0 | Trigger primary seven-day block without reaching secondary threshold | Primary block does not create secondary cooldown | NOT RUN |
| PT-ISO-003 | P0 | Active primary block plus requests during secondary cooldown | Each control preserves its own state and expiry; neither overwrites the other | NOT RUN |
| PT-ISO-004 | P0 | Secondary cooldown expires while primary block remains active | Primary block remains active until its own expiry | NOT RUN |
| PT-ISO-005 | P0 | Primary block expires while secondary cooldown remains active | Secondary cooldown remains active until its own expiry | NOT RUN |
| PT-ISO-006 | P0 | Successful verification while secondary failure events exist | Success does not clear secondary events or cooldown | NOT RUN |
| PT-ISO-007 | P0 | Inspect HMAC derivation configuration and test vectors for both controls | Primary and secondary use distinct purpose/key namespaces; cross-purpose digest substitution fails | CONDITIONAL — exact HMAC encoding/key lifecycle requires technical approval |

### 4.5 Rolling-window and time-boundary tests

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-TIME-001 | P0 | Five primary failures clearly inside a 15-minute interval | Primary threshold activates | NOT RUN |
| PT-TIME-002 | P0 | Thirty secondary failures clearly inside a 15-minute interval | Secondary threshold activates | NOT RUN |
| PT-TIME-003 | P0 | Place oldest event strictly before the 15-minute cutoff | That event is excluded from the active window | NOT RUN |
| PT-TIME-004 | P0 | Place event strictly after the 15-minute cutoff | That event is included if no other policy exclusion applies | NOT RUN |
| PT-TIME-005 | P0 | Place event exactly at the lower cutoff boundary | Execute only after the lower-boundary convention is formally frozen; candidate design proposes exclusive lower bound (`failed_at > now - 15 minutes`) | BLOCKED — owner/technical review required |
| PT-TIME-006 | P0 | Place event timestamp later than the decision time | Future-dated event is not counted; clock/data-integrity behavior must be explicitly specified | CONDITIONAL |
| PT-TIME-007 | P0 | Verify event timestamps and decision time after waiting on a row lock | Use authoritative post-lock database time; candidate physical design proposes `clock_timestamp()` | CONDITIONAL — exact implementation remains proposed |
| PT-TIME-008 | P0 | Run equivalent boundary cases under application-worker clock skew | Decisions remain consistent because authoritative persistence time governs | CONDITIONAL |
| PT-TIME-009 | P0 | Trigger threshold at controlled time T | Primary expiry equals T + 168 hours; secondary expiry equals T + 15 minutes | NOT RUN |

**Boundary note:** Existing proposals describe an exclusive lower rolling-window cutoff and block/cooldown expiry at `now >= blocked_until`. The lower-cutoff convention is explicitly still awaiting review/freeze in the physical-design proposal. Tests at the exact lower boundary must remain blocked until that review is recorded. The expiry boundary is already stated in the proposals and must be implemented consistently.

### 4.6 Atomicity, concurrency, and persistence

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-DB-001 | P0 | Concurrent failures for one primary identity around failure five | No race permits verification beyond the approved threshold without the block being atomically established | NOT RUN |
| PT-DB-002 | P0 | Concurrent failures for one secondary prefix around failure 30 | No lost/duplicated events or inconsistent secondary cooldown state | NOT RUN |
| PT-DB-003 | P0 | Concurrent first-use requests for one logical identity | Exactly one authoritative bucket/alias mapping is established | CONDITIONAL — exact schema and unique constraints are proposed, not approved |
| PT-DB-004 | P0 | Concurrent requests for unrelated identities/prefixes | No unnecessary cross-bucket serialization | CONDITIONAL |
| PT-DB-005 | P0 | Multiple application workers access same test bucket | All workers observe the same authoritative state | NOT RUN |
| PT-DB-006 | P0 | Force transaction rollback before commit | No partial failure/cooldown state survives rollback | NOT RUN |
| PT-DB-007 | P0 | Simulate PostgreSQL outage or inability to complete authoritative transaction | Verification fails closed with generic temporary-unavailable behavior; no in-process counter fallback | NOT RUN |
| PT-DB-008 | P0 | Simulate deadlock/serialization failure | Retries are bounded and safe; no duplicate committed failure event | CONDITIONAL — exact retry policy requires implementation review |
| PT-DB-009 | P1 | Restart application worker during active primary/secondary block | Shared persisted state remains effective | CONDITIONAL — after schema exists |
| PT-DB-010 | P1 | Cleanup races with active block or recent events | Cleanup cannot remove active block state or corrupt active rolling-window evaluation | BLOCKED — retention/cleanup policy remains TBD |
| PT-DB-011 | P1 | Observe lock wait and query behavior under synthetic concurrency | Lock contention is bounded and unrelated buckets remain independent | CONDITIONAL |

### 4.7 HMAC identity, rotation, and privacy

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-PRIV-001 | P0 | Inspect database schema and stored rows | No plaintext booking code, WhatsApp value, raw IP, or raw prefix in tracking ledger/session relations | CONDITIONAL — exact schema not approved |
| PT-PRIV-002 | P0 | Inspect logs, traces, analytics, exceptions, and application error reports | No raw booking code, contact value, IP/prefix, HMAC secret, or session token | NOT RUN |
| PT-PRIV-003 | P0 | Trigger primary and secondary failures | Customer response does not reveal counter, threshold, bucket, prefix, or specific throttle | NOT RUN |
| PT-PRIV-004 | P0 | Compare invalid code, invalid contact, nonexistent booking, primary block, and secondary cooldown response | Generic response policy is preserved; no booking-existence or throttle-state oracle | NOT RUN |
| PT-PRIV-005 | P0 | Attempt to use a primary digest in the secondary namespace and vice versa | Purpose separation prevents cross-control identity reuse | CONDITIONAL |
| PT-PRIV-006 | P0 | Rotate from `KEY-V1` to `KEY-V2` while primary block is active | Active primary block remains effective through the approved overlap process | BLOCKED — provisioning, overlap, and retirement procedure TBD |
| PT-PRIV-007 | P0 | Rotate HMAC key while secondary cooldown is active | Active secondary cooldown remains effective through the approved overlap process | BLOCKED — provisioning, overlap, and retirement procedure TBD |
| PT-PRIV-008 | P1 | Attempt to retire old key while active state still depends on it | Retirement is prevented or safely deferred | BLOCKED — key lifecycle procedure TBD |
| PT-PRIV-009 | P1 | Inspect metric labels and dashboards | Only aggregate metrics; no raw or reversible network/customer identifiers | NOT RUN |

### 4.8 Tracking session, booking isolation, and public data exposure

| Test ID | Priority | Preconditions / action | Expected result | Status |
|---|---|---|---|---|
| PT-SES-001 | P0 | Complete successful verification for `BOOKING-A` | An opaque random session is issued and bound only to `BOOKING-A` | NOT RUN |
| PT-SES-002 | P0 | Inspect persistence after session issuance | Only token digest is persisted; raw token is not stored | CONDITIONAL — exact schema/token digest algorithm not approved |
| PT-SES-003 | P0 | Present `TOKEN-A` to access `BOOKING-B` data | Access is denied; no cross-booking disclosure | NOT RUN |
| PT-SES-004 | P0 | Present expired session token | Access is denied using the approved generic handling | CONDITIONAL — session lifetime remains TBD |
| PT-SES-005 | P0 | Present revoked session token | Access is denied | CONDITIONAL — revocation triggers/lifecycle remain TBD |
| PT-SES-006 | P0 | Present malformed, unknown, or altered token | Access is denied; no internal detail is exposed | NOT RUN |
| PT-SES-007 | P0 | Inspect session cookie over HTTPS | Secure, HttpOnly, and SameSite attributes follow the approved cookie policy | CONDITIONAL — exact SameSite mode/domain/path and session policy require implementation review |
| PT-SES-008 | P0 | Attempt to access every public tracking endpoint with no session or wrong booking scope | Authorization is rechecked on every endpoint | NOT RUN |
| PT-SES-009 | P0 | Inspect customer-visible tracking response | No NIK, full WhatsApp/email, identity documents, payment evidence, detailed passenger personal data, internal IDs, storage paths, or private file references | NOT RUN |
| PT-SES-010 | P1 | Inspect token placement in URLs, referrers, browser logs, and server logs | Token is not exposed in URL, referrer, analytics, or logs | NOT RUN |
| PT-SES-011 | P1 | Attempt parallel sessions for one booking | Behavior follows an explicitly approved session-concurrency policy | BLOCKED — maximum active sessions/concurrency policy TBD |

## 5. Shared-network impact test execution linkage

The following cases supplement, and do not replace, the scenario-level exercise in `PUBLIC_TRACKING_SHARED_NETWORK_IMPACT_VALIDATION_PLAN_v1.0.md`:

- PT-SEC-001 through PT-SEC-016 validate prefix mapping and throttle behavior.
- PT-ISO-001 through PT-ISO-007 validate separation of primary and secondary state.
- PT-DB-002 and PT-DB-004 validate concurrency and isolation.
- PT-PRIV-002 through PT-PRIV-005 validate generic responses and privacy.
- The shared-network plan's cohort simulations must separately report the number of legitimate synthetic identities affected, including identities that contributed zero failures.

No numerical acceptable collateral-impact threshold is introduced here. Production activation remains blocked until the complete scenario evidence is reviewed and the Project Owner explicitly accepts residual risk under DEC-047.

## 6. Coverage and release gates

### 6.1 P0 release gate

Before any production activation, all applicable P0 cases must have reproducible PASS evidence, all CONDITIONAL/BLOCKED prerequisites must be resolved through the appropriate review, and the DEC-047 shared-network validation/owner-acceptance gate must be satisfied.

A single P0 failure, privacy leak, fail-open outcome, primary/secondary coupling, concurrency inconsistency, or unapproved policy behavior is a NO-GO.

### 6.2 P1 quality gate

P1 cases should be completed before enabling the related cleanup, operational monitoring, or session behavior in production. Any P1 case that reveals a security or privacy defect is elevated to P0 for release purposes.

### 6.3 No inferred pass

- A test not run is NOT RUN, never PASS.
- A test without a reviewed implementation/schema is BLOCKED or CONDITIONAL.
- A successful UI response does not prove transaction correctness.
- A passing synthetic test does not prove real shared-network collateral risk is acceptable.
- A passing test suite does not replace explicit owner acceptance where DEC-047 requires it.

## 7. Execution report template

| Field | Value |
|---|---|
| Test specification | v1.0 |
| Test run ID | [run-id] |
| Date/time | [timestamp with timezone] |
| Environment | [isolated environment] |
| Application commit | [commit SHA] |
| Schema revision | [reviewed schema revision] |
| PostgreSQL version | [version] |
| Test harness | [name/version] |
| Executed by / reviewed by | [roles] |
| Overall result | NOT RUN / PASS / FAIL / BLOCKED |
| Open P0 defects | [IDs and sanitized references] |
| Privacy findings | [aggregate summary] |
| Shared-network impact report | [report reference] |
| Owner acceptance | [not requested / pending / accepted / rejected; date and rationale] |

For each case, attach the individual result using the evidence fields in §3.3. Store sanitized reports in the repository's approved QA documentation location after review; do not commit raw fixture secrets or customer data.

## 8. Unresolved prerequisites register

| Prerequisite | Affected cases | Required resolution |
|---|---|---|
| Exact lower rolling-window cutoff convention | PT-TIME-005 and exact-boundary variants | Freeze the candidate exclusive lower boundary through physical-design/implementation review |
| Trusted proxy topology and failure behavior | PT-NET-005–007 | Review actual hosting topology and explicitly trusted proxies |
| Exact tracking physical schema, constraints, and indexes | PT-DB-003, PT-PRIV-001, PT-SES-002 | Approve companion physical schema before migration authorization |
| HMAC encoding, secret provisioning, version overlap, emergency rotation | PT-ISO-007, PT-PRIV-005–008 | Approve a versioned key lifecycle and domain-separation contract |
| Phone/WhatsApp normalization and legacy data | PT-PRI-011–012 | Approve canonicalization rules/library and legacy-data treatment |
| Retention and cleanup cadence/concurrency | PT-DB-010 | Approve retention and cleanup design |
| Session TTL, idle timeout, renewal, revocation, cookie policy, concurrency | PT-SES-004–005, PT-SES-007, PT-SES-011 | Approve session lifecycle policy |
| Secondary shared-network residual-risk acceptance | Shared Network Impact Validation Plan §8 | Execute synthetic validation and obtain explicit owner acceptance |

## 9. Authorization boundary

This specification does not authorize:
- application routes, controllers, middleware, services, or UI changes;
- database migrations, SQL DDL, table creation, indexes, extensions, or data changes;
- HMAC secret creation, deployment secret changes, or production proxy configuration;
- production telemetry collection, production traffic experiments, or production activation;
- changes to DEC-044, DEC-045, DEC-046, or DEC-047.

Implementation and database work require their own review and explicit authorization after unresolved prerequisites are addressed.

---

## Revision history

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-12-27 | Initial traceable test specification covering primary/secondary policy, network identity, rolling-window boundaries, atomicity, persistence, privacy, HMAC lifecycle, and booking-scoped sessions. No tests executed. |



## DEC-049 test-oracle amendments (all NOT RUN)

| Test ID | Priority | Scenario | Expected result | Status |
|---|---|---|---|---|
| PT-TIME-010 | P0 | Event exactly at decision_time minus 15 minutes | Excluded by exclusive lower boundary | NOT RUN |
| PT-TIME-011 | P0 | Event just after lower boundary, at decision time, and after decision time | First two included; future event excluded | NOT RUN |
| PT-TIME-012 | P0 | Wait after lock acquisition before time capture | One PostgreSQL clock_timestamp() captured post-lock and reused consistently | NOT RUN |
| PT-XTH-001 | P0 | Primary block active | Generic rejection; no event in either ledger; no expiry changes | NOT RUN |
| PT-XTH-002 | P0 | Primary inactive, secondary cooldown active | Generic rejection; no event in either ledger; no expiry changes | NOT RUN |
| PT-XTH-003 | P0 | Both inactive and credential fails | Exactly one event in each ledger, atomically; independent threshold evaluation | NOT RUN |
| PT-XTH-004 | P0 | Both inactive and credentials valid | No failure event; no prior state reset | NOT RUN |
| PT-XTH-005 | P0 | Force failure during dual-ledger write | Both writes and partial state changes roll back | NOT RUN |
| PT-SES-012 | P0 | Issue a session | 256-bit random token; SHA-256 digest only persisted; exact booking binding | NOT RUN |
| PT-SES-013 | P0 | Check session just before and at 30-minute expiry | Valid before expiry; expired at now >= issued_at + 30 minutes | NOT RUN |
| PT-SES-014 | P0 | Inspect cookie | Secure, HttpOnly, SameSite=Lax, no Domain attribute, route-prefix Path | NOT RUN |
| PT-SES-015 | P1 | Inspect MVP session behavior | No idle timeout, sliding renewal, or concurrency cap required; expiry/revocation enforced | NOT RUN |
| PT-PRIV-010 | P0 | Inspect canonical identity test vectors | Versioned length-prefixed encoding; delimiter ambiguity impossible | NOT RUN |
| PT-PRIV-011 | P0 | Compare primary/secondary test digests | HKDF-derived purpose separation prevents cross-purpose substitution | NOT RUN |
| PT-PRIV-012 | P0 | Rotate keys with active primary and secondary state | New key write-active, old read-only; active state preserved for >=168h plus safety margin | NOT RUN |
| PT-PRI-013 | P0 | Compare valid unambiguous equivalent WhatsApp values | Same E.164 canonical representation | NOT RUN |
| PT-PRI-014 | P0 | Submit invalid/ambiguous WhatsApp value | No country-code guessing; historical snapshot unchanged | NOT RUN |

Exact lower-boundary owner approval is no longer pending; its test remains NOT RUN. No test is marked PASS by this document.



| 1.1 | 2026-12-27 | Incorporated owner-approved DEC-049 technical contracts; preserved outstanding implementation and production gates. |
