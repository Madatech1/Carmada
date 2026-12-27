# CARMADA --- Database Design Baseline

**Status:** Final Conceptual Database Design Baseline\
**Version:** 1.7\
**Date:** 2026-12-26\
**Database Engine:** PostgreSQL\
**Business Rules Reference:**
`CARMADA_BUSINESS_RULES_MASTER_v1.3.4_FINAL.md`\
**Project Blueprint Reference:** `PROJECT_BLUEPRINT.md`\
**Architecture / Business Flow References:** Not present at the referenced paths in the current repository tree; add them only when those documents are created.\
**Scope:** Carmada Commercial-Ready MVP

> **Document authority**
>
> This document establishes the approved conceptual data model and its
> integrity principles. It is not a physical schema, migration
> specification, or authorization to implement migrations. Business
> policy values explicitly marked TBD remain open and must not be
> guessed during implementation. Where a technical design choice is
> stated as a baseline, ERD and implementation must preserve that choice
> unless a documented change is approved.

## 1. Purpose and Design Principles

The database supports Carmada's four MVP services: Regular Bus Booking,
Private Bus Charter, Car Rental With Driver, and Car Rental Self-Drive.
It must support guest customer bookings, Admin operations, fleet and
Driver management, schedule and seat inventory, resource reservations,
payment verification, refunds, documents, inspections, maintenance,
operational histories, and auditability.

Principles:

-   PostgreSQL is the approved database engine.
-   A booking represents exactly one service.
-   Prices and monetary amounts are calculated on the server and stored
    as immutable booking-time snapshots where applicable.
-   Monetary values use integer IDR (`BIGINT`); never use floating-point
    types for money.
-   Store timestamps in UTC and display them in WIB (`Asia/Jakarta`).
-   Use foreign keys, check constraints, unique constraints,
    transactions, row locks, and suitable indexes to enforce integrity.
-   A customer does not need an account. Admin users authenticate.
-   Do not create Driver login or customer-account functionality in the
    MVP.
-   Do not treat UI state as proof that a business operation succeeded.
-   Protect personal documents and customer contact data with private
    storage and least-privilege access.

## 2. Entity Catalogue and Classification

The following is the conceptual entity inventory. Exact columns,
nullability, indexes, and physical types belong in the ERD/physical
design stage.

### Identity and customer

-   `users` --- Admin accounts.
-   `customers` --- customer contact and identity details required for
    bookings.

### Fleet and operations

-   `vehicle_categories`
-   `vehicles`
-   `vehicle_facilities`
-   `vehicle_facility_assignments`
-   `vehicle_seats`
-   `drivers`
-   `driver_unavailability_periods`
-   `vehicle_inspections`
-   `vehicle_maintenance_records`
-   `vehicle_unavailability_periods`
-   `rental_service_records`

### Routes and scheduled bus

-   `routes`
-   `schedules`
-   `schedule_seats`
-   `schedule_seat_replacement_mappings`

### Booking and inventory

-   `bookings`
-   `car_rental_details`
-   `bus_booking_details`
-   `booking_passengers`
-   `resource_reservations`
-   `booking_change_requests`
-   `cancellation_requests`

### Pricing and finance

-   `tariff_configurations`
-   `booking_price_items`
-   `payments`
-   `payment_submissions`
-   `payment_submission_files`
-   `payment_allocations`
-   `refunds`
-   `financial_adjustments`
-   `charter_additional_charges`

### Documents, verification, and communication

-   `customer_documents`
-   `document_verification_records`
-   `booking_documents`
-   `notification_logs`

### Histories and audit

-   `booking_status_histories`
-   `trip_status_histories`
-   `audit_logs`

The entity catalogue is the approved conceptual inventory, not a
requirement that every entity be implemented in one migration or one
development phase. An entity may be split or normalized in physical
design only when its business meaning and integrity guarantees are
preserved.

## 3. Booking and Service Structure

One `bookings` record represents exactly one service. The service type
determines which one detail relation is valid:

-   Regular Bus Booking: `bus_booking_details` linked to a `schedule`.
-   Private Bus Charter: private bus booking detail with the selected
    vehicle, service interval, and agreed package/operational terms.
-   Car Rental With Driver: `car_rental_details` with the With Driver
    service type.
-   Car Rental Self-Drive: `car_rental_details` with the Self-Drive
    service type.

