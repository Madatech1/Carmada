# CARMADA — Technical Design Closure Proposal

**Document Type:** Pre-implementation technical design proposal  
**Version:** 1.1  
**Status:** Historical technical proposal — selected resource-lock recommendation incorporated by PR #22; remaining items are unresolved recommendations, not approvals  
**Date:** 2026-12-27  
**Baseline:** `feature/physical-database-design-v1-1` at `ab0edb6dc3e3e15f43b3a5cb3a8d3583d97afdfd`  
**Authorities:** Business Rules v1.3.3, Decision Register v2.3, Physical Database Design v1.15, DEC-036–DEC-043, Technical Design Readiness Audit v1.0

---

## 1. Purpose and approval boundary

This document advances the readiness work after the Technical Design Readiness Audit. It consolidates the remaining cross-workflow design questions into an actionable review package and distinguishes:

- approved business invariants that implementation must preserve;
- technical recommendations that can be adopted after design review;
- unresolved policy or technical choices that must remain open.

This document does not amend Business Rules or DEC-036–DEC-042. It does not authorize Laravel implementation, migrations, SQL DDL, PostgreSQL extension installation, or database changes. No new status value, tariff amount, temporary-block duration, or customer-facing step is approved here.

## 2. Baseline and authority checks

The following were read from the repository at the baseline commit:

| Artifact | Version / status |
|---|---|
| Business Rules | v1.3.3 FINAL |
| Decision Register | v2.2 Final Baseline |
| Physical Database Design | v1.17; canonical resource-first lock protocol incorporated; migration readiness staged |
| Technical Design Readiness Audit | v1.0; review proposal |
| Approved operational buffer | Vehicle 120 minutes; Driver 120 minutes |
| Maintenance conflict policy | DEC-042 approved |
| Tariff service/scope matrix | DEC-040 approved |
| Covered lifecycle transitions | DEC-041 approved |

The audit findings AUD-01 through AUD-08 remain design/implementation work items; merging the audit did not itself approve its proposals.

## 3. Decision classification

### 3.1 Already approved — do not reopen in technical implementation

1. Vehicle and Driver buffers are independently configurable, initially 120 minutes each, before and after the relevant service interval.
2. Unsafe/unfit Vehicles must not be dispatched.
3. Planned maintenance must identify overlapping active reservations using the Vehicle-buffered reservation interval. No second maintenance buffer is added.
4. Existing affected holds/bookings remain recorded and require explicit Admin resolution. They must not be silently cancelled, expired, released, repriced, or refunded.
5. Replacement must pass compatibility and availability checks; Regular Bus replacement must validate schedule inventory and each passenger seat mapping.
6. Replacement and required mapping/history changes are atomic. The original reservation remains intact if replacement fails.
7. Vehicle/route tariff scope follows DEC-040. Tariff amounts and the final component/key catalogue are not thereby approved.
8. Booking/payment/document/cancellation/refund/trip/check-in transitions covered by DEC-041 remain authoritative.
9. Public tracking uses booking code plus WhatsApp verification; no OTP, SMS, or WhatsApp API. Maximum five failed attempts in fifteen minutes, generic failures, and temporary blocking are approved.
10. High-risk Admin actions require action summary, current-password re-authentication, backend validation, and audit history under Business Rules §4.2.

### 3.2 Technical recommendations requiring design acceptance

The recommendations below are intended to close AUD-01, AUD-02, AUD-04, AUD-05, AUD-06, and AUD-07. They do not create new business policy.

## 4. Resource mutation and lock-order contract

### 4.1 Scope

The canonical lock protocol applies to transactions that create, modify, replace, or release Vehicle/Driver reservations, schedule assignments, maintenance blockers, or resource unavailability. It must be reviewed against every such workflow before implementation.

It is not a claim that every database transaction in Carmada must lock every table in one universal sequence. Payment-only, document-only, and read-only workflows should not acquire resource locks unless their approved side effects require resource mutation.

### 4.2 Proposed order

