# CARMADA — Technical Design Readiness Audit

**Document Type:** Pre-implementation technical design audit  
**Version:** 1.0  
**Status:** Review proposal — no schema or implementation authorization  
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1` at `2a55246198062936af2acaf98c73a4ae732376bb`  
**Authorities:** Business Rules v1.3.3, Decision Register v2.2, Physical Database Design v1.15, DEC-036–DEC-042

---

## 1. Purpose and boundary

This audit converts already-approved business rules into a prioritized technical-design worklist. It identifies gaps that must be closed before Laravel migrations and application implementation can be considered ready.

This document is a **technical proposal**, not a new business decision. It does not amend DEC-036–DEC-042, approve new customer-facing behavior, select unresolved status values, authorize schema changes, or authorize database operations.

No migration, SQL DDL, extension installation, or database modification is part of this document.

## 2. Baseline verified

The following facts were checked against the repository baseline named above:

- Physical Database Design is v1.15 and identifies Business Rules v1.3.3 as authority.
- Decision Register is v2.2.
- Booking lifecycle, aggregate payment, payment-proof verification, Self-Drive document verification, cancellation, refund, trip, and passenger check-in transitions are specified under DEC-041.
- Vehicle and Driver buffers are independently configurable, initially 120 minutes each, applied before and after the relevant service interval.
- DEC-040 approves the tariff service-to-scope matrix, but not the complete tariff component/configuration-key catalogue.
- DEC-042 approves safety-first maintenance conflict handling while preserving existing reservations for explicit Admin resolution.
- Public booking tracking requires booking code plus WhatsApp verification, maximum five failed attempts within fifteen minutes, temporary blocking, generic errors, and privacy masking.
- The local PostgreSQL environment previously reported PostgreSQL 18.6 and `btree_gist` available but not installed. This is local-environment evidence only; target deployment compatibility and privileges remain to be checked.

## 3. Priority findings

| ID | Priority | Finding | Required design outcome |
|---|---|---|---|
| AUD-01 | P0 | DEC-042 physical state and conflict audit model is not mapped. | Define conflict case lifecycle, reservation links, resolution records, and atomic replacement contract without inventing business states. |
| AUD-02 | P0 | Existing lock-order guidance does not fully describe maintenance/replacement concurrency. | Establish one global resource-first lock protocol and retry/deadlock behavior for every resource-mutating workflow. |
| AUD-03 | P0 | Public tracking verification mechanism remains TBD. | Define safe matching, rate-limit storage, generic response, privacy boundaries, and abuse tests without OTP/API. |
| AUD-04 | P0 | Tariff scope is approved but tariff component/key catalogue remains open. | Define a controlled catalogue mapped to DEC-040 formulas; keep amounts configurable and avoid independently editable formula percentages. |
| AUD-05 | P0 | Vehicle availability/fitness/lifecycle combinations remain deferred. | Define guards for bookability/dispatch separately from stored statuses; obtain owner approval before adding transitions or CHECKs. |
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
- **Conflict case:** one case per affected active resource reservation and maintenance blocker. It identifies the blocker, original reservation, conflict assessment time, and current unresolved/resolved outcome.
- **Resolution attempt:** append-only history of each proposed resolution, including retain-original, replacement, or existing-policy customer remedy. Failed attempts remain visible.
- **Resolution evidence:** references the Admin actor, reason, old/new resource identifiers, compatibility-check result, customer communication/consent outcome where required, and timestamps.
- **Audit event:** append-only operational audit record; sensitive identity/payment document contents and secrets are excluded.

Do not create a second competing source of truth for the booking or resource reservation. Conflict records describe the exception and its resolution; booking and resource reservation remain authoritative for the actual allocation.

### 4.3 Recommended uniqueness/idempotency semantics

- A conflict case must be idempotently identifiable by the maintenance blocker and affected active reservation, so retrying conflict detection cannot create duplicate open cases.
- Re-running assessment after an interval/reason edit must preserve the prior assessment history and record a new assessment revision/event.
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
7. Create or update idempotent conflict cases for all matches; preserve existing cases/history.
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

The customer enters booking code plus WhatsApp verification. Maximum five failed attempts within fifteen minutes, followed by temporary blocking. Errors are generic and must not disclose whether booking code or WhatsApp value was incorrect. No OTP, SMS, or WhatsApp API is part of MVP.

### 6.2 Proposed backend design (no new customer-facing step)

- Normalize the submitted WhatsApp number using one canonical Indonesian/international format before comparison.
- Resolve the booking code without revealing whether it exists. Do not return distinct responses for unknown code, mismatched number, blocked attempts, or expired/nonexistent records.
- Compare the submitted number to the booking's immutable contact snapshot using a constant-time comparison where a keyed digest is used.
- Prefer a keyed HMAC digest for the verification comparison, with the secret held outside the database/repository; retain the original contact snapshot only for legitimate booking operations. Key rotation must support versioned digests.
- Rate-limit using a durable shared store, not per-process memory. The counter key should be derived from a keyed digest of normalized booking-code input plus a privacy-preserving client/network bucket; do not store raw WhatsApp numbers in rate-limit keys.
- Make increment/check/block atomic so parallel requests cannot exceed the five-failure policy. Expire the failure window after fifteen minutes according to the approved policy; define the temporary-block duration as an explicit owner decision if the authoritative Business Rules do not already specify it.
- Use a generic response and similar response shape/timing for all failed verification paths.
- On success, issue a short-lived, scoped server-side tracking session/token. It must be random, stored hashed, HttpOnly, Secure, SameSite, and limited to the single booking. It must not be a permanent bearer URL or expose internal file references.
- Re-check authorization on every tracking endpoint. Never expose full phone/email, passenger personal data, NIK, payment evidence, identity documents, private storage paths, or internal IDs.
- Do not place raw verification credentials or session tokens in logs, analytics, URLs, or referrers.

### 6.3 Required tests

- Correct booking code + correct normalized WhatsApp value succeeds.
- Incorrect code, incorrect WhatsApp, and nonexistent booking produce indistinguishable failure responses.
- Five failures within fifteen minutes trigger the approved temporary block.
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
| 2 | Finalize DEC-042 logical conflict case and audit model | Technical design review |
| 3 | Finalize tariff key/type catalogue | Owner approves semantics; technical review maps storage |
| 4 | Finalize tracking verification and temporary-block duration if not already explicit | Confirm policy authority; technical review |
| 5 | Finalize Vehicle/Driver bookability and dispatch guards | Owner-approved workflow |
| 6 | Finalize Admin re-authentication classification for maintenance actions | Owner approval |
| 7 | Update Physical Database Design and test matrix | Documentation review |
| 8 | Re-run full cross-document consistency audit | Static validation |
| 9 | Request separate schema implementation authorization | Explicit owner approval |
| 10 | Only then create migrations on a fresh branch from the latest approved baseline | Implementation gate |

## 13. Explicit non-claims

At this revision:
- No Laravel migration has been created or run.
- No SQL DDL has been executed.
- No PostgreSQL extension has been installed.
- No application code or tests have been implemented/run.
- No new business decision is approved.
- No existing booking, price, payment, or resource policy has been changed.
- The technical proposals require review before they become normative design.