The physical model must enforce that a booking has exactly one matching
service detail and must prevent incompatible detail combinations. The
chosen enforcement technique (relational constraints, subtype tables, or
transactionally enforced application rules with database safeguards)
must be documented in the ERD/physical design.

Customer contact data is associated with the booking/customer record. A
booking stores the relevant customer and service details as snapshots
where later master-data changes must not rewrite historical booking
facts.

## 4. Vehicle, Driver, Facilities, and Seats

### Vehicles

Vehicle operational state is represented in separate dimensions rather
than one overloaded status:

-   **Availability/operational scheduling:** `available`, `scheduled`,
    `in_use`, `maintenance`, `unavailable`.
-   **Fitness:** `pending_inspection`, `fit`, `fit_with_notes`, `unfit`,
    `under_review`.
-   **Lifecycle:** `active`, `inactive`, `retired`.
-   **Publication/catalog visibility:** managed separately from
    operational availability.

`fit_with_notes` requires Admin review/approval and documented notes
indicating the vehicle is safe for the relevant service. A vehicle that
is inactive, retired, unfit, or otherwise incompatible must not be
offered or allocated.

Important distinction: a vehicle's date/time-specific bookability is
**computed** from reservations, conflict buffers, fitness, lifecycle,
maintenance, and unavailability. A stored operational status is not by
itself proof that a vehicle is free for a requested interval.

Internal fleet codes are unique and must never be reused after
retirement.

### Drivers

Driver records contain operational profile and eligibility information.
Driver unavailability periods must be represented so they participate in
conflict checks. Driver qualifications and other policy-specific
eligibility values remain subject to the approved Business Rules and
open policy list.

### Facilities

Vehicle facilities use a many-to-many relationship through
`vehicle_facility_assignments`. Historical bookings/schedules must
retain a reliable snapshot of the facilities or vehicle class promised
to the customer.

### Seats

`vehicle_seats` represents a vehicle's seat configuration.
`schedule_seats` represents the seat inventory for a particular
schedule. Configuration changes must not silently rewrite historical
schedule inventory.

`schedule_seat_replacement_mappings` (entity name without the leading
space in implementation) records an explicit mapping when a schedule's
assigned vehicle is replaced and the seat layout differs. Mapping must
be validated against the replacement vehicle's actual capacity and
configuration. Incompatible seats must not be auto-mapped.

## 5. Central Resource Reservation Model

`resource_reservations` is the central allocation record for exclusive
Vehicle and Driver use.

Each reservation row must reference: - exactly one source: `booking_id`
or `schedule_id`; and - exactly one resource: `vehicle_id` or
`driver_id`.

A row must not have both source references or neither; it must not have
both resource references or neither. Use ordinary foreign keys and check
constraints, not a polymorphic-only reference.

Regular Bus schedules reserve the assigned Vehicle and Driver at
schedule level. Passenger bookings on that schedule do not create
duplicate Vehicle/Driver reservations. Private rental/charter bookings
reserve the applicable resources at booking level. Self-Drive reserves
the Vehicle; it does not require a Carmada Driver allocation.

Each reservation stores the actual service interval and the conflict
interval (actual interval expanded by the applicable operational
buffer). Intervals use half-open semantics `[start, end)` so adjacent
reservations do not overlap merely because one ends when another begins.

Reservation states: - `held` --- temporary allocation that blocks
competing requests. - `confirmed` --- committed allocation. - `released`
--- explicitly released after an effective business event. - `expired`
--- hold expired and the expiry has been committed.

`held` and `confirmed` block conflicting allocations. `released` and
`expired` do not. A cancellation request or an Admin's uncommitted
action must never release a resource. Release occurs only after
cancellation/expiry is effective and the transaction commits.

For a Regular Bus schedule, there may be at most one active Vehicle
allocation and at most one active Driver allocation at a time. This must
be enforced through database constraints where feasible and
transaction/locking safeguards. Global conflict checks must cover all
services, not just bookings of the same service type.

PostgreSQL exclusion constraints (potentially using `btree_gist`) are
the preferred database-level protection for overlapping active resource
intervals where the selected schema supports it. Exact constraint/index
design is finalized in physical design. Application checks alone are
insufficient.

Operational buffers are independently Admin-configurable: initial Vehicle and Driver values are each 120 minutes, applied before and after the corresponding resource service interval under DEC-039. Do not hardcode the values in application logic. Missing or invalid configuration must fail safely and must never be treated as zero.

