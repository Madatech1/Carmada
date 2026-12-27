# CARMADA — Public Tracking Shared-Network Impact Validation Plan v1.1

**Document Type:** Pre-production security validation and test plan  
**Version:** 1.1  
**Status:** Proposed validation plan — execution evidence and explicit Project Owner acceptance required  
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1`; Decision Register v2.9; DEC-044–DEC-047  
**Authorities:** Business Rules v1.3.5; Public Tracking Security Design Proposal v1.5; Public Tracking Physical Schema Proposal v1.4; Technical Design Readiness Audit v1.7; Public Tracking Security Test Specification v1.0

---

## 1. Purpose

This plan defines how Carmada will validate the collateral impact of the approved DEC-047 secondary public-tracking network throttle before production activation.

The purpose is not to reconsider or silently alter approved policy. It is to gather reproducible evidence about legitimate customers who share network prefixes, verify the exact enforcement semantics, identify failure modes, and give the Project Owner enough information to accept the residual risk or request a formal decision revision.

This is a test plan only. It does not authorize application code, migrations, SQL, production traffic collection, production activation, or changes to approved thresholds.

## 2. Approved policy under test

The test oracle is fixed by DEC-044–DEC-047:

| Control | Approved behavior |
|---|---|
| Primary verification-block identity | Normalized booking-code input + full canonical trusted client IP; IPv4 /32, IPv6 /128 |
| Primary block | Five failures in a rolling 15-minute window; seven-day / 168-hour block |
| Secondary IPv4 aggregation | Canonical /24 prefix |
| Secondary IPv6 aggregation | Canonical /64 prefix |
| Secondary trigger | 30 failed public-tracking verifications in a rolling 15-minute window for the same secondary prefix |
| Secondary cooldown | 15 minutes from imposition |
| Requests during active secondary cooldown | Do not append failure events for that bucket; do not extend or reset cooldown |
| Customer response | Generic; does not reveal which throttle applied, prefix, counter, or threshold |
| Privacy | Separate HMAC purpose/key namespace; no raw IP or prefix in persistence, logs, analytics, or exception context |
| Independence | Secondary cooldown must not create, clear, shorten, or extend the DEC-044 primary block |

The primary /32 and /128 identity must never be replaced by /24 or /64. Prefix aggregation is exclusive to the secondary control.

## 3. Scope and non-goals

### In scope

- Deterministic IPv4 /24 and IPv6 /64 canonicalization, including boundary cases.
- Rolling-window threshold and exact cooldown behavior.
- Concurrency and atomicity at the prefix bucket.
- Legitimate shared-network collateral impact.
- IPv6 privacy-address rotation within and across /64 prefixes.
- Separation of primary and secondary state, HMAC purposes, and generic responses.
- Privacy-safe observability and evidence reporting.
- Fail-closed behavior when authoritative persistence is unavailable.

### Out of scope

- Changing the DEC-044 or DEC-047 values.
- Choosing final physical table names, columns, indexes, foreign keys, retention, or cleanup schedules.
- Selecting trusted proxy topology or deployment-specific proxy configuration.
- Finalizing HMAC secret provisioning/rotation procedures or session lifecycle.
- Real customer telemetry collection, production experiments, or production activation.
- Any implementation authorization.

## 4. Validation principles and test environment

1. Use deterministic synthetic addresses and synthetic booking identities for the complete test suite. Do not use real customer IP addresses, booking codes, WhatsApp values, or personal data.
2. Execute in an isolated non-production environment with the intended PostgreSQL behavior and concurrency characteristics. The test harness must not send requests to the public production service.
3. Keep test inputs, expected outputs, test-run identifiers, and aggregate results. Do not retain raw address values in application logs or test evidence. Synthetic fixtures may be held in a restricted test fixture repository where necessary; reports should use fixture IDs and prefix labels such as `ipv4-prefix-A`, not literal addresses.
4. Use a fixed controllable clock for deterministic rolling-window and cooldown tests, plus a smaller real-time integration test for database clock and lock-wait behavior.
5. Repeat concurrency tests enough times to expose race conditions; record run count, worker count, and any non-deterministic outcome.
6. Compare secondary-throttle outcomes with a primary-only control run using the same synthetic traffic. This isolates the additional collateral impact caused by DEC-047.
7. Do not use raw IP, raw prefix, booking code, phone number, HMAC secret, or bearer token as metric labels, log fields, trace attributes, exception text, or report content.

## 5. Scenario matrix

### 5.1 Shared IPv4 egress

Model multiple independent synthetic customers behind the same public IPv4 egress address and therefore the same /24 secondary prefix.

Run separate cohorts with 1, 5, 10, 25, 30, and 40 synthetic customers. These cohort sizes are test dimensions, not estimates of Carmada traffic or policy thresholds.

For each cohort:
- Distribute legitimate verification attempts across distinct booking-code identities.
- Include a controlled subset of failed attempts that reaches 29, then 30, then 31 failures in the same rolling window.
- Record which synthetic customers are prevented from attempting verification during cooldown, including customers who did not contribute failures.
- Compare with primary-only behavior to quantify the additional impact of shared-prefix aggregation.
- Repeat with attempts spread over time so the rolling window naturally loses older failures.

Expected:
- The 30th qualifying failure activates the secondary cooldown for that /24 bucket.
- The 29th does not activate it.
- During cooldown, attempts in the bucket do not append failures and do not extend the cooldown.
- Independent primary identities and their seven-day state remain unchanged.
- The test report clearly identifies legitimate synthetic customers affected by another cohort member's failures.

### 5.2 Shared IPv6 delegation and privacy-address rotation

Create synthetic IPv6 addresses representing:
- Multiple privacy addresses within one /64.
- Addresses in adjacent /64 prefixes.
- Addresses in unrelated /64 prefixes.
- Rotation inside one /64 during a single rolling window.
- Rotation across /64 boundaries.

Expected:
- All addresses within the same canonical /64 map to the same secondary bucket.
- Different /64 prefixes map to different secondary buckets.
- The primary identity remains full-address /128 and may differ when the address changes.
- The secondary HMAC namespace cannot be correlated with primary identity digests.
- No raw address or prefix is persisted or logged.

### 5.3 Prefix-boundary and canonicalization cases

Test:
- First and last address in a /24 and the immediately adjacent /24.
- First and last address in a /64 and the immediately adjacent /64.
- Canonical textual variants of equivalent IPv6 addresses.
- IPv4-mapped IPv6 input handling, malformed addresses, empty values, and unsupported address families.
- Trusted-proxy chain inputs where the immediate peer is trusted, untrusted, or ambiguously configured.

Expected:
- Canonicalization is deterministic and standards-compliant.
- Adjacent prefixes never collapse into one bucket.
- Invalid or untrusted address provenance does not permit caller-controlled identity spoofing.
- Exact proxy behavior remains blocked from production sign-off until the actual deployment topology is reviewed.

### 5.4 Rolling-window boundaries

For both IPv4 and IPv6 secondary buckets, test:
- 29 failures within 15 minutes.
- The 30th failure within the same rolling window.
- 30 failures where the oldest event is exactly at the cutoff boundary.
- 30 failures where the oldest event is just inside and just outside the cutoff.
- Failures distributed across multiple booking identities but sharing one secondary prefix.
- Concurrent requests arriving around the 29th/30th transition.

Expected:
- The implementation follows one documented, consistent cutoff convention.
- Exactly 30 qualifying events inside the active rolling window trigger cooldown.
- Events outside the active window do not count.
- Concurrent requests cannot lose increments or allow more than one inconsistent cooldown state.
- The chosen timestamp source and lock ordering are consistent with the PostgreSQL transaction design.

The exact cutoff inclusivity convention must be fixed in the detailed schema/implementation review before code is authorized; tests must not invent it.

### 5.5 Cooldown lifecycle

Test:
- First request after cooldown is imposed.
- Multiple requests while cooldown is active.
- Requests immediately before expiry, exactly at expiry, and immediately after expiry.
- A new failure after expiry.
- Process restart and application worker change during active cooldown.
- HMAC key rotation overlap while cooldown is active.

Expected:
- Cooldown lasts 15 minutes from the authoritative imposition timestamp.
- Requests during active cooldown do not append failure events and do not move the expiry forward.
- Cooldown expires automatically at the approved boundary.
- Shared persistence preserves state across application workers and restarts.
- Key rotation does not create a bypass or prematurely erase an active cooldown.

### 5.6 Primary/secondary independence

Run the same synthetic request sequences with both controls enabled and verify:
- A secondary cooldown does not set or modify primary `blocked_until`.
- A primary seven-day block does not create or extend secondary cooldown.
- A successful primary verification does not clear secondary failure events or cooldown.
- A secondary cooldown expiry does not clear or shorten a primary block.
- Separate HMAC purpose/key namespaces are used and cannot be substituted across controls.

Expected: every state transition is isolated to its own control, as specified by DEC-044–DEC-047.

### 5.7 Generic response and privacy

Test all response paths: primary block, secondary cooldown, invalid verification, expired booking, missing/invalid session, and persistence failure.

Expected:
- Customer-facing responses do not reveal which control rejected the request, the prefix, event count, threshold, expiry timestamp, or internal identity digest.
- Logs and traces contain no raw IP, prefix, booking code, WhatsApp value, HMAC secret, or tracking bearer token.
- Error messages and timing do not create an obvious oracle that distinguishes primary from secondary enforcement.
- Security operations retain only the minimum aggregate evidence needed to investigate behavior.

### 5.8 Persistence outage and concurrency

Test database unavailability, transaction rollback, lock wait, deadlock retry policy, duplicate requests, and simultaneous requests against one prefix.

Expected:
- Enforcement fails closed when authoritative persistence is unavailable; no process-local counter fallback is used.
- Failed/rolled-back transactions do not partially impose or lose a cooldown.
- The same prefix has one authoritative serialized state transition.
- Requests for unrelated prefixes are not unnecessarily serialized.
- No secondary failure path mutates primary state.

## 6. Metrics and impact analysis

Report aggregate values only, grouped by synthetic scenario and fixture ID:

- Total synthetic legitimate verification attempts.
- Total synthetic failed verification events.
- Number of secondary cooldown activations.
- Number of distinct synthetic customer identities affected by a cooldown.
- Number of affected identities that contributed zero failures to the triggering prefix bucket.
- Duration of each cooldown and whether any request extended it.
- Number of primary blocks created, cleared, shortened, or extended incorrectly (expected: zero incorrect transitions).
- Canonicalization mismatches and cross-prefix collisions (expected: zero).
- Lost, duplicated, or out-of-order failure events under concurrency (expected: zero).
- Privacy leakage findings in logs, traces, analytics, database rows, and exception reports (expected: zero).
- Persistence failure behavior and any fail-open observation (expected: zero).

Calculate the secondary collateral-impact ratio as:

`distinct legitimate synthetic identities affected by secondary cooldowns / distinct legitimate synthetic identities that attempted verification`

Also report the numerator and denominator separately. This is a scenario metric, not a production estimate. Do not combine unrelated scenario cohorts into a single headline number that hides a high-impact shared-network case.

No numeric acceptable collateral-impact threshold is invented by this plan. The Project Owner must review scenario results and explicitly accept or reject the residual risk. If the observed impact is unacceptable, return with evidence and a proposed DEC revision; do not silently tune the approved threshold, prefix length, or cooldown.

## 7. Execution sequence\n\nUse `PUBLIC_TRACKING_SECURITY_TEST_SPECIFICATION_v1.0.md` as the case-level test catalogue for policy assertions, primary/secondary isolation, persistence, privacy, and session boundaries. This plan remains authoritative for the shared-network scenario cohorts, collateral-impact metrics, and explicit owner-acceptance gate.

| Phase | Work | Exit evidence |
|---|---|---|
| A — Test specification | Confirm exact cutoff convention, fixture design, and test oracle without changing approved policy | Reviewed test cases and expected results |
| B — Deterministic unit tests | Canonicalization, prefix mapping, rolling-window, cooldown, HMAC namespace, generic response | Automated test report |
| C — PostgreSQL integration | Transactions, locks, authoritative clock, rollback, restart, key-rotation overlap | Integration test report |
| D — Shared-network simulation | IPv4 shared egress, IPv6 /64 rotation, mixed legitimate/failed cohorts | Per-scenario impact report |
| E — Security/privacy review | Logs, traces, analytics, exception paths, persistence outage | Zero-leakage and fail-closed evidence |
| F — Owner review | Review findings, unresolved risks, and any proposed decision changes | Explicit written owner acceptance or rejection |

Do not proceed to production activation solely because unit tests pass. Phases B–E must produce evidence, and Phase F must record explicit acceptance.

## 8. Go / no-go criteria

### Mandatory pass conditions

- All deterministic policy tests match DEC-044–DEC-047.
- No primary/secondary state coupling is observed.
- No raw IP/prefix or sensitive verification material is persisted or logged.
- No fail-open behavior occurs during persistence failure.
- Concurrency tests show no lost/duplicated events or inconsistent cooldown expiry.
- IPv4 /24 and IPv6 /64 canonicalization has zero unexpected cross-prefix collisions in the defined test matrix.
- All shared-network scenario results are documented separately.
- The Project Owner explicitly accepts the measured collateral impact and residual risk.

### No-go conditions

Any policy mismatch, privacy leakage, fail-open behavior, primary/secondary coupling, concurrency inconsistency, unexpected prefix collision, or unaccepted shared-network collateral impact blocks production activation.

A no-go result requires a defect correction or a formal proposed decision revision. Do not silently change DEC-047.

## 9. Evidence report template

The execution report must include:

1. Test run ID, date, environment, build/commit identifier, database version, and test harness version.
2. Test fixture catalogue using synthetic IDs only.
3. Scenario matrix and workload dimensions.
4. Test case pass/fail results and reproducible failure references.
5. Aggregate metrics from §6, with numerator/denominator for every ratio.
6. Concurrency and persistence-outage results.
7. Privacy review results and evidence that raw values were not logged or stored.
8. Shared-network collateral findings by scenario.
9. Known limitations and unresolved deployment assumptions.
10. Project Owner decision: accepted, rejected, or requires DEC revision; include date and rationale.

Never include production customer identifiers, raw addresses, booking codes, WhatsApp values, secrets, tokens, or sensitive log excerpts in this report.

## 10. Open dependencies

The following remain separate prerequisites and are not resolved by this plan:

- Actual trusted proxy topology and deployment configuration.
- Exact physical schema, indexes, foreign keys, and deletion behavior.
- Retention and cleanup cadence for attempt/failure/cooldown records.
- HMAC secret provisioning, versioning, overlap, emergency rotation, and recovery procedure.
- Phone/WhatsApp normalization and booking-code digest details.
- Tracking-session expiry, idle timeout, renewal, revocation, and audit lifecycle.
- Exact rolling-window cutoff inclusivity and authoritative timestamp implementation.
- Applicable privacy/legal review for any future real-world telemetry or production experimentation.

## 11. Decision boundary

This plan operationalizes the validation requirement in DEC-047. It does not approve production telemetry collection, customer experiments, exact schema, DDL, migrations, application code, deployment settings, or production activation.

Any future production experiment or use of real customer/network data requires a separate privacy/security review, explicit scope and retention rules, and the required project authorization.

---

## Revision history

| Version | Date | Changes |
|---|---|---|
| 1.1 | 2026-12-27 | Linked the detailed case-level security test specification and updated companion document references; no validation execution is claimed. |\n| 1.0 | 2026-12-27 | Initial validation plan for DEC-047 shared-network collateral impact, deterministic policy tests, privacy, concurrency, outage behavior, evidence reporting, and production go/no-go gate. |