For a resource-mutating transaction:

1. Perform non-locking reads only to discover the complete candidate resource and parent-row IDs.
2. Lock all affected Vehicle parent rows in ascending ID order.
3. Lock all affected Driver parent rows in ascending ID order.
4. Lock all affected Schedule rows in ascending ID order.
5. Lock all affected Booking rows in ascending ID order.
6. Lock conflict/change/cancellation parent rows in a documented stable table order, then ascending ID.
7. Lock schedule-seat rows in ascending ID order.
8. Lock booking-passenger rows in ascending ID order.
9. Lock payment rows only if the same transaction's approved operation genuinely requires them.
10. Write reservation, seat mapping, allocation, history, and audit child rows after their required parents are locked.

The complete set of old and new resource IDs must be locked before a replacement changes either allocation. For Regular Bus, schedule/resource references are read without locking first; after Vehicle/Driver locks are acquired, the schedule assignment must be re-read and compared. If it changed, rollback and restart discovery rather than acquiring a newly discovered lower-order lock.

### 4.3 Mandatory transaction rules

- All code paths that can write a resource reservation or maintenance/unavailability blocker must serialize through the same resource parent lock.
- Availability reads performed before acquiring the resource lock are advisory only.
- Re-read all relevant reservation, maintenance, unavailability, schedule assignment, Vehicle fitness/lifecycle, and configuration facts after locks are acquired.
- Use half-open interval semantics `[start, end)`; apply the approved resource-specific buffer exactly once.
- Do not perform file scanning, external API calls, WhatsApp actions, or long-running I/O while database locks are held.
- Keep transactions bounded and deterministic.
- Retry only operations that are demonstrably idempotent, for a small bounded number of attempts with jitter, on recognized PostgreSQL deadlock/serialization failures. Exhaustion must return a safe failure; it must never be reported as success.
- Database exclusion/unique constraints remain final safeguards for same-table conflicts. They do not replace cross-table blocker checks.
- If a workflow cannot determine its complete lock set safely, it must abort/restart discovery rather than lock rows opportunistically out of order.

### 4.4 Workflow review matrix

| Workflow | Resource parents | Other parents | Required post-lock revalidation |
|---|---|---|---|
| New Regular Bus schedule allocation | Vehicle(s), Driver(s) | Schedule | Schedule still points to the discovered resources; no active conflicting assignment/blocker |
| Regular Bus booking/seat claim | Schedule Vehicle and Driver | Schedule, Booking, Seats | Schedule still bookable; inventory and seat claims remain available |
| Private rental/charter booking | Vehicle and applicable Driver | Booking | Vehicle/Driver eligibility, buffered interval, maintenance and unavailability |
| Reschedule or rental extension | Old and new Vehicle/Driver union | Schedule/Booking | Old allocation active; new interval compatible; no blocker or overlap |
| Vehicle/Driver reassignment | Old and new resource union | Schedule/Booking | Compatibility, fitness, lifecycle, capacity, and buffer |
| Planned Vehicle maintenance | Vehicle | Affected Schedule/Booking/conflict parents | Complete active reservation set and buffered overlap |
| Urgent unsafe Vehicle action | Vehicle | Affected operational records | Prevent new allocation immediately; preserve existing reservation history for resolution |
| Cancellation/expiry resource release | Allocated resource(s) | Booking and applicable workflow parent | Terminal outcome is effective; release has not already committed |
| Seat replacement | Schedule resource(s) | Schedule, Booking, affected passengers/seats | Every passenger mapping and target seat inventory remains valid |

This matrix is a starting point, not proof that every lock dependency in the current application has been inspected. Before code implementation, each row must be mapped to its concrete service method and exact tables.

### 4.5 Maintenance conflict transaction boundary

A planned maintenance commit and its initial conflict assessment should be atomic: either the blocker and all required conflict records are committed together, or none are. The maintenance blocker must prevent new conflicting allocations through the shared resource lock and blocker check.