## 6. Regular Bus Seat Reservation and Passenger Handling

-   `schedules` defines route, departure, arrival, assigned
    Vehicle/Driver, and schedule state.
-   `schedule_seats` is the inventory of seats available for that
    schedule.
-   `booking_passengers` records each passenger and their allocated
    seat/booking relationship.
-   Seat allocation occurs atomically with booking creation.
-   The system must recheck seat availability inside a database
    transaction and lock the relevant inventory rows before committing.
-   A seat may have at most one active reservation per schedule.
-   A partial unique index or equivalent database-enforced strategy is
    required for active seat allocations.
-   A unique `(schedule_id, vehicle_seat_id)` on schedule inventory
    prevents duplicate inventory rows; it does **not** by itself prevent
    two bookings from claiming the same seat.
-   A seat is released only after cancellation/expiry is effective and
    committed.
-   A seat must not be resold after the schedule has departed.
-   Seat swaps/reschedules and replacement mappings must be atomic:
    either all required seat/resource changes commit, or none do.
-   Children and babies occupy a full seat and pay the applicable full
    fare under the current Business Rules.
-   Passenger full name is required; passenger NIK is not required for
    Regular Bus MVP.
-   Check-in must record a unique QR/token, check-in state, timestamp,
    and Admin actor. QR/token values must be unpredictable and usable
    only once.
-   Check-in opens 30 minutes before departure under the Business Rules.
    No-show handling follows the Business Rules; no automatic refund is
    created.
-   Baggage limits remain configurable/TBD.

The exact storage of seat reservation lifecycle may be represented on
`booking_passengers` or by a dedicated reservation entity. The
conceptual invariant is final and mandatory: one active claim per
schedule seat, transactionally enforced. The ERD must choose one
representation and explain it; do not implement two competing lifecycle
sources.

## 7. Rental Intervals and Operational Readiness

Vehicle and Driver availability is evaluated over the requested service
interval plus the applicable conflict buffer. The same Vehicle/Driver
conflict model applies across all services.

-   Require `end > start`.
-   Use half-open intervals `[start, end)`.
-   Check vehicle fitness, lifecycle, maintenance, unavailability, and
    service compatibility.
-   Check Driver availability and eligibility where a Driver is
    required.
-   Do not mark a returned vehicle available for new service solely
    because its rental end time has passed.
-   Post-use inspection and fitness approval are required before the
    Vehicle becomes eligible for a subsequent allocation.
-   Early return does not create an automatic refund unless the
    applicable Business Rules explicitly provide one.

## 8. Inspection, Maintenance, and Unavailability

Inspection records capture inspection type, result, findings, relevant
timestamps, and responsible Admin. Maintenance records capture
planned/actual maintenance periods and status. Vehicle and Driver
unavailability periods must participate in the same allocation checks as
reservations.

Fitness, maintenance, unavailability, and lifecycle are distinct facts.
A maintenance record must not be replaced by a generic availability
flag, and an availability calculation must not erase inspection history.

For a returned/rental vehicle, a post-use inspection or explicit Admin
fitness decision must be recorded before the vehicle can be allocated
again.

## 9. Pricing, Payments, and Financial Records

### Tariffs and booking price snapshots

`tariff_configurations` stores configurable tariff rules, including: -
Regular Bus route/seat fares. - Private Bus Charter 1/2/3-day packages,
extra-day rate, mileage cap/excess-kilometre rate, and maximum
duration. - Car Rental With Driver 12/24-hour packages and overtime
rate. - Car Rental Self-Drive 24-hour tariff and late-return rate.

Values that are not yet approved remain TBD/configurable. Do not invent
tariff amounts, mileage caps, maximum duration, or other open values.

`booking_price_items` stores immutable price components applied to a
booking at confirmation/quotation time. Later tariff edits must not
rewrite a historical booking's agreed price.

### Payments versus payment submissions

These are separate concepts and must remain separate:

-   `payment_submissions` records one customer proof-submission attempt,
    its claimed amount, submission timestamp, and verification lifecycle.
    A submission is not proof that Carmada received funds. Each attempt
    may own multiple immutable evidence records in
    `payment_submission_files`.
-   `payments` records actual funds received/recorded by Carmada,
    including amount, received timestamp, method, reference/transaction
    identifier where applicable, and recording/verification Admin.
