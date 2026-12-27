# CARMADA — DEC-042 Proposal: Maintenance Conflicts with Existing Resource Reservations

**Document Type:** Project Decision Proposal  
**Status:** Proposed — Pending Project Owner Approval  
**Date:** 2026-12-27  
**Scope:** Vehicle maintenance/unavailability that overlaps an already-persisted Vehicle reservation  
**Authority:** No business rule is changed until this proposal is explicitly approved and incorporated into the authoritative documents.

---

## 1. Problem Statement

The current approved rules establish that:

- A maintenance period blocks new bookings and schedule changes that overlap it.
- A Vehicle/Driver resource hold begins when the booking and resource hold are successfully persisted, including bookings in `created`, `awaiting_payment`, and `pending_verification`.
- A pending booking continues to block its held resource until expiry/cancellation becomes effective and release is committed.
- Vehicle availability, fitness, and lifecycle are separate dimensions.
- A Vehicle must not be returned to bookable status until maintenance is complete and fitness is confirmed.
- A Vehicle that is unfit or unsafe must not be forced into service.

However, the rules do not fully specify what happens when Admin records a newly discovered maintenance/unavailability period that overlaps one or more existing reservations. The missing workflow must cover confirmed bookings and pre-confirmation holds without silently deleting, moving, or releasing customer reservations.

## 2. Recommended Decision

Adopt a **safety-first, reservation-preserving conflict workflow**:

1. **Maintenance takes precedence over dispatch safety.** If an authorized inspection or operational assessment determines that a Vehicle is unsafe/unfit, it must not be dispatched, even if an existing reservation overlaps the maintenance period.
2. **Do not silently cancel or release existing reservations.** Creating a maintenance record must not automatically cancel bookings, expire payment deadlines, release resource reservations, alter prices, or trigger refunds.
3. **Persist the maintenance record and identify every overlapping reservation.** The conflict check must use the approved Vehicle buffer semantics (currently 120 minutes before and after the service interval) and must include all resource holds that are still active, regardless of booking payment/confirmation state.
4. **Mark the conflict as requiring Admin resolution.** The affected Vehicle must be excluded from new booking choices and conflicting changes/extensions. Existing reservation records remain intact while the resolution is pending.
5. **Resolve each affected reservation explicitly.** Admin must assess, record, and authorize one of the following outcomes:
   - retain the original Vehicle only if maintenance/inspection confirms it is fit and the maintenance window can be safely rescheduled without violating operational requirements;
   - assign a suitable replacement Vehicle after checking lifecycle, fitness, service compatibility, capacity/specification, schedule conflicts, and the approved buffer;
   - if no valid replacement or safe service can be provided, follow the applicable service-specific customer choice, cancellation, and remedy rules already approved in the Business Rules.
6. **Customer impact must be handled before applying a material replacement/change.** Obtain customer consent wherever required by the applicable service policy. For Regular Bus, follow the existing replacement-vehicle requirements, including capacity/seat-layout validation, seat mapping, and customer-impact resolution. Do not generalize Regular Bus seat-mapping rules to other services.
7. **Apply resource changes atomically.** A replacement must be validated and persisted in one transaction with concurrency protection. Do not release the old Vehicle reservation until the replacement reservation and any required mapping/customer-impact steps have succeeded. A failed operation leaves the original reservation unchanged and visible for further Admin action.
8. **Record a complete audit trail.** Record maintenance reason, source/inspection evidence reference where applicable, affected reservation IDs, conflict assessment, proposed and final resolution, old/new Vehicle, customer communication/consent outcome, Admin actor, timestamps, and before/after values. Do not place sensitive document contents or secrets in audit logs.
9. **Close the conflict only after verified resolution.** A maintenance conflict must remain visibly unresolved until each affected reservation has a recorded disposition and the relevant resource/booking state is consistent.

## 3. Explicit Boundaries

This proposal does not:

- change customer cancellation percentages, refund entitlements, payment deadlines, or service-failure remedies;
- authorize automatic cancellation, automatic rescheduling, or automatic refund;
- permit an unfit Vehicle to operate;
- change Driver scheduling policy (Driver unavailability requires a separate workflow if its operational consequences differ);
- define new Vehicle availability, fitness, maintenance, or lifecycle status values;
- prescribe a physical table, column, trigger, or Laravel implementation;
- authorize migrations, SQL execution, database changes, or application implementation.

