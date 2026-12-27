# CARMADA — Resource Lock-Order Reconciliation

**Document Type:** Technical consistency finding and implementation gate  
**Version:** 1.0  
**Status:** Incorporated — superseded as an active implementation gate by Physical Database Design v1.17  
**Date:** 2026-12-27  
**Original repository baseline:** `feature/physical-database-design-v1-1` at `b5e4b258ad4e35075ecaedbff8c27d48ac8f273b`
**Incorporated by:** Physical Database Design v1.16, merged PR #22 (merge commit `32940e025132c6e6712faaa08eec155483969898`)  
**Reviewed authorities:** Business Rules v1.3.3, DECISIONS v2.2, Physical Database Design v1.15, DEC-039, DEC-041, DEC-042, Technical Design Readiness Audit v1.0, Technical Design Closure Proposal v1.0

---

## 1. Executive finding

A material lock-order inconsistency remains between the current Physical Database Design and the approved maintenance-conflict workflow:

- Physical Database Design §8.2 currently locks `bookings` or `schedules` before `vehicles` and `drivers`.
- DEC-042 requires planned maintenance/unavailability to lock the Vehicle parent before examining and resolving affected Schedule/Booking reservations.
- The merged Technical Design Closure Proposal v1.0 recommends resource-parent-first ordering for resource-mutating workflows.

These orders cannot safely coexist as independent conventions. A booking/change transaction that holds a Schedule/Booking lock while waiting for a Vehicle lock can deadlock with a maintenance transaction that holds the Vehicle lock while waiting for that Schedule/Booking lock.

**Recommendation:** replace the resource-mutating workflow lock order in Physical Database Design §8.2 with one canonical resource-parent-first protocol, while explicitly excluding workflows that do not mutate resource allocation. This is a technical consistency correction needed to implement DEC-042 safely; it does not change business policy.

## 2. Verified source comparison

| Source | Existing statement | Assessment |
|---|---|---|
| Physical Database Design §8.2 | Booking/Schedule → Vehicle → Driver → seats/passengers/payments → dependent rows | Conflicts with maintenance-first resource serialization |
| Physical Database Design §8.5 | Vehicle/Driver reservation flow locks Booking/Schedule parent before Vehicle/Driver | Same inversion risk |
| DEC-042, item 1 | Lock Vehicle parent before discovering/rechecking overlapping active reservations | Approved policy/serialization requirement |
| Technical Design Closure Proposal §4 | Vehicle parents → Driver parents → Schedule → Booking → conflict/change/cancellation parents → seat/passenger/payment rows | Recommended canonical direction |
| DEC-039 | Separate Vehicle/Driver buffers, each initially 120 minutes before/after service interval | Must be applied after locks and revalidation |

## 3. Deadlock scenario

The following is a conceptual concurrency example, not a claim that a production deadlock has already occurred:

1. Transaction A begins a booking/reschedule operation and locks a Schedule or Booking row.
2. Transaction B begins planned maintenance and locks the Vehicle parent as required by DEC-042.
3. Transaction A then waits for the Vehicle parent.
4. Transaction B discovers the affected Schedule/Booking and waits for that row.
5. Each transaction waits for a lock held by the other.

A consistent global order removes this circular wait pattern when every participating write path follows the same protocol.

## 4. Proposed canonical lock protocol

### 4.1 Scope

Apply this order only to transactions that create, modify, replace, or release Vehicle/Driver reservations, Regular Bus Schedule resource assignments, maintenance blockers, or resource unavailability.

Read-only availability queries and payment/document-only workflows do not acquire resource locks unless their own approved side effects require resource mutation.

### 4.2 Discovery and lock sequence

1. **Non-locking discovery:** read candidate resource IDs and parent references only to determine the complete lock set. These reads do not establish availability.
2. **Vehicle parent rows:** lock all affected Vehicle IDs in ascending order.
3. **Driver parent rows:** lock all affected Driver IDs in ascending order.
4. **Schedule parent rows:** lock all affected Schedule IDs in ascending order.
5. **Booking parent rows:** lock all affected Booking IDs in ascending order.
6. **Conflict/change/cancellation parent rows:** lock in a documented stable table order, then ascending IDs.
7. **Schedule-seat rows:** lock ascending IDs.
8. **Booking-passenger rows:** lock ascending IDs.
9. **Payment rows:** lock ascending IDs only if required by the same approved operation.
10. **Dependent rows:** reservation, seat claim, allocation, mapping, history, and audit children after their required parents.

For each entity class, lock the complete known ID set in ascending order. Do not lock one row, discover another lower-ID row, and then continue out of order.

### 4.3 Revalidation rules

- After resource-parent locks are acquired, re-read Schedule assignments and all resource references.
- If a Schedule now points to a different Vehicle/Driver than the discovered lock set, rollback and restart discovery with the new complete set. Never acquire a newly discovered resource lock after Schedule/Booking locks have already been taken.
- Re-read active reservations, maintenance, unavailability, fitness, lifecycle, service compatibility, and resource-specific buffer configuration after the relevant locks are held.
- Treat all pre-lock availability results as advisory.
- Apply Vehicle and Driver buffers independently, exactly once, using the approved values/configuration semantics in DEC-039.
- Use `[start, end)` overlap semantics.
- If required buffer configuration is missing or invalid, fail safely; never treat it as zero.
- Keep external API calls, file scanning, notifications, and other long-running I/O outside the locked transaction.

### 4.4 Important implementation distinction

A Regular Bus booking needs the Schedule to discover the assigned Vehicle/Driver, but that does not require locking the Schedule first:

- Read the Schedule and its assigned resources without a lock.
- Lock the discovered Vehicle and Driver parents in canonical order.
- Lock the Schedule row.
- Re-read the Schedule assignment.
- If it changed, rollback/retry discovery.
- Then lock the requested Schedule-seat rows and continue booking validation/writes.

The same principle applies to reschedule, replacement, cancellation/expiry release, and maintenance impact resolution: discover first without locks, acquire the full resource-first lock set, then revalidate and mutate.

For a new booking with no Booking row yet, create the Booking only after the resource/Schedule/seat checks are protected by the transaction. For an existing Booking change, lock its Booking row only after all affected resource parents and Schedule rows.

## 5. Required workflow adaptations

| Workflow | Canonical lock sequence | Critical invariant |
|---|---|---|
| Regular Bus booking | Discover Schedule resources → Vehicle(s) → Driver(s) → Schedule → Booking (new row) → seats | Re-read Schedule assignment before seat claim |
| Regular Bus schedule resource assignment | Discover old/new resources → all Vehicle(s) → all Driver(s) → Schedule | One active Vehicle and Driver; no overlap |
| Private rental/charter booking | Discover requested resources → Vehicle → Driver if applicable → Booking creation | Recheck buffered global conflicts and eligibility |
| Reschedule / extension | Discover old+new resources → all Vehicle(s) → all Driver(s) → Schedule(s) → Booking | Old allocation retained unless new allocation commits |
| Vehicle/Driver replacement | Discover old+new resource union → sorted Vehicle(s) → sorted Driver(s) → Schedule(s) → Booking(s) → seat/mapping rows | Replacement is atomic; no premature old release |
| Planned Vehicle maintenance | Vehicle → affected Schedule(s) → Booking(s) → conflict parents | DEC-042 impact set is complete after lock |
| Urgent unsafe Vehicle restriction | Vehicle → affected operational parents as needed | Block new assignment/dispatch immediately; preserve existing reservation history |
| Cancellation/expiry release | Discover allocated resources → sorted Vehicle(s) → sorted Driver(s) → Schedule(s) → Booking → workflow parent → claims/reservations | Release only after terminal outcome is effective |
| Payment-only verification | Booking/payment order defined by financial workflow; no resource lock unless resource state changes | Do not introduce resource locks unnecessarily |

## 6. Transaction retry and idempotency

- Retry only recognized PostgreSQL deadlock/serialization failures.
- Use a small bounded retry count with jitter.
- Retried operations must be idempotent and protected by operation-scoped idempotency keys/unique constraints.
- A retry must repeat discovery and acquire the complete lock set from the beginning.
- Never continue a failed transaction or acquire missing locks after an error.
- If retries are exhausted, return a safe conflict/retry result; do not report success.
- Tests must prove retries do not duplicate bookings, reservations, seat claims, conflict cases, audit events, or customer notifications.

## 7. Required documentation correction

Before application implementation, update these Physical Database Design sections together:

1. **§8.2 Lock order baseline:** replace Booking/Schedule-first ordering for resource-mutating transactions with the canonical resource-parent-first sequence.
2. **§8.3 Regular Bus booking:** add non-locking Schedule/resource discovery, resource-parent locks, Schedule re-read, then seat locks.
3. **§8.4 Seat replacement/reschedule:** discover old/new resources first; acquire sorted resource locks before Schedule/Booking/seat locks.
4. **§8.5 Vehicle and Driver reservation:** move Vehicle/Driver locks before Booking/Schedule locks and state post-lock revalidation.
5. **§8.8 Cancellation/expiry:** discover allocated resources first and acquire their locks before Booking/workflow/claim rows.
6. **§8.9 Refund:** keep financial-only lock dependencies separate; only include resource locks if the approved cancellation/release is part of the same transaction.

Do not change DEC-042 or Business Rules to fit the old lock order. The physical lock protocol must support the already-approved maintenance serialization rule.

## 8. Required verification tests

- Booking vs planned maintenance concurrent race.
- Schedule resource reassignment vs Regular Bus booking.
- Vehicle replacement vs new booking.
- Reschedule/extension vs maintenance.
- Cancellation/expiry release vs new booking.
- Two simultaneous multi-resource replacements with opposite requested resource order; both must acquire locks in canonical ascending order.
- Schedule assignment changes between discovery and lock acquisition; transaction must restart rather than acquire a late lock.
- Driver and Vehicle conflicts independently using their 120-minute initial buffers.
- Missing/invalid buffer configuration fails closed.
- PostgreSQL deadlock/serialization retry repeats complete discovery and does not duplicate side effects.
- Failure during replacement preserves the old active allocation and unresolved conflict.
- Query/lock instrumentation confirms every resource-mutating path follows the same parent-first order.

## 9. Approval and implementation boundary

This document recommends a technical correction to reconcile the existing Physical Database Design with approved DEC-042 and the merged technical proposal. It does not:

- create a new business rule or alter customer policy;
- approve new Vehicle/Driver statuses;
- decide maintenance state values or new physical conflict tables;
- authorize Laravel application code, migrations, raw SQL, triggers, extension installation, or database changes;
- claim that a deadlock has already occurred or that concurrency tests have been run.

The canonical lock protocol was incorporated into Physical Database Design v1.16 and merged through PR #22. This document is retained as the historical rationale and detailed source for that correction. The current implementation gate is to map every resource-mutating code path to §§8.2–8.9 of Physical Database Design v1.17 and execute the required concurrency tests before migrations are authorized.

## 10. Change control

Any deviation from the canonical order must document the exact lock dependency, explain why it cannot follow the protocol, demonstrate absence of a lock cycle against every interacting workflow, and include a reproducible concurrency test. No service-specific alternative lock order may be introduced informally.