Conflict resolution must retain the original reservation until replacement and required customer-impact steps succeed. A failed replacement must roll back all replacement writes and preserve the unresolved conflict and original allocation.

Urgent safety handling is different: immediately prevent new assignments and apply the existing fitness policy. Customer-resolution work must not delay the safety action.

## 5. Maintenance conflict logical records

Recommended logical responsibilities, without prescribing final table names:

| Record responsibility | Purpose | Integrity requirement |
|---|---|---|
| Maintenance blocker | Authoritative maintenance interval/reason/evidence reference | One source of truth for the committed blocking interval |
| Conflict case | Connects one blocker to one affected active reservation | Idempotent identity for blocker + reservation |
| Assessment history | Records each assessment/reassessment | Append-oriented; prior assessments remain traceable |
| Resolution attempt | Records each attempted retain/replacement/customer remedy | Failed attempts remain visible |
| Resolution outcome | Records successful resolution and old/new resource facts | Same transaction as effective allocation change |
| Audit event | Records actor, timestamp, reason, and before/after facts | Excludes secrets and sensitive document contents |

A conflict case must not become a competing source of truth for booking state or resource allocation. Exact physical representation, uniqueness, and lifecycle fields remain subject to the Physical Database Design review. Do not invent a reopen status. A successful resolution is terminal for that blocker/reservation pair unless a separately approved workflow says otherwise.

## 6. Public tracking security design

### 6.1 Approved behavior

The customer-facing flow remains booking code plus WhatsApp verification. The approved maximum is five failed attempts within fifteen minutes, followed by temporary blocking. Error messages must not reveal which input was incorrect. No OTP, SMS, or automated WhatsApp integration is added.

### 6.2 Proposed implementation controls

- Normalize the submitted WhatsApp number to one canonical format before comparison.
- Compare against the booking's immutable contact snapshot, not a mutable customer profile.
- Use a keyed HMAC digest for verification comparison where appropriate; keep the secret outside source control and database rows. Support key versioning for rotation.
- Store rate-limit state in a durable shared backend, not process-local memory.
- Make failure counting, threshold checking, and block activation atomic under concurrent requests.
- Derive rate-limit keys from privacy-preserving keyed digests and a bounded client/network bucket; do not store raw WhatsApp values in rate-limit keys.
- Return the same public error shape for unknown booking code, incorrect WhatsApp value, and blocked attempts.
- After successful verification, create a short-lived, booking-scoped server-side tracking session. Store only a token hash; set Secure, HttpOnly, and SameSite cookie attributes. Re-authorize each tracking request.
- Never expose full contact values, NIK, detailed passenger data, payment evidence, identity documents, internal IDs, or storage paths.
- Never log raw verification values or bearer tokens.

### 6.3 Policy value still unresolved

Business Rules v1.3.3 and DEC-008 specify temporary blocking but do not specify its exact duration or reset semantics beyond the fifteen-minute failed-attempt window. Therefore:

- Do not select a duration in code or documentation as if approved.
- Keep the exact duration as an explicit owner decision before production enforcement.
- Until decided, implementation planning may define the mechanism and tests parametrically, but must not activate an invented production duration.
- Do not silently assume the block duration equals fifteen minutes; the attempt window and block duration are different policy concepts.

## 7. Tariff catalogue design recommendation

### 7.1 Approved service/scope matrix

| Service | Scope | Approved components |
|---|---|---|
| Regular Bus | Route | Fare per seat |
| Private Bus Charter | Vehicle | 1/2/3-day packages, extra-day, package mileage allowance, excess-km rate |
| Car With Driver | Vehicle | 12h/24h packages; overtime 10% of selected package per billed hour |
| Car Self-Drive | Vehicle | 24h tariff; late return 10% of 24h tariff per billed hour after one-hour grace |

### 7.2 Proposed typed catalogue

Candidate component identities:

- `route_seat_fare`
- `package_1_day`, `package_2_day`, `package_3_day`
- `extra_day_rate`
- `package_mileage_allowance_km`
- `excess_km_rate`
- `package_12_hour`, `package_24_hour`