-   `payment_allocations` maps received payment amounts to the relevant
    booking and, where needed, passenger/seat portions. Allocation
    totals must not exceed the underlying payment amount.
-   `refunds` records refund obligations and actual execution
    separately. A refund is complete only after the funds have actually
    been returned.
-   `financial_adjustments` records immutable, reasoned financial
    corrections; do not overwrite original payment facts.
-   `charter_additional_charges` records additional Charter costs and
    the customer's explicit approval where required.

Aggregate booking payment status is distinct from each proof
submission's verification status, as approved by DEC-036. Booking-level payment states are
`unpaid`, `pending_verification`, `partial`, and `paid`. A rejected
proof is represented by
`payment_submissions.verification_status = rejected`; it must not
automatically be treated as a separate aggregate booking payment state.
If no accepted payment exists, aggregate status remains unpaid; if other
accepted payments exist, it remains partial or paid according to
recorded amounts.

#### Payment submission evidence and history

- One `payment_submissions` row represents exactly one verification
  attempt. A permitted resubmission creates a new row with the next
  attempt number; it never reuses or overwrites the rejected attempt.
- One submission may have up to two evidence files, each represented by
  a `payment_submission_files` child row. Evidence and its metadata are
  immutable after submission; replacement requires a new permitted
  submission attempt.
- Each file is limited to 5 MB. Accepted formats are JPEG, PNG, and PDF.
  The backend validates actual file content and MIME type, not only the
  extension, and assigns a randomized storage name.
- Store evidence privately. No public URL or raw storage path may be
  exposed. Customers may access evidence for their own booking through
  an authorized flow; only authorized Admin users may view/download it.
  Admin evidence access is audited.
- A file must not be made available to Admin until its security scan
  status is explicitly `passed`. Pending, failed, or unknown scan states
  are not safe. Backend upload validation remains mandatory; the design
  supports a pluggable scanner without requiring a paid external service.
- Payment evidence is retained for three years after booking completion
  as the approved project policy. An active dispute or review places the
  relevant evidence on retention hold. Eligible file content may be
  deleted after the retention period; payment-submission and file
  metadata/audit history remain. Deletion failures are logged and
  retried. This duration requires legal/privacy validation before
  production and does not establish a general retention period for
  other data categories.

### Payment policy and deadlines

The Business Rules v1.3.4 remain authoritative for values and policy:

- Minimum down payment is 50% where the service's payment policy permits a DP.
- General initial payment deadline: 2 hours from booking.
- Regular Bus effective deadline is the earlier of booking time + 2 hours and departure time − 2 hours; bookings inside the 2-hour departure cutoff are not accepted.
- Self-Drive uses two stages: document verification deadline of up to 2 hours, then a separate 2-hour payment deadline after document approval.
- A proof submitted before the applicable deadline pauses the timer during Admin review. The pause does not reset the timer. Preserve pause/resume timestamps and the reason/history.
- If rejected before the deadline, the permitted resubmission follows the applicable Business Rule and uses remaining time; rejection after deadline results in expiry. The one-resubmission policy must be enforced.
- Cash is recorded by Admin as actual received funds before the deadline; a cash intention is not payment.
- Store server-generated timestamps; do not trust client device time.

### Allocations, partial cancellation, and rounding

Partial seat cancellation uses payment allocations to identify the
cancelled portion. Where passengers have the same fare, equal allocation
may be used; otherwise use proportional allocation based on the relevant
fare/price items. Allocations must not mutate the actual received
payment record.

Passenger-level proportional allocation uses the Largest Remainder
Method approved by DEC-037:

1. Use equal weights when affected passengers have the same fare;
   otherwise use each passenger's applicable immutable fare/price item
   as the proportional weight.
2. Calculate shares with integer-safe or exact-decimal arithmetic,
   assign each share's integer floor, then distribute remaining whole
   rupiah by descending fractional remainder.
3. Break equal-remainder ties by ascending `booking_passenger_id`.
4. The final allocations must sum exactly to the amount being
   distributed. Do not create zero/negative allocation rows.
5. Keep the original received payment record immutable; record
   subsequent allocation/cancellation/refund events separately.

Apply this method only when a passenger-level split is required. A
booking-level allocation that is not split remains at booking level.
See DEC-037 and `PHYSICAL_DATABASE_DESIGN.md` §12 for implementation
and test requirements.

### Refunds and additional charges