Existing service-specific Business Rules remain authoritative. Where those rules do not define a particular customer remedy or consent requirement, Admin must not invent one; the unresolved policy must be escalated for Project Owner decision before applying that remedy.

## 4. Required Workflow and Acceptance Criteria

| Scenario | Required outcome |
|---|---|
| Maintenance overlaps no existing reservation | Save maintenance; block conflicting new bookings/changes; restore bookability only after maintenance completion and fitness confirmation. |
| Maintenance overlaps a booking in `created`, `awaiting_payment`, or `pending_verification` | Preserve the hold; flag conflict; do not auto-expire or release; Admin resolves explicitly. |
| Maintenance overlaps a confirmed booking | Preserve booking and resource history; prevent unsafe dispatch; Admin arranges an approved resolution and required customer consent. |
| Vehicle is assessed unfit/unsafe | Vehicle cannot be dispatched regardless of booking status; follow the resolution workflow. |
| Replacement Vehicle is proposed | Validate fitness, lifecycle, compatibility, capacity/specifications, all-service schedule conflicts, and buffers; apply atomically. |
| Replacement persistence fails | Roll back; original reservation remains unchanged; conflict remains open. |
| No safe/suitable replacement exists | Apply only the already-approved service-specific failure/cancellation remedy; do not invent a remedy. |
| Maintenance is completed | Do not automatically mark Vehicle available; require recorded fitness confirmation and Admin approval. |
| Two Admin operations concurrently alter maintenance/replacement/reservation | Serialize with consistent resource locking; prevent double allocation and partial state. |

## 5. Required Tests Before Implementation

- Maintenance period overlapping each active resource-hold booking state.
- Maintenance interval overlap caused only by the Vehicle pre-buffer or post-buffer.
- Existing reservation preserved when maintenance conflict is recorded.
- New booking and conflicting schedule changes rejected while maintenance is active.
- Replacement Vehicle invalid due to unfit, inactive/retired, incompatible, insufficient capacity, or overlapping reservation.
- Replacement transaction rollback preserves original resource reservation.
- Concurrent maintenance creation and booking/replacement operations cannot bypass conflict checks.
- Every affected reservation remains visible until explicit resolution.
- Customer consent and service-specific remedy gates are enforced where applicable.
- Maintenance completion alone does not make the Vehicle bookable without fitness confirmation.
- Audit records contain actor, timestamp, reason, affected records, and before/after values without sensitive file contents.

## 6. Open Questions Requiring Owner Confirmation

The recommendation above is deliberately conservative. The Project Owner should confirm:

1. Whether the safety-first, reservation-preserving workflow is approved as the default.
2. Whether a maintenance conflict affecting an unconfirmed booking should be resolved through the same explicit Admin resolution workflow (recommended), rather than automatic expiry/release.
3. Whether Driver unavailability should be handled by a separate equivalent decision after the Vehicle workflow is settled.

Until approval, this document remains a proposal and must not be treated as an approved business rule.

---

## 7. Source Baseline Reviewed

- `docs/CARMADA_BUSINESS_RULES_MASTER_v1.3.1_FINAL.md` §7.4–7.5, §8.7, §10, §11, §12.1–12.7.
- `docs/DECISIONS.md` DEC-029, DEC-031, DEC-032, DEC-033, DEC-039, DEC-041.
- `docs/PHYSICAL_DATABASE_DESIGN.md` §5 resource reservations, §10 status dimensions, §11 required tests, §12 staged confirmation, §13 migration gate.
- `docs/DATABASE.md` resource reservation and migration-readiness sections.

## 8. Related Baseline Consistency Findings

The source review also found stale text that must be reconciled in the next documentation-only correction:

- Business Rules v1.3.1 §12.5 still says the Vehicle/Driver buffer duration is TBD, while the approved DEC-039 amendment sets each value to 120 minutes.
- Physical Database Design v1.13 §13 still describes the numeric buffers as unresolved/TBD in its migration checklist and baseline summary, despite §12 already recording 120 minutes.
- Physical Database Design §13 still labels the baseline as v1.12 in one paragraph although the document header is v1.13.

These are documentation consistency defects, not new policy decisions. They do not change the approved two-hour buffer values and must be corrected before migration implementation planning is finalized.