Recommended interpretation:

1. Treat money and mileage as different value kinds. A row must contain exactly the value field appropriate to its component; do not represent kilometres as IDR.
2. Associate each Charter mileage allowance with a specific package discriminator (1, 2, or 3 days). A single unqualified allowance key is ambiguous because each package may have a different allowance.
3. Keep overtime percentage, late-return percentage, and grace period out of the Admin-editable tariff catalogue; they are already defined by approved Business Rules.
4. Define one canonical uniqueness/effective-period key before adding constraints: service type + scope ID + component key + package discriminator where applicable.
5. Use half-open effective periods and serialize concurrent Admin tariff changes. Preserve immutable price snapshots on existing bookings.
6. Define zero-value validity per component before final constraints.

The proposed package discriminator and typed value representation require technical review. They do not approve new tariff amounts, mileage values, or maximum duration.

## 8. Vehicle bookability and dispatch guard

Keep stored status dimensions separate. Do not introduce new status values or a broad guessed CHECK constraint.

A shared backend domain guard should evaluate, at minimum:

- lifecycle/publication eligibility for the requested operation;
- current fitness eligibility;
- committed maintenance and unavailability blockers;
- active reservations using the correct Vehicle/Driver buffers;
- service compatibility, capacity, and required facilities;
- valid operational configuration, including fail-safe handling when buffer configuration is missing/invalid.

Use the same authoritative guard for customer booking availability, Admin assignment/change, and final dispatch/handover checks, with operation-specific requirements. A positive search result is not a reservation guarantee; the transactional write must repeat the checks after acquiring locks.

Urgent unsafe/unfit handling must block dispatch and new assignments immediately. Maintenance completion alone must not restore bookability; recorded completion and fitness confirmation are both required under DEC-042.

The complete allowed combinations and transitions of Vehicle availability, fitness, and lifecycle remain subject to the deferred workflow approval. Do not infer them from labels or UI choices.

## 9. Admin re-authentication and audit

Business Rules §4.2 already requires current-password re-authentication for high-risk actions, including important operational changes and replacement of an active Vehicle/Driver.

Recommended mapping for review:

- Commit planned maintenance that affects existing active reservations: classify as high-risk because it changes operational allocation conditions and can trigger customer-impact resolution.
- Resolve a maintenance conflict by replacing an active Vehicle/Driver or changing active passenger-seat mappings: require re-authentication under the existing replacement/high-risk rule.
- Apply urgent unsafe/unfit restrictions: safety action must not be delayed by a customer-resolution workflow. Re-authentication must not become a blocker to immediately preventing dispatch; record the actor, reason, timestamp, and audit event. Whether a post-action re-authentication/confirmation is additionally required is a separate security design review.
- Routine read-only maintenance viewing/searching does not require re-authentication.

This mapping is a recommendation for explicit review against the approved high-risk definition. It does not add a second Admin role or advanced RBAC.

## 10. Minimum verification matrix before implementation sign-off

### Resource concurrency and maintenance

- Booking vs planned maintenance race: exactly one valid serialized outcome; no missed conflict.
- Maintenance assessment is idempotent; retries do not duplicate open conflict cases.
- Maintenance blocker and conflict assessment commit or roll back together.
- Reschedule/extension vs maintenance race.
- Vehicle replacement vs new booking race.
- Multi-resource replacement locks IDs in ascending order.
- Schedule assignment changed while a request waits for resource locks is detected after re-read.
- Failed replacement preserves old reservation and unresolved conflict.
- Regular Bus replacement validates every passenger mapping and target inventory.
- Urgent unfit handling blocks new assignment/dispatch without deleting or releasing existing reservations.
- Maintenance completion without fitness confirmation does not restore bookability.
- Deadlock/serialization retries do not duplicate booking, reservation, conflict, audit, or notification effects.

### Tracking