Customer cancellation tiers and Carmada-fault remedies are governed by
Business Rules v1.3.4. Refund SLA is up to 7 business days from Admin
approval. Store approval and actual refund execution as separate
events/timestamps.

Charter additional costs must follow the explicit-consent rules in
Business Rules v1.3.4. Silence is not consent. Emergency handling and
documentation follow that policy. Do not apply Charter-specific
additional-charge rules to other services.

## 10. Customer Documents and Booking Documents

`customer_documents` stores private customer-provided documents.
`document_verification_records` stores each verification decision and
its history. `booking_documents` links the relevant document/version to
a booking where needed.

For Self-Drive, required identity document and SIM A are verified
separately from payment. No handover is permitted until required
documents are approved and full payment is recorded.

Document uploads follow Business Rules v1.3.4: JPG/JPEG/PNG/PDF, maximum 5
MB, private storage, and randomized storage names. Never expose private
storage paths publicly. Access must be authorized and logged where
appropriate.

Document retention periods and legal retention obligations remain open
policy decisions. Do not invent a retention period.

## 11. Booking Code, Snapshots, and Public Tracking

Booking code format: `CRD-YYYYMMDD-NNNN`. It must be unique and never
reused.

Store snapshots of agreed price, selected service/package, relevant
vehicle/service description, customer-provided details, and other facts
necessary to preserve the historical booking agreement.

Public tracking follows Business Rules v1.3.4: booking code plus WhatsApp
verification, maximum 5 failed attempts per 15 minutes, generic error
responses, and masking of sensitive information. Exact technical
implementation remains open under D-014. Do not assume an OTP provider,
WhatsApp API, SMS gateway, or any unapproved external integration.

## 12. Status Dimensions and Lifecycle Boundaries

Do not overload one status column to represent unrelated processes. Keep
separate lifecycle dimensions for:

-   Booking lifecycle.
-   Aggregate payment lifecycle.
-   Individual payment submission verification lifecycle.
-   Resource reservation lifecycle.
-   Document verification lifecycle.
-   Cancellation request/decision/effectiveness lifecycle.
-   Refund lifecycle.
-   Trip/service lifecycle.
-   Passenger check-in lifecycle.
-   Vehicle availability/operational state.
-   Vehicle fitness.
-   Vehicle lifecycle/publication.
-   Driver eligibility/availability.
-   Document lifecycle/version.

Cancellation must distinguish: 1. request submitted; 2. Admin
decision/approval; 3. cancellation becoming effective; 4. resource/seat
release committed; 5. refund obligation and execution, if applicable.

Approval alone must not be conflated with resource release. The
effective cancellation transition and resource release must occur
consistently in a transaction or a recoverable, idempotent workflow.

Use explicit transition rules and record actor, timestamp, reason, and
relevant before/after values for material Admin actions.

## 13. Audit, History, and Notification Records

-   `audit_logs` records critical Admin actions and sensitive
    operational changes.
-   `booking_status_histories` records booking lifecycle changes.
-   `trip_status_histories` records trip/service lifecycle changes.
-   `cancellation_requests` records customer cancellation requests,
    Admin decisions, reasons, and effective processing.
-   `booking_change_requests` records formal changes/reschedules and
    their decisions.
-   `rental_service_records` records handover/return and operational
    service events.
-   `notification_logs` records notification attempts and outcomes.

Opening WhatsApp or another messaging application is not proof that a
message was delivered. Notification logs must distinguish manual
assistance/attempt from confirmed delivery where such confirmation
exists.

Audit/history records should be append-oriented. Corrections should add
a new traceable record rather than silently rewriting historical facts.

## 14. Database Constraints and Indexing Requirements

The physical schema must include, at minimum, safeguards for:

-   Unique booking code.
-   Unique, never-reused internal fleet code.
-   Unique payment transaction/reference identifiers where their
    semantics permit.
-   Idempotency keys for retryable booking/payment operations.
-   Foreign keys for all ordinary entity relationships.
-   Check constraints for mutually exclusive source/resource references
    and valid amount/interval values.
-   One active reservation per schedule seat.
-   At most one active Vehicle and Driver assignment per Regular Bus
    schedule.
-   No overlapping active reservations for the same Vehicle or Driver,
    including buffers.
-   No allocation total greater than the received payment.
-   Unique one-time check-in token/QR.
-   Correct service-detail relationship for each booking.

