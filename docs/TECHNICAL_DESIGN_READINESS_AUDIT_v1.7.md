# CARMADA — Technical Design Readiness Audit v1.7

**Document Type:** Pre-implementation technical design audit  
**Version:** 1.7  
**Status:** Updated technical design proposal — DEC-044–DEC-047 policies/directions approved; shared-network validation, physical schema, and implementation authorization still required  
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1` after merged PR #34; DEC-044–DEC-047 remain the decision authorities  
**Authorities:** Business Rules v1.3.5, Decision Register v2.9, DATABASE v1.6, ERD v1.4, Physical Database Design v1.22, DEC-036–DEC-047, Public Tracking Security Design Proposal v1.5, Public Tracking Physical Schema Proposal v1.4

---

## 1. Purpose and boundary

This audit converts already-approved business rules into a prioritized technical-design worklist. It identifies gaps that must be closed before Laravel migrations and application implementation can be considered ready.

This document is a **technical proposal**, not a new business decision. It does not amend DEC-036–DEC-043 or DEC-044, approve new customer-facing behavior, select unresolved business status values, authorize schema implementation, or authorize database operations. It refines the DEC-042 physical mapping, Vehicle guard design, and public-tracking verification design for review. DEC-044 now fixes the temporary-block duration at seven days; implementation design remains subject to technical review.

No migration, SQL DDL, extension installation, or database modification is part of this document.

## 2. Baseline verified

The following facts were checked against the repository baseline named above:

- Physical Database Design is v1.22 and its active header references Business Rules v1.3.5. Public-tracking candidate relations remain separate from that final baseline; see Physical Schema Proposal v1.3.
- Decision Register is v2.9; DATABASE is v1.6 and ERD is v1.4.
- Booking lifecycle, aggregate payment, payment-proof verification, Self-Drive document verification, cancellation, refund, trip, and passenger check-in transitions are specified under DEC-041.
- Vehicle and Driver buffers are independently configurable, initially 120 minutes each, applied before and after the relevant service interval.
- DEC-040 approves the tariff service-to-scope matrix, but not the complete tariff component/configuration-key catalogue.
- DEC-042 approves safety-first maintenance conflict handling while preserving existing reservations for explicit Admin resolution.
- Public booking tracking requires booking code plus WhatsApp verification, maximum five failed attempts in a rolling fifteen-minute window, a seven-day (168-hour) automatic block (DEC-044), generic errors, and privacy masking. DEC-045/DEC-046 approve a composite identity using the full canonical client IP (/32 IPv4, /128 IPv6) as HMAC input only; raw IP is not persisted.
- The local PostgreSQL environment previously reported PostgreSQL 18.6 and `btree_gist` available but not installed. This is historical local-environment evidence only; target deployment compatibility and privileges remain to be checked.
- DEC-043 is approved in Business Rules v1.3.4 and does not change the maintenance or Vehicle guard design.

## 3. Priority findings

| ID | Priority | Finding | Required design outcome |
|---|---|---|---|
| AUD-01 | P0 | DEC-042 physical conflict mapping is not yet incorporated into the canonical physical schema. | Review the candidate conflict-case and append-only resolution-attempt model in §4.6; introduce no new business status. |
| AUD-02 | P0 | Existing lock-order guidance does not fully describe maintenance/replacement concurrency. | Establish one global resource-first lock protocol and retry/deadlock behavior for every resource-mutating workflow. |
| AUD-03 | P0 | Public tracking verification mechanism remains TBD. | Complete the physical attempt-ledger/session schema and operational parameter review under the approved DEC-045 direction; retain generic responses, privacy boundaries, and abuse tests without OTP/API. |
| AUD-04 | P0 | Tariff scope is approved but tariff component/key catalogue remains open. | Define a controlled catalogue mapped to DEC-040 formulas; keep amounts configurable and avoid independently editable formula percentages. |
| AUD-05 | P0 | Vehicle availability/fitness/lifecycle transition combinations remain deferred. | Review the operation-specific bookability/dispatch guard matrix in §8.1; keep stored statuses separate and add no new transition or CHECK. |
| AUD-06 | P1 | Admin permission matrix for maintenance resolution and other high-risk actions is not explicit enough. | Map one-role MVP authorization, re-authentication, audit requirements, and separation of ordinary vs high-risk actions. |
| AUD-07 | P1 | Test matrix does not yet enumerate the full DEC-042 conflict/replacement failure surface. | Add deterministic unit, feature, integration, and concurrent transaction tests. |
| AUD-08 | P1 | Deployment gate for PostgreSQL extension, raw SQL migrations, and runtime roles remains environment-dependent. | Verify target PostgreSQL/provider capabilities and least-privilege roles before rollout. |

## 4. AUD-01 — DEC-042 maintenance conflict technical mapping

### 4.1 Approved invariants (not open for reinterpretation)

1. An unsafe/unfit Vehicle must not be dispatched.
2. Before committing planned maintenance/unavailability, identify active resource reservations whose **Vehicle-buffered conflict intervals** overlap the proposed maintenance interval.
3. Apply the already-approved Vehicle buffer before and after the reservation service interval. Do not add an additional maintenance-period buffer.
4. A committed blocker prevents new conflicting bookings/changes.
5. Existing active reservations—including `created`, `awaiting_payment`, `pending_verification`, and confirmed bookings—remain recorded and are explicitly flagged for Admin resolution.
6. Never silently cancel/expire a booking, release its hold, alter its price, or trigger a refund.
7. Replacement must pass lifecycle, fitness, service compatibility, capacity/specification, facilities, schedule, and buffer checks.
8. Regular Bus replacement additionally validates schedule seat inventory and every passenger seat mapping.
9. Replacement and required mapping/history changes are atomic. The old reservation is not released until the replacement and required customer-impact steps succeed.
10. Maintenance completion alone does not restore bookability; recorded completion and fitness confirmation are required.

### 4.2 Proposed conceptual records

The following are candidate logical records only; exact table names, columns, and physical constraints require a separate schema review.

- **Maintenance blocker:** the existing maintenance/unavailability record remains the authoritative time interval and reason/evidence reference.
- **Conflict case:** one durable case per affected active resource reservation and maintenance/unavailability blocker. It identifies the blocker, original reservation, and immutable conflict assessment snapshot. It has no separate business status; a case is unresolved until a successful resolution attempt is recorded.
- **Resolution attempt:** append-only history of each proposed resolution, including retain-original, replacement, or existing-policy customer remedy. Failed attempts remain visible.
- **Resolution evidence:** references the Admin actor, reason, old/new resource identifiers, compatibility-check result, customer communication/consent outcome where required, and timestamps.
- **Audit event:** append-only operational audit record; sensitive identity/payment document contents and secrets are excluded.

Do not create a second competing source of truth for the booking or resource reservation. Conflict records describe the exception and its resolution; booking and resource reservation remain authoritative for the actual allocation.

### 4.3 Recommended uniqueness/idempotency semantics

- A conflict case must be idempotently identifiable by the blocker and affected active reservation, so retrying detection cannot create duplicate cases.
- Re-running assessment after an interval/reason edit must preserve the original case snapshot and record a new assessment/reassessment event in audit_logs.
- Resolution commands require an idempotency key scoped to the conflict case and action attempt.
- A successful resolution must be terminal for that conflict/reservation pair unless a new blocker or a separately approved re-open workflow creates a new case. Do not invent a reopen status now.
- A failed replacement must leave the original resource reservation active and the conflict unresolved.

These are technical recommendations for owner review, not new business policy.

### 4.4 Conflict assessment algorithm

Within a transaction:

1. Validate the maintenance interval (`end > start`) and caller authorization.
2. Read the target Vehicle identity and proposed interval.
3. Acquire the Vehicle parent lock using the global lock protocol in §5.
4. Re-read and validate the Vehicle fitness/lifecycle state.
5. Query active Vehicle resource reservations using the stored buffered interval and half-open overlap semantics: `[conflict_start_at, conflict_end_at)` overlaps maintenance `[start_at, end_at)`.
6. Include all active hold/confirmed reservation states, regardless of booking confirmation/payment status.
7. Insert a conflict case only when the blocker/reservation pair does not already exist; never overwrite its original assessment snapshot. Record reassessment separately.
8. Commit the blocker and conflict cases atomically. If any required write fails, rollback the blocker and assessment writes together.
9. Prevent future conflicting allocations through the same shared resource-lock + blocker-check path.

Urgent safety handling is distinct: prevent new assignments and apply existing fitness policy immediately, then resolve affected customer bookings under the already-approved remedies. Do not delay safety action while awaiting customer resolution.

### 4.5 Replacement transaction contract

1. Lock the conflict case and original booking/schedule context after acquiring the relevant resource locks in the global order.
2. Revalidate that the original reservation is still active and the conflict remains unresolved.
3. Validate replacement Vehicle lifecycle, fitness, service compatibility, capacity/specification, facilities, and buffered interval.
4. For Regular Bus, validate replacement schedule inventory and every affected passenger-to-seat mapping. No automatic incompatible mapping.
5. Validate customer-impact steps/consent only where the existing approved service policy requires them. If policy is silent, stop and escalate; do not invent a remedy.
6. Create replacement reservation and required schedule/seat mapping/history.
7. Verify all replacement writes and uniqueness/exclusion constraints.
8. Only then release the old reservation and mark the conflict resolution complete in the same transaction.
9. If any step fails, rollback all writes; retain original reservation and unresolved conflict.
10. Emit notifications only after commit, using an outbox/retry-safe approach if notification delivery later becomes implemented.

### 4.6 Candidate physical mapping for owner/technical review

This is the recommended minimum model to make DEC-042 traceable. It is a proposal only; do not copy it into migrations or treat it as an approved schema before review.

**A. vehicle_maintenance_conflict_cases — one durable case per blocker/reservation pair**

Candidate columns:
- id (primary key)
- vehicle_maintenance_record_id (nullable FK to vehicle_maintenance_records)
- vehicle_unavailability_period_id (nullable FK to vehicle_unavailability_periods)
- resource_reservation_id (FK to the original affected Vehicle reservation; preserve after replacement/release)
- detected_at (server timestamp)
- service_start_at_snapshot and service_end_at_snapshot
- conflict_start_at_snapshot and conflict_end_at_snapshot (the original Vehicle-buffered interval)
- created_at

Candidate integrity: exactly one of vehicle_maintenance_record_id and vehicle_unavailability_period_id is populated (XOR CHECK). Add separate unique indexes for (vehicle_maintenance_record_id, resource_reservation_id) and (vehicle_unavailability_period_id, resource_reservation_id), each filtered to its non-null blocker FK. A case is unresolved until it has one successful resolution attempt; do not add an open/resolved business status. Snapshot fields preserve the assessed interval if the reservation later changes. Material reassessment is recorded in audit_logs rather than overwriting detection evidence.

**B. vehicle_maintenance_conflict_resolution_attempts — append-only attempts**

Candidate columns:
- id, conflict_case_id, idempotency_key
- resolution_kind, succeeded, attempted_by_user_id, attempted_at
- reason, failure_reason
- replacement_resource_reservation_id (nullable FK)
- cancellation_request_id (nullable FK)
- booking_change_request_id (nullable FK)
- customer_communication_reference (nullable)
- customer_consent_at (nullable), succeeded_at (nullable)

Candidate resolution_kind classifications derived from DEC-042 choices: retain_original, replacement, existing_customer_remedy. These are technical classifications, not booking or maintenance lifecycle states. A failed attempt remains stored with succeeded=false and does not resolve the case. Candidate integrity: at most one successful attempt per case (partial unique index where succeeded=true), plus idempotency for retries. A successful replacement must reference the new resource reservation. Existing cancellation/change records are linked only when the approved customer remedy uses them. Do not invent a remedy or fabricate a reference when policy is silent.

**C. Audit responsibility**

Use existing append-oriented audit_logs for blocker creation/edit, assessment/reassessment, every resolution attempt, and successful resolution. Record conflict case, Admin/system actor, timestamp, reason, and before/after allocation facts. Exclude sensitive document contents, credentials, private storage paths, and unnecessary personal data. Conflict records are operational traceability; bookings and resource_reservations remain the source of truth for booking and allocation.

**D. Transaction contract**

- Planned blocker creation and initial conflict-case insertion commit in one transaction under the canonical resource-first lock order. If any conflict case cannot be persisted, roll back the blocker and all assessment writes.
- Detect active held/confirmed Vehicle reservations by comparing their already-buffered half-open conflict interval against the proposed maintenance interval. Do not add a second maintenance buffer.
- Replacement creates the new reservation and required schedule/seat mappings first; in the same transaction record successful resolution and release the old reservation. Any failure rolls back all writes.
- Retain-original succeeds only after the maintenance blocker is safely rescheduled so it no longer conflicts and Vehicle fitness/safety is confirmed.
- Customer cancellation uses the existing effective-cancellation workflow; approval/request alone cannot release the hold. If no existing remedy clearly applies, leave the case unresolved and escalate.
- Urgent unsafe/unfit restrictions are applied immediately, independently of customer resolution; preserve existing reservations and resolve customer impact afterward.

Final table names, columns, indexes, FK behavior, and acceptance of the resolution classifications require review before updating the canonical Physical Database Design.

## 5. AUD-02 — Global resource lock protocol

### 5.1 Gap in current guidance

The existing baseline orders booking/schedule locks before Vehicle/Driver locks. Maintenance conflict resolution naturally starts from a Vehicle and then touches multiple bookings. If one workflow locks Booking → Vehicle while another locks Vehicle → Booking, a deadlock cycle is possible.

PostgreSQL detects deadlocks and aborts one transaction, but relying on accidental deadlock detection as the normal coordination strategy is insufficient.

### 5.2 Proposed global order

For every workflow that mutates resource allocation, maintenance, unavailability, or replacement, standardize the following order:

1. **Resource parent rows:** all Vehicle IDs ascending, then all Driver IDs ascending. For Regular Bus schedule operations, first read schedule/resource references without locking, then lock the referenced Vehicle/Driver parents and re-read the schedule assignment after lock acquisition.
2. **Schedule rows:** all Schedule IDs ascending.
3. **Booking rows:** all Booking IDs ascending.
4. **Conflict-case / change-request / cancellation parent rows:** stable table order, then IDs ascending.
5. **Schedule-seat rows:** IDs ascending.
6. **Booking-passenger rows:** IDs ascending.
7. **Payment rows:** IDs ascending.
8. **Reservation, allocation, mapping, history, and audit child rows:** after all required parent locks.

Rules:
- Never acquire a higher-level lock and then go back to a lower-level lock in the same transaction.
- If newly discovered information requires a lower-level lock, rollback and restart with the complete lock set in canonical order.
- For multi-resource replacement, acquire the union of old and new Vehicle/Driver locks in ascending order before schedule/booking locks.
- Use `SELECT ... FOR UPDATE` on resource parents as the serialization point shared by booking, reschedule, extension, replacement, maintenance, and unavailability writes.
- After locks are obtained, re-read every conflict source and revalidate all assumptions. A pre-lock availability query is informational only.
- Keep transactions short. Do not perform file scanning, external API calls, WhatsApp actions, or long-running file operations while database locks are held.
- Catch PostgreSQL deadlock/serialization failures at the application boundary and retry only idempotent operations a bounded number of times with jitter. If retries are exhausted, return a safe conflict/retry response; never report success.
- The exclusion constraints remain a final defense for overlapping rows within `resource_reservations`; they do not replace cross-table blocker checks.

This protocol is a proposed refinement and must be reviewed against every existing workflow before replacing §8.2.

## 6. AUD-03 — Public booking tracking verification

### 6.1 Approved customer-facing policy

The customer enters booking code plus WhatsApp verification. Maximum five failed attempts within a rolling fifteen-minute window, followed by a seven-day (168-hour) block from the time the block is imposed. The block expires automatically, and attempts during an active block do not extend or reset it. Errors are generic and must not disclose whether booking code or WhatsApp value was incorrect. No OTP, SMS, or WhatsApp API is part of MVP.

### 6.2 Owner-approved technical direction and policy (DEC-045–DEC-047) with proposed backend design (no new customer-facing step)

- Normalize the submitted WhatsApp number using one canonical Indonesian/international format before comparison.
- Resolve the booking code without revealing whether it exists. Do not return distinct responses for unknown code, mismatched number, blocked attempts, or expired/nonexistent records.
- Compare the submitted number to the booking's immutable contact snapshot using a constant-time comparison where a keyed digest is used.
- Prefer a keyed HMAC digest for the verification comparison, with the secret held outside the database/repository; retain the original contact snapshot only for legitimate booking operations. Key rotation must support versioned digests.
- Use the DEC-045/DEC-046 approved composite attempt identity: keyed digest of normalized booking-code input plus the full canonical client IP address derived only through trusted proxy configuration (IPv4 /32, IPv6 /128). Use the address only as HMAC input; do not persist raw IP or WhatsApp values. Do not key the seven-day block by booking code alone or network alone. Broader subnet prefixes are not approved for the primary block.
- PostgreSQL is the preferred persistence direction for an exact rolling-window attempt ledger and atomic enforcement. Exact physical schema remains subject to separate review.
- A separate network-level abuse throttle is approved under DEC-047 to mitigate address rotation, including IPv6 privacy-address changes: /24 IPv4 and /64 IPv6 aggregation, 30 failed verifications per rolling 15 minutes, and a 15-minute non-extending cooldown. It uses a separate HMAC namespace and generic response, and must not create, clear, shorten, or extend the seven-day block. Shared-network collateral validation and explicit owner acceptance are mandatory before production activation.
- Successful verification does not clear failure events or reset a block. Successful tracking access uses an opaque random server-side session, digest-only persistence, one-booking binding, and server-side expiry/revocation; exact lifetime remains TBD.
- Use a dedicated versioned HMAC secret outside source control/database rows, preserve active blocks during key rotation, and fail closed if authoritative persistence is unavailable.
- Make increment/check/block atomic so parallel requests cannot exceed the five-failure policy. Expire the rolling failure window after fifteen minutes. When the threshold is reached, persist/enforce a seven-day (168-hour) block from block creation; active-block attempts must not extend it. Expiry must be evaluated consistently across all application workers/instances.
- Use a generic response and similar response shape/timing for all failed verification paths.
- On success, issue a short-lived, scoped server-side tracking session/token. It must be random, stored hashed, HttpOnly, Secure, SameSite, and limited to the single booking. It must not be a permanent bearer URL or expose internal file references.
- Re-check authorization on every tracking endpoint. Never expose full phone/email, passenger personal data, NIK, payment evidence, identity documents, private storage paths, or internal IDs.
- Do not place raw verification credentials or session tokens in logs, analytics, URLs, or referrers.

### 6.3 Required tests\n\nThe traceable case-level catalogue is `PUBLIC_TRACKING_SECURITY_TEST_SPECIFICATION_v1.0.md`. All cases remain NOT RUN until an authorized implementation and reviewed schema exist; conditional/blocked prerequisites must be resolved before claiming coverage.
- Secondary IPv4 aggregation maps addresses in the same /24 to one secondary bucket and keeps different /24 prefixes separate.
- Secondary IPv6 aggregation maps addresses in the same /64 to one secondary bucket and keeps different /64 prefixes separate.
- Twenty-nine failures in a rolling 15-minute prefix window do not activate cooldown; the thirtieth does.
- Failures outside the rolling 15-minute window do not count toward the threshold.
- Secondary cooldown expires after 15 minutes; requests during cooldown do not append failures or extend/reset expiry.
- Secondary cooldown never changes the primary seven-day block state or expiry.
- Secondary responses remain generic and do not reveal prefix, count, or throttle state.
- Execute `PUBLIC_TRACKING_SHARED_NETWORK_IMPACT_VALIDATION_PLAN_v1.0.md`; measure shared-NAT, carrier-grade-NAT, school/enterprise Wi-Fi, public Wi-Fi, and IPv6 address-rotation scenarios before production activation.

- Correct booking code + correct normalized WhatsApp value succeeds.
- Incorrect code, incorrect WhatsApp, and nonexistent booking produce indistinguishable failure responses.
- Five failures within a rolling fifteen-minute window trigger a seven-day block measured from block creation.
- The block becomes inactive automatically at the exact expiry boundary; attempts before expiry do not extend its expiry.
- Parallel failures cannot exceed the limit due to race conditions.
- Rate-limit state works across multiple application workers/instances.
- Expired block/window resets only according to policy.
- Successful tracking session is booking-scoped and expires.
- A tracking session for Booking A cannot access Booking B.
- Public responses contain no forbidden personal, financial-evidence, internal path, or storage metadata.
- Logs do not contain raw phone values, credentials, or bearer tokens.

## 7. AUD-04 — Tariff configuration catalogue

### 7.1 Approved scope matrix

| Service | Scope | Approved components/formulas |
|---|---|---|
| `regular_bus` | Route | Fare per seat |
| `private_bus_charter` | Vehicle | 1/2/3-day packages, extra-day rate, package mileage allowance, excess-kilometre rate |
| `car_with_driver` | Vehicle | 12-hour and 24-hour packages; overtime = 10% of selected package tariff per billed hour |
| `car_self_drive` | Vehicle | 24-hour tariff; late-return = 10% of 24-hour tariff per billed hour after one-hour grace |

### 7.2 Proposed controlled key catalogue

The following keys are descriptive candidates to make the approved components explicit. They must be reviewed before becoming persisted values or CHECK constraints:

| Service | Candidate configuration key | Value kind | Notes |
|---|---|---|---|
| `regular_bus` | `route_seat_fare` | IDR amount | Per seat, route scope |
| `private_bus_charter` | `package_1_day` | IDR amount | Vehicle scope |
| `private_bus_charter` | `package_2_day` | IDR amount | Vehicle scope |
| `private_bus_charter` | `package_3_day` | IDR amount | Vehicle scope |
| `private_bus_charter` | `extra_day_rate` | IDR amount | Vehicle scope |
| `private_bus_charter` | `package_mileage_allowance_km` | Integer km | Package-linked allowance; precise association needs schema review |
| `private_bus_charter` | `excess_km_rate` | IDR per km | Vehicle scope |
| `car_with_driver` | `package_12_hour` | IDR amount | Vehicle scope |
| `car_with_driver` | `package_24_hour` | IDR amount | Vehicle scope |
| `car_self_drive` | `package_24_hour` | IDR amount | Vehicle scope |

Do **not** add independently editable `overtime_percentage`, `late_return_percentage`, or `late_return_grace_minutes` keys; their values/formula are already approved and must be represented as code/domain formula constants or a versioned rule, not conflicting tariff inputs. Whether these constants belong in code or a controlled policy configuration is a separate technical choice; do not create a customer-editable setting.

### 7.3 Catalogue questions before constraints

- Confirm whether each Charter package mileage allowance is a separate row keyed by package, a package attribute, or a versioned structured component.
- Define whether tariff rows store typed `amount` vs `mileage_allowance` and enforce exactly one value kind.
- Define effective-period boundary semantics and a canonical uniqueness key: service + scope ID + component key + package discriminator where required.
- Ensure the overlap rule uses half-open effective periods and is enforced under concurrent Admin tariff changes.
- Define how tariff versions are selected for quotes and how the selected tariff/price item is snapshotted.
- Define whether zero amounts are valid for each component; do not infer from the generic `amount >= 0` column.
- Preserve integer IDR and server-side calculation. Never store money as floating point.

The candidate keys above are a design aid, not an approved final catalogue.

## 8. AUD-05 — Vehicle operational guards vs stored status

Existing Business Rules provide explicit Vehicle availability, fitness, and lifecycle values, but deliberately defer their complete transition combinations. Do not solve this by inventing a large CHECK expression.

Proposed design separation:

- **Stored dimensions:** keep availability, fitness, and lifecycle as separate facts; record each meaningful change with actor, timestamp, reason, and before/after.
- **Bookability guard:** a shared backend domain service evaluates lifecycle eligibility, fitness eligibility, committed maintenance/unavailability, active buffered reservations, service compatibility, capacity/facilities, and configuration validity.
- **Dispatch guard:** immediately deny dispatch if fitness is `unfit` or `under_review`, or if a committed safety/maintenance blocker applies. The precise allowed `fit_with_notes` handling must follow existing operational policy; do not assume it is always dispatchable.
- **Availability display:** derive or reconcile operational display from actual reservations/maintenance/use; do not let a manually edited `available` flag override an active blocker.
- **Completion:** maintenance completion alone is insufficient; fitness confirmation is separately required before bookability can resume.

The exact status transitions, combinations, and whether availability is stored or derived require a dedicated owner-reviewed decision/design. No new status value is proposed here.

### 8.1 Operation-specific guard matrix (proposal; no status transitions)

The guard is a backend/domain decision, not a new persisted Vehicle status. Use the same authoritative rules for customer availability search, Admin assignment/change, and final dispatch/handover, with a fresh transactional recheck for writes.

| Check | Bookability / assignment | Final dispatch / handover |
|---|---|---|
| Vehicle lifecycle | Must be active; inactive/retired rejected | Must still be active at execution |
| Fitness | fit allowed; fit_with_notes only after explicit Admin review and notes confirmed not to affect safety, capacity, or promised quality; pending_inspection, unfit, under_review rejected | Re-evaluate immediately before operation; pending_inspection, unfit, under_review always block; fit_with_notes needs the same recorded approval |
| Maintenance/unavailability | Reject committed blocker overlapping requested service interval; apply Vehicle buffer to reservation interval | Reject current safety/maintenance restriction affecting actual operation; do not rely only on earlier booking result |
| Resource reservations | Reject overlapping active held/confirmed buffered reservations across all services | Confirm expected active reservation still belongs to booking/schedule and no reassignment occurred |
| Compatibility | Validate service type, capacity/specification, required facilities, and schedule constraints | Revalidate actual assigned Vehicle against exact booked service and promised configuration |
| Configuration | Missing/invalid Vehicle buffer fails closed; never treat as zero | Never bypass safety/eligibility checks because an earlier booking passed |
| Stored availability | available alone never proves bookability; maintenance/unavailable must reconcile with blocker records | Stale available cannot override fitness, maintenance, or reservation facts |
| Publication | is_published controls public catalogue visibility only | Not a dispatch criterion |

Guard semantics:
1. Pre-search results are advisory. The write path repeats checks after the Vehicle parent lock and re-reads reservations, blockers, fitness, lifecycle, compatibility, and buffer configuration.
2. Dispatch/handover repeats safety and eligibility checks at the operational boundary. Booking confirmation does not guarantee that the Vehicle remains safe later.
3. An urgent fitness restriction immediately blocks new assignments and dispatch, even while existing reservations remain held for explicit DEC-042 resolution.
4. Maintenance completion alone does not restore bookability; recorded completion and separate fitness confirmation are required.
5. Do not add new availability/fitness/lifecycle values, cross-dimension CHECK expressions, or automatic status transitions.
6. fit_with_notes approval must be evidenced by existing inspection and audit records; the label alone is not proof.

### 8.2 Required guard tests

- Active + fit + compatible + no blocker + no buffered conflict may pass the relevant bookability check.
- Inactive or retired Vehicle is rejected for new allocation and dispatch.
- Pending inspection, unfit, and under-review Vehicle is rejected for allocation and dispatch.
- fit_with_notes without explicit recorded Admin approval is rejected; notes affecting safety/capacity/promised quality reject the affected service.
- availability_status=available cannot override an active blocker or conflicting reservation.
- is_published=true cannot override lifecycle, fitness, blocker, or schedule checks.
- Vehicle pre-buffer and post-buffer conflicts are rejected; missing/invalid config fails closed.
- A booking that passed search but becomes unsafe before dispatch is blocked at dispatch.
- Maintenance completion without fitness confirmation remains non-bookable.
- Replacement is revalidated after locks; stale search results cannot authorize it.

## 9. AUD-06 — Admin authorization matrix (MVP)

Business Rules specify one Admin role in MVP and password re-authentication for high-risk actions. The initial technical matrix should therefore avoid premature multi-role RBAC.

| Action | Authenticated Admin | Password re-authentication | Required audit |
|---|---:|---:|---:|
| View/search ordinary operational records | Yes | No | As required by sensitive-data access policy |
| Create/edit ordinary master data | Yes | No, unless action is classified high-risk | Yes for material changes |
| Commit planned maintenance blocker with conflicts | Yes | Proposed: Yes, because it materially affects existing bookings; requires owner confirmation if not already covered by high-risk list | Yes |
| Urgent unsafe Vehicle fitness restriction | Yes | Must not delay urgent safety restriction; record actor/reason and audit immediately | Yes |
| Resolve conflict by retaining original / rescheduling maintenance | Yes | Proposed: Yes when it changes a committed operational commitment; owner confirmation needed | Yes |
| Replace Vehicle/Driver on active booking | Yes | Yes (existing approved high-risk action) | Yes |
| Change tariff | Yes | Yes (existing approved high-risk action) | Yes |
| Financial approval/refund/adjustment | Yes | Yes (existing approved high-risk action) | Yes |

A new role hierarchy is out of MVP. The re-authentication classification for maintenance-specific actions should be confirmed before implementation; this proposal does not silently extend P1-10.

## 10. AUD-07 — Additional acceptance tests

Add these cases to the existing §11 test matrix before migration readiness:

### Maintenance and conflicts
- Planned maintenance with no overlapping reservations commits and blocks new overlaps.
- Maintenance overlapping each active booking stage creates a conflict case and preserves the original booking and resource hold.
- Overlap uses the Vehicle-buffered reservation interval, without an additional maintenance buffer.
- Two concurrent maintenance submissions for the same Vehicle are serialized and do not duplicate cases.
- A booking creation racing with maintenance either commits first and is detected as affected, or maintenance commits first and booking is rejected; no race leaves an unflagged conflict.
- A maintenance blocker cannot be committed if conflict assessment persistence fails.
- Urgent unfit action blocks new assignment even while conflict resolution remains open.
- Replacement validates Vehicle fitness/lifecycle/compatibility/capacity/facilities/buffers.
- Regular Bus replacement validates every passenger seat mapping and target inventory.
- Replacement failure rolls back new allocation/mapping and preserves original allocation/open conflict.
- Old resource is not released before replacement and required customer-impact steps succeed.
- Retired/inactive/unfit replacement Vehicle is rejected.
- Maintenance completion without fitness confirmation does not restore bookability.
- Every assessment/resolution attempt records actor/system, timestamp, reason, and before/after facts without sensitive payloads.

### Concurrency and lock protocol
- Booking vs maintenance, reschedule vs maintenance, extension vs maintenance, and replacement vs booking race tests.
- Multi-Vehicle replacement acquires resource locks in ascending ID order.
- Schedule assignment changed while a Regular Bus request waits for resource locks is re-read and rejected/recomputed safely.
- Deadlock/serialization retry does not duplicate booking, reservation, conflict, or audit outcomes.
- Lock acquisition timeout/failure returns no false success and leaves no partial state.

### Tariff
- Every approved service maps to exactly one correct scope.
- Both-null and both-populated scope references are rejected.
- Charter package allowance is associated with the selected package.
- Formula components cannot be independently edited to contradict approved percentages/grace period.
- Concurrent overlapping effective-period inserts are serialized/rejected.
- Existing booking quote snapshots remain unchanged after tariff revision.

## 11. AUD-08 — Deployment and PostgreSQL gate

Before migrations:
1. Verify target PostgreSQL major version and provider support for `btree_gist`.
2. Verify the migration/owner role can install the extension, or arrange DBA/provider installation through an explicitly approved deployment procedure.
3. Keep runtime application role separate from schema-owner role; runtime must not have schema DDL or audit/financial-history deletion privileges.
4. Test raw SQL migration up/down on a disposable database matching the target PostgreSQL version.
5. Verify rollback does not drop a shared extension used by unrelated objects.
6. Run concurrency tests against PostgreSQL itself; SQLite is not an adequate substitute for GiST exclusion, partial indexes, deferred constraint triggers, and row-lock behavior.
7. Verify backup/restore before any production schema rollout.
8. Do not install the extension or run any migration as part of this audit.

## 12. Recommended sequence to close readiness

| Order | Deliverable | Gate |
|---|---|---|
| 1 | Review this audit and confirm proposed lock protocol | Owner review |
| 2 | Review the DEC-042 candidate conflict-case/resolution-attempt model in §4.6 | Project Owner + technical design review |
| 3 | Finalize tariff key/type catalogue | Owner approves semantics; technical review maps storage |
| 4 | Review the candidate tracking physical schema under DEC-045–DEC-047 and execute the shared-network impact validation plan | Technical design review and documented scenario evidence; exact schema/implementation still gated |
| 5 | Review the Vehicle bookability/dispatch guard matrix in §8.1; keep deferred transitions unchanged | Project Owner + technical design review |
| 6 | Finalize Admin re-authentication classification for maintenance actions | Owner approval |
| 7 | Reconcile the tracking physical-schema proposal with the canonical Physical Database Design and complete the test matrix | Documentation review |
| 8 | Re-run full cross-document consistency audit | Static validation |
| 9 | Request separate schema implementation authorization | Explicit owner approval |
| 10 | Only then create migrations on a fresh branch from the latest approved baseline | Implementation gate |

## 13. Explicit non-claims

At this revision:
- No Laravel migration has been created or run.
- No SQL DDL has been executed.
- No PostgreSQL extension has been installed.
- No application code or tests have been implemented/run.
- DEC-044 remains the approved primary customer-facing lockout policy; DEC-045/DEC-046 approve primary technical direction and DEC-047 approves secondary network-throttle parameters. Shared-network impact validation remains mandatory before production activation.
- No exact physical schema, migration, SQL, application code, or test implementation has been authorized or completed.
- No existing booking, price, payment, or resource policy has been changed.
- The physical-schema proposal remains subject to separate review; shared-network impact validation is required before production activation.

---

## Revision History

| Version | Date | Description |
|---|---|---|
| 1.7 | 2026-12-27 | Added traceable public-tracking security test specification and updated companion proposal references; no tests executed and implementation/schema gates remain. |\n| 1.6 | 2026-12-27 | Updated to DEC-047 and Decision Register v2.9; secondary throttle policy is approved, while shared-network impact validation, exact physical schema, and implementation remain gated. Linked Security Design v1.4 and Physical Schema Proposal v1.3. |
| 1.5 | 2026-12-27 | Added proposed secondary prefix throttle parameters for owner review; approval was pending. |
| 1.4 | 2026-12-27 | Updated against Decision Register v2.7 and DEC-045/DEC-046; records owner-approved full canonical IP identity (/32 IPv4, /128 IPv6) within the composite identity. Authority metadata aligned to Physical Database Design v1.22; exact physical schema and implementation remain gated. |
| 1.3 | 2026-12-27 | Updated against Decision Register v2.6 and DEC-045; records owner-approved composite identity, PostgreSQL-ledger direction, separate network throttle, no success reset, opaque booking-scoped session, trusted-proxy identity, versioned HMAC, and fail-closed direction. Exact physical schema and implementation remain gated. |
| 1.2 | 2026-12-27 | Updated against Business Rules v1.3.5 and Decision Register v2.5; incorporated approved DEC-044 seven-day public-tracking block duration and exact expiry semantics while retaining technical storage/implementation as open design work. |
| 1.1 | 2026-12-27 | Rebased on Business Rules v1.3.4, Decision Register v2.4, DATABASE v1.6, ERD v1.4, and Physical Database Design v1.20; added candidate DEC-042 conflict-case/resolution-attempt mapping and operation-specific Vehicle guards without adding business statuses or authorizing implementation. |
| 1.0 | 2026-12-27 | Original pre-implementation audit against the earlier v1.3.3/v1.15 baseline. |