- Correct normalized contact succeeds; wrong contact and unknown booking produce indistinguishable failures.
- Five failures inside the fifteen-minute window trigger temporary blocking.
- Concurrent requests cannot bypass the limit.
- Rate-limit state is shared across application instances.
- Block duration and reset semantics match the separately approved policy value.
- Tracking session is short-lived, booking-scoped, and cannot access another booking.
- Public payloads and logs contain no prohibited PII, evidence paths, credentials, or tokens.

### Tariff and pricing

- Each service accepts only its approved scope.
- Both-null and both-populated route/vehicle scope are rejected.
- Charter allowance is associated with the selected package.
- Typed value validation rejects money/km field confusion.
- Formula percentages/grace period cannot be edited independently.
- Concurrent overlapping effective tariff periods are rejected.
- Existing booking snapshots remain unchanged after tariff revision.
- Calculations use integer-safe IDR arithmetic.

### Admin and audit

- High-risk action summary is shown before re-authentication.
- Wrong current password prevents the high-risk action and is not logged.
- Successful high-risk action records actor, timestamp, reason, and before/after facts.
- Urgent safety restriction is not delayed by ordinary customer-resolution steps.
- Audit records exclude secrets and sensitive document contents.

## 11. Remaining explicit decisions and gates

| Item | Current state | Required next action |
|---|---|---|
| Temporary tracking block duration/reset behavior | Not specified by Business Rules v1.3.3 | Project Owner policy decision |
| Typed tariff component catalogue | Proposed in tariff proposal v1.1; not yet approved as physical schema | Complete technical review and confirm component/discriminator model |
| Charter mileage allowance package discriminator | Proposed in tariff proposal v1.1 | Confirm package-row representation and immutable booking snapshot |
| Charter extra-day billing | Approved by DEC-043 | Implement only after separate implementation authorization; test exact boundaries and partial-day rounding |
| Charter extra-day mileage allowance | Not specified | Project Owner policy decision; do not assume a daily increment or repeated package allowance |
| Canonical resource-first lock order | Incorporated in Physical Database Design v1.16 by merged PR #22 | Verify implementation paths and concurrency tests against Physical Database Design v1.19 §§8.2–8.9 |
| Physical conflict-case/history schema | Logical responsibilities proposed | Complete physical schema review |
| Maintenance re-auth mapping | Existing broad high-risk rule; exact mapping proposed | Confirm action classification |
| Vehicle bookability/dispatch combinations | Deferred | Approve complete workflow/guard matrix before CHECK constraints |
| Target PostgreSQL/provider and extension privileges | Environment-dependent | Verify deployment target |
| Migration implementation scope | Not authorized | Separate explicit Project Owner authorization |

## 12. Recommended next sequence

1. Complete technical review of the typed tariff component catalogue and package-discriminated Charter mileage representation; do not invent tariff values.
2. Obtain the Project Owner policy decision on whether Charter extra days add mileage allowance.
3. Obtain the Project Owner policy decision for public tracking temporary-block duration and reset semantics.
3. Review exact maintenance action re-authentication mapping without delaying urgent safety restrictions.
4. Complete the Vehicle bookability/dispatch guard and allowed-combination matrix without inventing statuses.
5. Complete the physical conflict-case/history schema review for DEC-042.
6. Verify target PostgreSQL/provider version and `btree_gist` privileges.
7. Verify application lock paths and execute PostgreSQL concurrency tests against the canonical protocol.
8. Prepare a migration implementation plan for separate explicit Project Owner approval.

## 13. Explicit non-claims

This proposal does not claim that:

- any Laravel application workflow or test has been implemented;
- any migration or SQL DDL has been created or executed;
- `btree_gist` has been installed;
- the local database or deployment database has been modified;
- a temporary tracking block duration or new tariff value has been approved;
- the proposals in this document are binding until reviewed and accepted.

## Change control

Any accepted change must identify the affected rule/design section, whether it changes business policy or only technical representation, migration/history impact, and required tests/documentation.