Prefer PostgreSQL exclusion constraints for overlapping time ranges
where feasible, using appropriate range types and extensions such as
`btree_gist` if approved in the deployment environment. Use partial
unique indexes for active-only uniqueness where appropriate.

Indexes must support operational queries: booking code lookup, customer
contact lookup where justified, schedule/date search, active seat
inventory, resource conflict checks, payment verification queues,
document verification queues, and Admin reporting. Avoid indexing
sensitive data without a concrete query and privacy justification.

## 15. Transactions, Concurrency, and Idempotency

The following operations require database transactions and explicit
concurrency protection:

-   Create Regular Bus booking and claim seats.
-   Allocate/replace Vehicle or Driver for a schedule.
-   Create or modify private rental/charter resource reservations.
-   Submit/verify payment evidence and record actual received funds.
-   Pause/resume/expire payment timers and process permitted
    resubmissions.
-   Approve/effect cancellation and release seats/resources.
-   Process reschedule, seat swap, and vehicle replacement mapping.
-   Create payment allocations, refunds, and financial adjustments.
-   Record check-in exactly once.

Lock the relevant rows in a consistent order to reduce deadlocks.
Recheck availability and policy conditions after acquiring locks. Use
idempotency keys or equivalent safeguards so retries do not create
duplicate bookings, payments, refunds, or releases. Reject stale Admin
edits when the underlying record has changed; require refresh/review
rather than silently overwriting newer state.

A failed transaction must leave no partial seat/resource/payment state.
Where an external action cannot share the database transaction, use a
durable state machine and retry-safe processing.

## 16. Admin Data Integrity and Access

Admin actions that affect money, customer documents, booking status,
vehicle fitness, resource allocation, cancellation, or refunds must
record the acting Admin and reason where applicable.

Archive or retire master data rather than deleting records referenced by
bookings or operational history. Restrict access to customer documents
and sensitive contact data to authorized Admin workflows. Apply
authentication/session protections from Business Rules v1.3.4. Never
expose secrets, passwords, private document paths, or unnecessary
personal information in logs.

## 17. Open Policy Values and Remaining Implementation Decisions

The conceptual and logical database baselines are finalized. The
physical representation of core booking, seat claims, resource
reservations, service-detail enforcement, composite financial
relationships, and PostgreSQL concurrency safeguards is specified in
`PHYSICAL_DATABASE_DESIGN.md` v1.20. DEC-041 now resolves the approved transition policy for its covered status dimensions; the deferred dimensions and implementation details below remain open and
must not be filled with assumptions.

### Business/policy values still TBD

-   Self-Drive minimum age and legal eligibility validation.
-   Vehicle/Driver operational buffer durations are resolved by DEC-039: separate Admin-configurable settings, each initially 120 minutes before and after its resource interval. Their deployment configuration and fail-safe validation remain implementation requirements.
-   Charter package tariff amounts, mileage cap, excess-kilometre
    tariff, and maximum duration.
-   Rental tariff amounts and any other unapproved price values.
-   Baggage limits.
-   Driver qualifications/eligibility details.
-   Retention periods for data categories other than payment evidence
    remain TBD and require legal validation. DEC-038 establishes a
    project policy of three years after booking completion specifically
    for payment evidence; validate its legal/privacy basis before
    production.
-   CAPTCHA/provider and hosting/deployment decisions.
-   Exact technical implementation for public tracking verification
    (D-014).

### Remaining physical implementation decisions

-   Payment allocation rounding and deterministic remainder distribution
    are resolved by DEC-037; implementation and tests remain required.
-   Implementation of the approved `payment_submission_files` storage,
    authorization, malware-scan integration, retention/hold processing,
    and audit workflow defined by DEC-038.
-   Physical storage/column mapping, audit representation, CHECK coverage,
    transition-service enforcement, and tests for the approved DEC-041
    lifecycle values; deferred dimensions explicitly listed in
    `PHYSICAL_DATABASE_DESIGN.md` §10.3 still require separate workflow
    and allowed-value decisions.
-   Seat replacement mapping lifecycle, uniqueness of active mappings,
    and customer-impact handling.
-   Physical conflict-case and resolution-attempt mapping for the already-approved DEC-042 maintenance/unavailability workflow; see the candidate model in TECHNICAL_DESIGN_READINESS_AUDIT_v1.1.md §4.6. This is a technical schema review item, not an unresolved business-policy question.
-   Target PostgreSQL version and availability/permission to install
    `btree_gist` in the deployment environment.

The items above are bounded follow-up tasks. They do not reopen the
resolved physical choices listed in `PHYSICAL_DATABASE_DESIGN.md`
v1.20. DEC-039 buffer values and DEC-042 maintenance-conflict business
policy are approved; only their remaining technical mapping,
implementation, and tests remain open. A change to approved Business Rules requires a documented
decision, review, and Project Owner approval before implementation.

## 18. Approval Gate Before Migration Implementation

This document remains the conceptual database baseline. The logical
ERD is finalized in `ERD.md` v1.4 and the physical PostgreSQL schema
baseline is finalized in `PHYSICAL_DATABASE_DESIGN.md` v1.20.
The next stage is final implementation-readiness review and then controlled Laravel migration implementation, subject
to the staged gates below.

Before migrations are authorized:

1. Confirm that the current approved Business Rules, `DECISIONS.md`,
   `ERD.md`, this document, and
   `PHYSICAL_DATABASE_DESIGN.md` are the exact source versions for
   implementation. Reconcile any additional approved PRD, architecture,
   requirements, or workflow documents that are present in the active
   repository; do not assume absent documents have been reviewed.
2. Review the physical table definitions, foreign keys, delete
   behavior, partial unique indexes, exclusion constraints, composite
   foreign keys, and deferred constraint triggers in
   `PHYSICAL_DATABASE_DESIGN.md`.
3. Confirm the remaining policy and implementation items in §17.
   Keep TBD values configurable or outside the first migration slice
   when they are not needed by the core schema.
4. Reconcile status CHECK constraints and backend state transitions
   against `PHYSICAL_DATABASE_DESIGN.md` §10 and §12. Do not invent
   values or treat non-exhaustive examples as closed enumerations.
5. Review raw SQL migrations for `btree_gist`, exclusion constraints,
   composite foreign keys, aggregate financial safeguards, and
   deferred constraint triggers.
6. Verify the target PostgreSQL version and extension availability.
   Do not assume production hosting permissions match the local
   development environment.
7. Define and execute migration tests from an empty database, including
   rollback safety, FK ordering, uniqueness, concurrency, deadline,
   cancellation/release, payment allocation, and refund integrity.
8. Review privacy, private document access, retention requirements,
   and safe delete behavior.
9. Obtain explicit Project Owner approval of the implementation plan
   and migration scope before creating or applying Carmada migrations.

Passing this gate authorizes only the reviewed migration scope. It does
not establish that migrations, triggers, application workflows, or
automated tests have already been implemented or passed.

## Change control

Any substantive change to this baseline must identify:

- The affected section/entity/rule.
- The reason and impact.
- Whether it changes approved Business Rules or only technical design.
- Migration/data-history implications.
- Tests and documentation that must be updated.

## Revision History

| Version | Date | Description |
|---|---|---|
| 1.7 | 2026-12-27 | Corrected stale DEC-039 buffer TBD statements, reflected the approved DEC-042 business policy while isolating the remaining physical conflict-case mapping, and linked the updated technical readiness audit; no migration authorization. |
| 1.6 | 2026-12-27 | Synchronized the active Business Rules authority to v1.3.4, ERD to v1.4, and Physical Database Design to v1.20; corrected the stale version header and preserved the migration authorization boundary. |
| 1.5 | 2026-12-27 | Synchronized authoritative Business Rules reference to v1.3.3, logical ERD reference to v1.3, and Physical Database Design reference to v1.17; clarified the next-stage gate without authorizing migrations. |
| 1.4 | 2026-12-26 | Corrected the active ERD version reference to v1.1 after cross-document version audit. |
| 1.3 | 2026-12-26 | Aligned conceptual database migration gate with Physical Database Design v1.11; reflects DEC-041-approved lifecycle semantics and distinguishes physical status mapping from genuinely deferred dimensions. |
| 1.2 | 2026-12-26 | Reconciled migration-gate references with Physical Database Design v1.10 and DEC-041 approval; clarified remaining physical status implementation/deferred-dimension work. |
| 1.1 | 2026-12-26 | Added `payment_submission_files` conceptual entity and recorded DEC-038 payment evidence, attempt-history, access, audit, scan, and retention requirements. |
| 1.0 | 2026-12-26 | Final conceptual database design baseline. |
