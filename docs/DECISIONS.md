# CARMADA — Decision Register

**Project:** Car & Bus Rental Booking and Management System  
**Project Context:** Javatekno Internship Project 2026  
**Document Type:** Architecture and Business Decision Register  
**Version:** 3.0  
**Status:** Final Baseline  
**Effective Date:** 2026-12-27  
**Primary Reference:** `CARMADA_BUSINESS_RULES_MASTER_v1.3.5_FINAL.md`  
**Related Documents:** `PRD.md`, `REQUIREMENTS.md`, `ARCHITECTURE.md`, `DATABASE.md`, `BUSINESS-FLOW.md`

---

## 1. Purpose

This document records important business, product, architecture, and technical decisions made during Carmada development.

Its purposes are to:

1. Maintain a traceable history of approved project decisions.
2. Prevent previously approved decisions from being changed implicitly.
3. Provide a consistent reference for developers and AI coding agents.
4. Record unresolved decisions without treating them as approved.
5. Identify which documents and implementation areas are affected by each decision.

This document is a decision register. It does not replace the detailed business rules, requirements, architecture, or database design documents.

## 2. Decision Status

| Status | Meaning |
|---|---|
| Approved | Formally accepted and must be followed. |
| Pending | Requires further discussion or owner approval. |
| Proposed | Suggested but not yet approved. |
| Superseded | Replaced by a newer approved decision. |
| Deferred | Intentionally excluded from the current MVP. |

An approved decision must not be changed silently.

Any modification requires a new decision record or an explicitly documented revision, including its rationale, impact, approval, and effective date.

## 3. Decision Categories

| Category | Description |
|---|---|
| Business | Business model, service policies, and operational rules. |
| Product | MVP scope and customer/admin capabilities. |
| Architecture | Application structure and technology choices. |
| Database | Data integrity and persistence requirements. |
| Security | Authentication, authorization, privacy, and protection. |
| Financial | Pricing, payments, cancellations, and refunds. |
| Operations | Fleet, scheduling, booking, and resource allocation. |

## 4. Approved Project Decisions

### 4.1 Project Foundation

#### DEC-001 — Primary Technology Stack

- **Category:** Architecture
- **Status:** Approved

**Decision:**

Carmada uses the following primary technology stack:

- Backend: PHP with Laravel.
- Frontend: Laravel Blade.
- Styling: Tailwind CSS.
- Interactivity: JavaScript.
- Database: PostgreSQL.
- Version Control: Git and GitHub.

**Rationale:**

Maintain a consistent and manageable technology foundation throughout development.

**Impact:**

New features and technical implementations must follow this stack. Replacing a primary technology requires explicit project-owner approval.

#### DEC-002 — Single-Operator Business Model

- **Category:** Business
- **Status:** Approved

**Decision:**

Carmada operates as a single rental operator for the MVP. All fleet vehicles are treated as Carmada-owned assets within the system.

Partner or third-party fleet management is outside the MVP.

**Impact:**

Fleet management, booking allocation, and operational responsibility remain under Carmada administration.

#### DEC-003 — Four Core Rental Services

- **Category:** Business / Product
- **Status:** Approved

**Decision:**

The MVP supports exactly four core services:

1. Regular Bus Booking.
2. Private Bus Charter.
3. Car Rental With Driver.
4. Car Rental Self-Drive.

**Impact:**

Requirements, booking workflows, pricing, database design, and customer interfaces must support these four service types.

#### DEC-004 — Guest-Based Customer Experience

- **Category:** Product
- **Status:** Approved

**Decision:**

Customers are not required to register or log in.

Customers can search for services, create bookings, submit payment information, and track bookings using the booking code and WhatsApp verification.

Admin access requires authentication.

**Impact:**

Customer account management is excluded from the MVP. Booking ownership and public tracking must rely on appropriate booking references and verification.

#### DEC-005 — Single Admin Role for MVP

- **Category:** Security / Product
- **Status:** Approved

**Decision:**

The MVP uses one Admin role, while allowing multiple Admin accounts.

Advanced role-based access control and separate operational roles are deferred.

**Impact:**

Admin authentication and authorization must be implemented without assuming that all future role distinctions already exist.

### 4.2 Customer and Booking Decisions

#### DEC-006 — Unique Booking Code

- **Category:** Business / Database
- **Status:** Approved

**Decision:**

Every booking receives a unique code using this format:

`CRD-YYYYMMDD-NNNN`

Booking codes must never be reused, including after cancellation or expiration.

**Impact:**

Booking creation and tracking must preserve booking-code uniqueness and historical references.

#### DEC-007 — Customer Contact Requirements

- **Category:** Business / Privacy
- **Status:** Approved

**Decision:**

Customer name and WhatsApp number are mandatory booking contact information.

Email is optional.

Regular Bus passengers must provide their full names. NIK is not mandatory for Regular Bus passengers.

Children and babies occupy and pay for one full seat.

Identity documents are collected when required by the Self-Drive verification process.

**Impact:**

Forms and validation rules must collect only the information required by the selected service.

#### DEC-008 — Restricted Public Booking Tracking

- **Category:** Security / Privacy
- **Status:** Approved

**Decision:**

Public tracking requires:

- Booking code.
- WhatsApp verification.

The MVP does not require OTP, SMS, or automated WhatsApp API integration.

Maximum failed verification attempts: five within 15 minutes, followed by temporary blocking.

Public tracking must not expose sensitive personal information, identity documents, payment proofs, or detailed passenger records.

**Impact:**

Tracking endpoints must enforce backend verification, rate limiting, and data-access restrictions.

#### DEC-009 — Customer Booking Data Lock

- **Category:** Business
- **Status:** Approved

**Decision:**

Customers cannot directly edit booking information after booking creation.

One formal correction request may be submitted for personal or passenger data and must be reviewed by Admin.

This does not automatically authorize changes to seats, vehicles, schedules, or other operational terms.

**Impact:**

Customer-facing booking management must not provide unrestricted editing of confirmed booking data.

### 4.3 Pricing and Financial Decisions

#### DEC-010 — Server-Side Pricing Authority

- **Category:** Financial / Architecture
- **Status:** Approved

**Decision:**

The backend is the authoritative source for all pricing calculations.

Money is stored as integer IDR values, using an appropriate integer database type such as PostgreSQL BIGINT.

Floating-point values must not be used for financial calculations.

Each booking preserves the applicable tariff and price snapshot.

**Impact:**

Frontend calculations are for display purposes only. Booking totals, invoices, payments, and reports must derive from authoritative backend financial records.

#### DEC-011 — Centralized Tariff Management

- **Category:** Financial
- **Status:** Approved

**Decision:**

Tariffs are centrally managed by Admin and may vary by vehicle, service, package, or route as applicable.

Changes to tariffs apply to new bookings. Existing bookings retain their applicable price snapshots unless a separately approved change workflow applies.

Tariff changes must be recorded in an audit history.

**Impact:**

Pricing data and booking financial snapshots must remain distinguishable.

#### DEC-012 — Manual Payment Methods

- **Category:** Financial / Product
- **Status:** Approved

**Decision:**

The MVP supports:

- Bank transfer.
- Cash.

Payment verification is performed manually by Admin.

Uploading proof of payment does not automatically establish that payment has been received.

Payment gateway integration and automatic bank reconciliation are deferred.

**Impact:**

The system must support payment submission, verification, rejection, cash receipt recording, and payment history.

#### DEC-013 — Minimum Down Payment

- **Category:** Financial
- **Status:** Approved

**Decision:**

The minimum down payment is 50% of the booking total.

Customers may pay more than the minimum.

The system records the actual amount received rather than normalizing every payment to 50%.

**Impact:**

Payment records must support multiple transactions and outstanding balances.

#### DEC-014 — Initial Payment Deadline

- **Category:** Financial / Operations
- **Status:** Approved

**Decision:**

The standard initial payment deadline is two hours after booking creation.

For Regular Bus, the effective deadline is the earlier of:

- Booking creation plus two hours.
- Two hours before scheduled departure.

New Regular Bus bookings are not accepted inside the two-hour pre-departure cutoff.

A timely payment-proof submission pauses the payment timer while Admin reviews it. It does not reset the timer.

**Impact:**

Booking expiration, payment verification, and resource release must follow the effective deadline rather than relying only on a simple countdown.

#### DEC-015 — Self-Drive Two-Stage Verification

- **Category:** Business / Financial / Operations
- **Status:** Approved

**Decision:**

Self-Drive uses two separate stages:

1. Document verification, with a maximum two-hour verification period.
2. Payment, with a separate two-hour payment period after document approval.

Document approval does not mean payment is confirmed.

Full payment and document approval are both mandatory before vehicle handover.

**Impact:**

Self-Drive booking status and deadline handling must distinguish document verification from payment verification.

#### DEC-016 — Service-Specific Settlement

- **Category:** Financial
- **Status:** Approved

**Decision:**

Settlement requirements differ by service:

| Service | Settlement requirement |
|---|---|
| Regular Bus | Fully paid before departure. |
| Private Bus Charter | Initial payment followed by final settlement after the trip. |
| Car Rental With Driver | Fully paid before service starts. |
| Car Rental Self-Drive | Fully paid before vehicle handover. |

Private Bus Charter final settlement includes the applicable package, additional days, excess mileage, and approved actual costs, minus payments received.

**Impact:**

The financial workflow must support different settlement stages without treating every service identically.

#### DEC-017 — Uniform Customer Cancellation Tiers

- **Category:** Financial / Business
- **Status:** Approved

**Decision:**

Customer-initiated cancellation follows the same refund percentages across all four services:

| Time before service starts | Refund percentage |
|---|---:|
| More than 72 hours | 75% |
| 24–72 hours | 50% |
| Less than 24 hours | 0% |

The refund is calculated against the actual amount received for the cancelled booking or service portion.

The time anchor depends on the service:

- Regular Bus: scheduled departure.
- Private Bus Charter: agreed charter start.
- Car Rental With Driver: agreed service start.
- Car Rental Self-Drive: scheduled handover.

**Impact:**

Cancellation calculations must use the correct service-specific time anchor and actual payment allocation.

#### DEC-018 — Refund Processing SLA

- **Category:** Financial / Operations
- **Status:** Approved

**Decision:**

The refund processing SLA is a maximum of seven business days from Admin approval.

**Impact:**

Refund status and approval timestamps must be recorded so that the processing period can be monitored.

### 4.4 Regular Bus Decisions

#### DEC-019 — Immediate Seat Reservation

- **Category:** Operations / Database
- **Status:** Approved

**Decision:**

A selected Regular Bus seat is reserved immediately when the booking is successfully created.

Pending-payment bookings retain their seat reservation until the applicable expiry or cancellation becomes effective.

Seat reservation must prevent double booking.

**Impact:**

Seat allocation requires reliable backend validation and transaction-safe resource management.

#### DEC-020 — Partial Seat Cancellation

- **Category:** Financial / Operations
- **Status:** Approved

**Decision:**

Customers may request partial seat cancellation under the applicable cancellation policy.

Payment allocation is proportional to the cancelled seats.

When all seats have equal fares, payment allocation is divided evenly per seat.

Refund calculations apply only to the cancelled-seat allocation.

**Impact:**

Passenger, seat, and payment records must support partial cancellation without incorrectly refunding retained seats.

#### DEC-021 — One-Time Regular Bus Reschedule

- **Category:** Operations
- **Status:** Approved

**Decision:**

Regular Bus rescheduling is allowed once, subject to the applicable minimum 24-hour requirement before departure.

The customer selects a new seat.

The new seat must be successfully secured before the old seat is released.

The replacement must be processed atomically.

**Impact:**

Rescheduling requires transaction-safe seat replacement and protection against partial updates.

#### DEC-022 — Regular Bus Minimum Passenger Handling

- **Category:** Business / Operations
- **Status:** Approved

**Decision:**

A departure must not be automatically cancelled solely because passenger numbers are below the expected minimum.

If Carmada proposes cancellation due to low passenger numbers, the customer chooses whether to:

- Continue with the service.
- Cancel and receive a 100% refund.

Carmada must not unilaterally cancel under this policy.

**Impact:**

The Admin workflow must record the customer's choice and its consequences.

#### DEC-023 — Regular Bus Delay Remedies

- **Category:** Business / Operations
- **Status:** Approved

**Decision:**

For Carmada-caused delays exceeding 120 minutes, the affected customer may choose one of the documented remedies:

- Continue and receive a one-time 10% compensation per affected passenger.
- Receive a 100% refund.
- Move to an alternative schedule without additional charge.

**Impact:**

Delay handling must record the applicable delay, customer choice, and remedy.

### 4.5 Rental and Fleet Decisions

#### DEC-024 — Private Bus Charter Package Structure

- **Category:** Business / Financial
- **Status:** Approved

**Decision:**

Private Bus Charter uses:

- One-day package.
- Two-day package.
- Three-day package.

Durations exceeding three days use the three-day package plus configured extra-day charges.

Mileage allowances, excess-kilometer tariffs, and maximum duration are configurable by Admin.

Final settlement takes place after the trip.

**Impact:**

The pricing and settlement workflow must support package pricing, actual odometer readings, additional days, and approved additional costs.

#### DEC-025 — Charter Additional-Cost Consent

- **Category:** Business / Financial
- **Status:** Approved

**Decision:**

For Private Bus Charter, unexpected additional costs require explicit customer approval regardless of amount.

Customer silence does not constitute consent.

The system must support recording the cost category, reason, amount, available evidence, approval, and payment status.

Safety-related emergencies may be handled first and documented afterward.

This decision applies specifically to Private Bus Charter and must not automatically be generalized to other services.

**Impact:**

Charter settlement must distinguish agreed costs from unexpected costs requiring customer approval.

#### DEC-026 — Car Rental With Driver Packages

- **Category:** Business / Financial
- **Status:** Approved

**Decision:**

Car Rental With Driver supports 12-hour and 24-hour packages.

Overtime begins immediately after the selected package ends, without a grace period.

Overtime is rounded up to each billed hour and charged at 10% of the selected package tariff per billed hour.

Full payment is required before service begins.

**Impact:**

The system must calculate overtime on the backend and validate the Driver's availability.

#### DEC-027 — Car Rental With Driver Pre-Service Change

- **Category:** Business / Operations
- **Status:** Approved

**Decision:**

The approved P0-02 change workflow applies specifically to Car Rental With Driver.

The customer and Admin review the old and new booking summaries.

If the change increases the price, the difference must be paid within two hours after approval and notification.

Timely proof submission pauses the timer during Admin verification.

If the payment deadline expires, only the change request is cancelled. The original booking remains effective.

Resource and document changes apply only after successful persistence.

This decision does not automatically authorize identical change workflows for other services.

**Impact:**

The original booking must remain protected until the requested change has been successfully completed.

#### DEC-028 — Self-Drive Eligibility and Handover

- **Category:** Business / Security / Operations
- **Status:** Approved

**Decision:**

Self-Drive requires:

- Valid identity verification.
- Valid active SIM A verification.
- Matching identity and driver information.
- Manual Admin approval.

The minimum age remains subject to a separate TBD and legal validation.

Full payment and document approval are mandatory before vehicle handover.

The rental period starts at the official handover.

**Impact:**

Vehicle handover must be blocked until all required conditions have been satisfied.

#### DEC-029 — Vehicle and Driver Global Scheduling

- **Category:** Operations / Database
- **Status:** Approved

**Decision:**

Vehicle and Driver availability must be checked globally across applicable services.

Operational buffer periods apply to both vehicles and Drivers.

The initial durations were later resolved by the DEC-039 amendment dated 2026-12-27: 120 minutes each for Vehicles and Drivers, with separate Admin-configurable settings.

**Impact:**

Availability checks must account for overlapping schedules and operational buffers, not just the selected service's booking records.

#### DEC-030 — Separate Fleet Availability Dimensions

- **Category:** Operations / Product
- **Status:** Approved

**Decision:**

The following concepts must remain separate:

1. Public fleet catalog information.
2. Date/time-specific booking availability.
3. Internal Admin operational status.

Public catalog information is static published vehicle information.

Dynamic availability belongs to the booking process.

Detailed operational status belongs to the Admin Dashboard.

**Impact:**

The customer interface must not expose internal operational statuses or treat published vehicles as automatically available.

### 4.6 Security and Data Integrity Decisions

#### DEC-031 — Admin High-Risk Re-Authentication

- **Category:** Security
- **Status:** Approved

**Decision:**

High-risk Admin actions require current-password re-authentication after displaying a clear action summary.

The backend validates the password before applying the action.

Failed re-authentication cancels the action and may be recorded in the audit history without storing the password.

High-risk actions include payment approval/rejection, refunds, financial adjustments, important booking cancellations, active vehicle/Driver replacements, tariff changes, and important operational changes.

**Impact:**

High-risk operations must enforce re-authentication server-side, not only through frontend confirmation dialogs.

#### DEC-032 — Audit History for Critical Operations

- **Category:** Security / Database
- **Status:** Approved

**Decision:**

Critical administrative and financial actions must preserve an audit history.

Financial corrections must use recorded adjustment transactions rather than permanently deleting confirmed financial records.

Audit information should identify the actor, timestamp, action, affected record, and relevant before/after values.

**Impact:**

The database and Admin workflows must support traceable operational and financial changes.

#### DEC-033 — Transaction-Safe Booking Operations

- **Category:** Database / Architecture
- **Status:** Approved

**Decision:**

Booking operations that affect resource allocation or financial consistency must use appropriate database transactions and concurrency protection.

The system must prevent:

- Double-booked bus seats.
- Conflicting vehicle schedules.
- Conflicting Driver schedules.
- Duplicate payment or refund processing.
- Inconsistent resource release during booking expiration or cancellation.

**Impact:**

Frontend checks alone are insufficient. Critical invariants must be enforced by backend logic and database mechanisms.

#### DEC-034 — Date, Time, and Deadline Consistency

- **Category:** Architecture / Database
- **Status:** Approved

**Decision:**

The database uses UTC for stored timestamps.

Customer-facing and operational displays use WIB (Asia/Jakarta).

Payment deadlines and booking expiration use authoritative server time.

**Impact:**

Time conversion must be handled consistently and must not depend on the customer's device clock.

#### DEC-035 — Data Privacy and Secure Uploads

- **Category:** Security / Privacy
- **Status:** Approved

**Decision:**

Sensitive customer data and identity documents must be protected.

Allowed upload formats:

- JPG/JPEG.
- PNG.
- PDF.

Maximum upload size: 5 MB per file.

Uploads require backend validation, randomized storage names, and private access controls.

Sensitive data must not be exposed through public tracking or committed to the repository.

**Impact:**

File access, storage, validation, and public endpoints must enforce privacy and security requirements.


#### DEC-036 — Separate Aggregate Booking Payment Status from Proof Verification

- **Category:** Financial / Database
- **Status:** Approved
- **Date:** 2026-12-26
- **Owner:** Project Owner

**Context:**

Business Rules v1.3 listed `rejected` in the Payment status examples, while the finalized database design separates aggregate booking payment status from the verification result of each submitted payment proof. These represent different facts and must not share one status dimension.

**Decision:**

The aggregate booking payment status is limited to:

- `unpaid`
- `pending_verification`
- `partial`
- `paid`

The `rejected` value belongs to an individual payment-proof submission's verification result (for example, `payment_submissions.verification_status`), not to the aggregate booking payment status.

Rejecting a proof submission does not erase previously accepted/recorded funds and does not by itself reset the aggregate booking payment status. Aggregate status must reflect accepted payment records and the amount due. Permitted resubmissions remain separate verification attempts under the existing Business Rules.

**Rationale:**

A booking may have one rejected proof and another accepted payment. Combining proof-review outcome with the aggregate financial state can misrepresent money already received and create inconsistent balances. Separate dimensions preserve financial accuracy and a traceable verification history.

**Consequences:**

- Business Rules v1.3.2, DATABASE.md, and PHYSICAL_DATABASE_DESIGN.md must use the same distinction.
- Backend transitions and database constraints must validate aggregate payment state separately from proof verification state.
- No payment amount, DP percentage, deadline, resubmission allowance, settlement, cancellation, or refund policy is changed by this decision.
- Historical v1.3 and v1.3.1 remain unchanged; v1.3.2 is the active business-rules reference.

**Affected Documents:**

- `CARMADA_BUSINESS_RULES_MASTER_v1.3.2_FINAL.md`
- `DATABASE.md`
- `PHYSICAL_DATABASE_DESIGN.md`

**Related Decisions:** DEC-012, DEC-013, DEC-014, DEC-016, DEC-020.

---

#### DEC-037 — Deterministic Payment Allocation Rounding

- **Category:** Financial / Database
- **Status:** Approved
- **Date:** 2026-12-26
- **Owner:** Project Owner

**Context:**

Partial passenger/seat cancellation may require splitting an existing received payment proportionally across passenger-level allocations. Integer IDR amounts can produce fractional results, so an explicit deterministic rule is required to prevent lost or duplicated rupiah and inconsistent refunds.

**Decision:**

Use the Largest Remainder Method for passenger-level proportional payment allocation:

1. Determine each passenger's allocation weight from the applicable immutable booking price items. When all affected passengers have the same fare, use equal weights. Otherwise, use each passenger's applicable fare/price amount as the proportional weight.
2. Calculate each passenger's exact proportional share using integer-safe arithmetic; do not use binary floating-point money calculations.
3. Assign the integer floor of each exact share first.
4. Distribute the remaining whole rupiah one at a time to passengers in descending order of fractional remainder.
5. When fractional remainders are equal, break ties by ascending `booking_passenger_id`. This makes the result reproducible.
6. The sum of resulting allocations must equal exactly the amount being distributed. No rupiah may be created or lost through rounding.
7. Keep the original received `payments` record immutable. Any cancellation, reallocation, correction, or refund must be represented through the applicable allocation/refund records and audited workflow; never rewrite the historical amount received.
8. Apply this method only when a passenger-level split is required. A booking-level allocation that is not being split remains at booking level.

**Rationale:**

Largest Remainder preserves the exact total while distributing integer rounding differences according to the largest fractional claims. A stable tie-breaker ensures the same inputs always produce the same result.

**Consequences:**

- Backend calculations must use integer-safe or exact-decimal arithmetic.
- Allocation changes must be transactional and preserve financial history.
- Tests must cover equal fares, unequal fares, exact divisions, multiple remainders, tied remainders, and small amounts where some shares may be zero. The implementation must not create zero/negative allocation rows; if the business workflow requires a positive allocation for every passenger, the allocation amount and eligible passenger set must be validated before distribution.
- The algorithm does not change cancellation/refund percentages, payment deadlines, or the amount actually received.

**Affected Documents:**

- `DATABASE.md`
- `PHYSICAL_DATABASE_DESIGN.md`
- Backend payment allocation and partial cancellation services/tests.

**Related Decisions:** DEC-036.

---

#### DEC-038 — Multi-File Payment Evidence and Submission History

- **Category:** Financial / Database / Security / Privacy
- **Status:** Approved
- **Date:** 2026-12-26
- **Owner:** Project Owner

**Context:**

The existing payment-submission model represented evidence with one storage reference and left unresolved whether a submission could contain multiple files. A reliable model must preserve each verification attempt and its evidence, enforce upload limits, protect private files, and retain an auditable history.

**Decision:**

1. One `payment_submissions` row represents one verification attempt. A permitted resubmission creates a new row with the next attempt number. The previous attempt and its verification result remain historical; rows are never reused or overwritten. The existing maximum of two attempts remains unchanged.
2. One payment submission may contain a maximum of **two evidence files**. Each file is limited to **5 MB**. Accepted formats are **JPEG, PNG, and PDF**.
3. Each file is represented by a `payment_submission_files` child row with its own identity and metadata: original filename, randomized storage name/reference, MIME type, file size, upload timestamp, and scan state. The original filename is metadata only.
4. Evidence is immutable after submission. No replacing or overwriting a submitted file. A customer may provide new evidence only through a permitted new submission attempt.
5. The backend validates file size, detected MIME type, and actual file signature/content; extension-only validation is insufficient. Storage is private and uses randomized names. Enforce the two-file limit server-side under a transaction/parent-row lock so concurrent uploads cannot exceed the cap.
6. Evidence remains private. A customer may access evidence for their own booking through an authorized flow. Authorized Admin users may view/download it for verification. Unauthorized Admin users, public users, and unrelated customers are denied. No public file URLs are exposed.
7. The design supports malware scanning without requiring a paid external scanning service at the initial stage. Backend validation is always required. Only an explicitly passed scan state is considered safe for Admin access; pending, failed, unknown, or unavailable scan states must not be displayed/downloaded by Admin.
8. Payment evidence content is retained for **three years after booking completion** as a project policy. Evidence subject to an active dispute or review is placed on hold and is not deleted until the hold is released. Eligible content may be deleted by a scheduled process after retention. Deletion failures are logged and retried. Payment-submission/file metadata and audit history remain after content deletion.
9. Audit activity records customer upload and resubmission, Admin view and download, scan failure, retention deletion, and unauthorized access attempts. Record only necessary actor/system identity, activity, file/submission identity, timestamp, result, and relevant failure/denial reason. Do not log file contents, passwords, access tokens, or unnecessary sensitive data. Audit history is append-only and cannot be edited by ordinary users.

**Rationale:**

Separate file rows preserve a clear one-to-many relationship and allow each evidence object to be validated, scanned, authorized, retained, and audited independently. Immutable attempts preserve the verification history and prevent a later upload from silently changing what an Admin previously reviewed.

**Consequences:**

- Add `payment_submission_files` to the physical schema; remove the single-file evidence reference from `payment_submissions`.
- Enforce the per-submission file cap with transactional concurrency protection.
- Implement private authorized file endpoints and Admin access audit events.
- A file is not available to Admin until its scan state is explicitly passed. Scanner integration must remain replaceable; a missing/unknown scan result is not a pass.
- Retention is a project policy for payment evidence only. Its three-year duration and legal basis must be validated against applicable Indonesian privacy, consumer, accounting, and other legal requirements before public production. This decision does not establish retention periods for other data categories.
- This decision does not authorize application implementation, migrations, or changes to payment amounts, deadlines, verification attempts, or business resubmission policy.

**Affected Documents:**

- `DATABASE.md`
- `PHYSICAL_DATABASE_DESIGN.md`
- Payment evidence upload/access/retention implementation and tests.

**Related Decisions:** DEC-032, DEC-035, DEC-036.

---

#### DEC-039 — Separate Vehicle and Driver Operational Buffer Configuration

- **Category:** Operations / Database
- **Status:** Approved
- **Date:** 2026-12-26
- **Owner:** Project Owner

**Context:**

DEC-029 establishes global Vehicle and Driver scheduling and requires operational buffers for both resource types. The durations were initially unresolved. The Project Owner later confirmed independent initial values of 120 minutes for both resource types through the dated amendment below. A single shared duration would unnecessarily couple two operational needs that may differ, while separate conflict-checking implementations would duplicate logic and increase maintenance cost.

**Decision:**

1. Maintain two independently configurable duration values:
   - `vehicle_buffer_minutes` for Vehicle reservations.
   - `driver_buffer_minutes` for Driver reservations.
2. Apply the relevant buffer before and after each resource's service interval when evaluating scheduling conflicts.
3. Keep one shared resource-conflict checking mechanism. It must select the applicable resource-specific buffer and apply the same conflict semantics consistently across all four services and all applicable booking/change workflows.
4. Keep the two duration values independently configurable by Admin. The approved initial values are vehicle_buffer_minutes = 120 and driver_buffer_minutes = 120; each applies before and after its resource's service interval. These initial values are not a reason to hardcode the settings in application logic.
5. A zero-minute value may be used only if explicitly configured and approved; missing or invalid configuration must not silently be treated as zero or allow a reservation to bypass conflict checks.
6. This decision defines configuration separation and application semantics only. It does not prescribe a new table, column, settings provider, or physical storage mechanism; choose the simplest maintainable implementation during the application architecture stage.
7. This decision does not change booking time anchors, booking deadlines, resource-hold lifecycle, service eligibility, or existing cancellation/reschedule rules.

**Rationale:**

Vehicle turnaround and Driver turnaround are different operational concerns. Separate values preserve the ability to tune each resource type without duplicating conflict logic or introducing unnecessary configuration complexity.

**Consequences:**

- Availability and conflict checks must apply the correct resource-specific buffer globally, not per service.
- Tests must cover Vehicle and Driver independently, including conflicts caused only by the pre-buffer, only by the post-buffer, overlapping expanded intervals, adjacent intervals, and concurrent booking/change requests.
- Admin configuration validation and safe behavior for missing/invalid values must be implemented and tested before the feature is enabled.
- Initial numeric durations are resolved at 120 minutes each by the 2026-12-27 Project Owner amendment; the two settings remain independently Admin-configurable.

**Affected Documents:**

- `PHYSICAL_DATABASE_DESIGN.md`
- Fleet/resource scheduling requirements and implementation tests.
- Admin operational configuration requirements when those are designed.

**Related Decisions:** DEC-029, DEC-033.

**Amendment — 2026-12-27 (Project Owner confirmation)**

The previously TBD initial numeric durations are now approved as follows:

- `vehicle_buffer_minutes = 120` (2 hours).
- `driver_buffer_minutes = 120` (2 hours).

Each configured buffer applies both before and after its resource's service interval. The two settings remain independently configurable by Admin; changing one does not change the other. The shared conflict-check mechanism and fail-safe behavior for missing/invalid configuration remain unchanged.

**Amendment rationale:** The Project Owner confirmed the two-hour operational buffer for both resource types, resolving TBD-007 and TBD-008. This amendment supersedes only the numeric-duration TBD statement; all other DEC-039 provisions remain in force.

---

#### DEC-040 — Tariff Route/Vehicle Scope Matrix

- **Category:** Business / Financial / Database
- **Status:** Approved — Project Owner
- **Approval Date:** 2026-12-26
- **Decision Owner:** Project Owner

**Context:**

The active Business Rules v1.3.2 defines the pricing basis for all four services, while the physical schema allows nullable `route_id` and `vehicle_id` on `tariff_configurations`. The valid service-to-scope combinations are now approved. The exact `tariff_type` and `configuration_key` catalogue remains a separate implementation prerequisite.

**Decision:**

| Service type | Required scope | Forbidden scope | Approved tariff components |
|---|---|---|---|
| `regular_bus` | `route_id` required | `vehicle_id` null | Route fare per seat |
| `private_bus_charter` | `vehicle_id` required | `route_id` null | 1/2/3-day package; extra-day rate; package mileage allowance; excess-kilometre rate |
| `car_with_driver` | `vehicle_id` required | `route_id` null | 12-hour and 24-hour package tariffs |
| `self_drive` | `vehicle_id` required | `route_id` null | 24-hour rental tariff |

The approved rules are:

1. Exactly one of `route_id` or `vehicle_id` is populated for each tariff configuration; neither both-null nor both-populated rows are valid.
2. Regular Bus fare is scoped to a route and charged per seat. The active Business Rules do not explicitly establish a seat-class pricing dimension. Do not introduce one into the schema or tariff key without a separate owner-approved rule.
3. Charter package mileage allowance is associated with the selected package and vehicle tariff configuration. Extra-day and excess-kilometre charges are separate components associated with the same vehicle scope.
4. Charter maximum duration remains a configurable operational limit; DEC-040 does not decide its value or require it to be represented as a monetary tariff component.
5. With Driver overtime is calculated from the selected package tariff at 10% per billed overtime hour. Self-Drive late-return charges are calculated from the 24-hour tariff at 10% per billed hour after the approved one-hour grace period. These are formulas already stated in Business Rules, not independent arbitrary amounts.
6. A tariff change affects new quotations/bookings only; immutable booking price snapshots preserve previously agreed amounts, except through an explicitly approved change workflow.
7. For the same service, scope, tariff component/key, and effective time, no more than one active applicable tariff may exist. Effective-period overlap and concurrent tariff updates must be prevented transactionally or by an appropriate database mechanism. The exact uniqueness key and allowed component catalogue must be finalized before implementing this enforcement.
8. DEC-040 does not approve any monetary values, mileage limits, maximum duration, a new seat-class dimension, or a specific physical storage/configuration design.

**Rationale:**

This matrix follows the existing service-specific pricing basis and makes the nullable route/vehicle references unambiguous. It avoids mixing route-based bus fares with vehicle-based rental/charter tariffs and preserves the current formula-based overtime/late-fee rules.

**Consequences:**

- Treat the service-to-scope matrix and exactly-one route/vehicle reference rule as approved requirements for the physical schema and tariff workflows.
- Implement route/vehicle scope validation for the four service types.
- Define and validate the allowed `tariff_type` and `configuration_key` catalogue for each service before enforcing component-level uniqueness/effective-date overlap.
- Add tests for invalid route/vehicle combinations, duplicate effective tariffs, effective-date boundaries, and service-specific calculation components.
- Keep unresolved pricing dimensions and values explicitly TBD; no monetary or operational values are approved by DEC-040.

**Affected Documents:**

- `CARMADA_BUSINESS_RULES_MASTER_v1.3.2_FINAL.md` (only if owner approves a business-rule clarification)
- `DATABASE.md`
- `ERD.md`
- `PHYSICAL_DATABASE_DESIGN.md`
- Tariff management and server-side pricing requirements/tests.

**Related Decisions:** DEC-029, DEC-033, DEC-037.

---

#### DEC-041 — Approved Status Transition Matrix

- **Category:** Business / Operations / Financial / Database / Security
- **Status:** Approved
- **Date:** 2026-12-26
- **Owner:** Project Owner

**Context:**

Business Rules v1.3.2 and the Physical Database Design baseline define status dimensions and lifecycle values, but a complete transition policy is needed to govern actors, source-to-target transitions, business guards, and transactional side effects. A database CHECK constraint limits allowed values; it does not by itself enforce transition authorization or workflow correctness.

**Decision:**

The Project Owner approved the following status-transition policies and the eight policy questions recorded during review. Status dimensions remain separate: booking lifecycle, aggregate booking payment, individual payment-proof verification, Self-Drive document verification, cancellation, refund, trip, passenger check-in, and resource/vehicle/Driver operational states.

**A. Booking lifecycle**

| From | To | Trigger / required condition | Actor / enforcement |
|---|---|---|---|
| `created` | `awaiting_payment` | Booking, applicable resource hold, and initial payment deadline are committed successfully. | System; one database transaction. |
| `awaiting_payment` | `pending_verification` | A required manual payment-proof or Self-Drive document verification is pending. Detailed type and result remain in their own verification record. | System; backend validation. |
| `pending_verification` | `awaiting_payment` | Payment proof is rejected while the payment deadline remains valid; remaining time resumes and is not reset. This does not apply to failed Self-Drive document verification. | System/Admin result; transactional deadline update. |
| `awaiting_payment` or `pending_verification` | `confirmed` | Service-specific confirmation conditions below are satisfied and required actual payment is recorded. Proof upload alone never qualifies as payment. | System after valid Admin verification/receipt recording; service-specific gate. |
| `awaiting_payment` or `pending_verification` | `expired` | Applicable payment/verification deadline expires or final rejection requires expiry under the service workflow. | System; resource release in the same effective expiry transaction. |
| Non-terminal pre-service booking state | `cancelled` | Cancellation becomes effective after required customer choice and review/approval, where applicable. | Authorized workflow; atomic cancellation/resource release. |
| `confirmed` | `cancelled` | Approved customer cancellation or applicable Carmada service-failure remedy becomes effective. | Authorized workflow; atomic transaction. |

Booking confirmation conditions:

| Service | Confirmation condition |
|---|---|
| Regular Bus | At least 50% down payment has actually been received and verified. Full settlement remains mandatory before departure. |
| Private Bus Charter | At least 50% down payment has actually been received and verified. Final settlement follows the approved post-trip service rules. |
| Car Rental With Driver | Full payment has actually been received and verified before service starts. |
| Car Rental Self-Drive | Required documents are verified and full payment has actually been received and verified before vehicle handover. |

A `confirmed` booking does not waive later settlement obligations. `cancelled` and `expired` are terminal and cannot be reactivated; a new transaction requires a new booking. Booking does not gain `active` or `completed` states. Service completion is recorded on the relevant operational trip/rental record.

**B. Aggregate booking payment**

| From | To | Trigger / required condition |
|---|---|---|
| `unpaid` | `pending_verification` | A proof awaits review and no accepted/recorded amount establishes `partial` or `paid`. |
| `unpaid` | `partial` | Actual received payment is verified and recorded below the amount due. |
| `unpaid` | `paid` | Actual received payment is verified and recorded at/above the amount due. |
| `pending_verification` | `unpaid` | All pending proofs are closed/rejected and no accepted payment remains. |
| `pending_verification` | `partial` or `paid` | Actual accepted/recorded funds determine the aggregate amount. |
| `partial` | `paid` | Further actual accepted/recorded payment reaches the amount due. |

A booking with verified received funds below the amount due remains `partial` even if another proof is pending or rejected. Rejection never erases previously accepted funds. `paid` does not regress to `unpaid` or `partial`; corrections and refunds use separate financial records. Excess payment must be recorded explicitly and not silently treated as additional revenue.

**C. Individual payment-proof verification**

- Lifecycle: `pending` → `accepted` or `rejected`.
- A terminal verification outcome is immutable. Resubmission creates a new submission record and preserves the previous attempt.
- Uploading proof does not create an actual payment record; Admin must verify and record actual receipt.
- DEC-038 maximum of two payment-proof attempts total remains applicable.

**D. Self-Drive document verification**

- Lifecycle: `pending` → `verified` or `failed`.
- Document verification and payment verification are separate dimensions.
- Terminal verification outcomes are immutable. A correction/re-upload is handled as a new recorded verification submission; the previous outcome remains in history.
- No additional maximum attempt count for document verification is established by this decision.
- Failed verification or the applicable verification timeout follows the Self-Drive expiry/cancellation workflow and releases the resource only when the booking's terminal outcome becomes effective.
- Vehicle handover remains blocked until documents are verified and full payment is received and verified.

**E. Cancellation and refund**

Cancellation lifecycle:

| From | To | Trigger / required condition |
|---|---|---|
| `requested` | `under_review` | Request and reason are recorded; resource remains held. |
| `under_review` | `approved` | Authorized review approves the request; approval alone does not make cancellation effective or release resources. |
| `approved` | `processed` | Cancellation is made effective and booking becomes `cancelled`; resource release and booking state commit atomically. |
| `under_review` | `rejected` | Authorized Admin records rejection and reason; booking and resource hold remain effective. |

Refund lifecycle:

| From | To | Trigger / required condition |
|---|---|---|
| `requested` | `approved` or `rejected` | Admin evaluates eligibility, actual received funds, applicable refund rule, and evidence. |
| `approved` | `processing` | Authorized manual transfer workflow begins. |
| Transfer attempt | `failed` | A specific transfer attempt fails; record failure reason and retain the approved refund request. |
| `failed` transfer attempt | New `processing` attempt | Authorized retry creates a separate transfer-attempt record with unique reference/idempotency protection. |
| `processing` | `completed` | Actual transfer is verified and evidence is recorded. |

Cancellation and refund are independent lifecycles. A cancellation does not imply a completed refund. A rejected refund request is terminal for that request. A completed refund is not reverted; any later correction is a separate financial record. Each transfer attempt must be independently traceable to prevent duplicate transfers.

**F. Trip and passenger check-in**

- Normal trip path: `scheduled` → `boarding` → `departed` → `completed`.
- `delayed` is a temporary operational condition/state. When service resumes, the trip returns to the appropriate prior operational stage; delay history is retained.
- `cancelled` is terminal for a trip cancelled before departure after the applicable customer-choice/service-failure workflow. A trip already `departed` must not be changed to `cancelled` to erase the departure fact; subsequent events are recorded as operational incidents/corrections.
- Passenger check-in: `not_checked_in` → `checked_in` before departure; `no_show` may be assigned only after departure when the passenger is absent.
- QR check-in must be atomic and idempotent.

**G. Dimensions intentionally not finalized**

Do not define transition constraints for schedule status, maintenance/unavailability status, vehicle availability/fitness/lifecycle combinations, Driver eligibility/lifecycle, seat-replacement mapping, notification delivery, and document issuance/supersession until their complete workflows and allowed values are approved.

**Non-negotiable integrity rules:**

1. A state change and its required financial/resource side effects commit in one transaction.
2. A cancellation request or approval alone does not release a seat, vehicle, or Driver; release occurs when cancellation becomes effective.
3. Expiry/cancellation releases resources only after the terminal decision becomes effective and the release is committed.
4. Payment-proof rejection never erases accepted payment.
5. Refund completion requires actual transfer evidence, not a UI action.
6. Terminal states and historical verification outcomes are not silently reopened or overwritten.
7. Record actor, timestamp, reason, and relevant before/after values for important status changes.
8. Backend services enforce transition authorization and order; CHECK constraints enforce allowed values only.

**Consequences:**

- Implement the approved transitions in application services and status-history/audit records only after separate implementation authorization.
- Finalize allowed values separately from transition rules before adding CHECK constraints.
- Add positive/negative tests for permitted and forbidden transitions, concurrency, rollback, idempotency, deadlines, resource release, and payment/refund invariants.
- Approval of DEC-041 does not authorize migrations, SQL execution, database changes, or application implementation.

**Affected Documents:**

- `PHYSICAL_DATABASE_DESIGN.md` §10–13.
- `CARMADA_BUSINESS_RULES_MASTER_v1.3.2_FINAL.md` only if a separately approved business-rule clarification is required.
- Future application workflow/service and test specifications.

**Related Decisions:** DEC-008, DEC-012, DEC-014, DEC-015, DEC-016, DEC-017, DEC-019, DEC-020, DEC-021, DEC-028, DEC-029, DEC-030, DEC-032, DEC-033, DEC-034, DEC-036, DEC-038, DEC-039, DEC-040.

---
---

#### DEC-042 — Maintenance Conflict Resolution for Existing Reservations

- **Category:** Operations / Product / Security / Database
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

Business Rules §12.4 requires maintenance to block new bookings and overlapping schedule changes, and prohibits an unfit or unsafe vehicle from entering service. Physical Database Design §5.6 requires maintenance/unavailability writes and resource reservations to serialize through the same Vehicle parent lock. However, neither document defines the operational outcome when a newly planned maintenance/unavailability period overlaps an already-held or confirmed reservation. DEC-041 explicitly deferred maintenance/unavailability transitions. Silently releasing a reservation would violate the approved resource-hold and cancellation semantics.

**Approved decision (Project Owner confirmed 2026-12-27):**

Adopt the following safety-first, reservation-preserving conflict-resolution workflow for Vehicle maintenance/unavailability. Approval establishes business policy only; it does not authorize application implementation, migrations, SQL execution, or database changes.

1. **Impact preview and serialization**
   - Before a planned maintenance/unavailability period is committed as an active blocker, lock the Vehicle parent row using the shared resource lock order.
   - Find every active held/confirmed resource reservation whose buffered conflict interval overlaps the proposed maintenance interval. Do not add another buffer around the maintenance interval unless a separate rule is approved.
   - The same Vehicle parent lock must serialize reservation creation/change and maintenance/unavailability changes. Recheck the impact set after obtaining the lock.
   - A committed maintenance/unavailability period blocks new bookings and changes for its interval, even while existing conflicts are being resolved. Existing reservations remain visible and must not be silently released.

2. **Planned maintenance with existing reservations**
   - Record the maintenance plan and affected reservation list for Admin review.
   - Resolve each affected reservation before its affected service starts: either assign a compatible replacement resource through the approved replacement checks, or follow the existing customer-choice/cancellation and Carmada-caused service-failure rules. The Vehicle remains blocked for the maintenance interval.
   - A replacement must pass global availability/buffer, fitness, lifecycle, service compatibility, capacity, and facility checks. For Regular Bus schedule replacement, validate seat inventory and every affected passenger's seat mapping; never auto-map incompatible seats.
   - Apply replacement and related reservation/schedule/seat mapping/history changes atomically. Preserve the original resource assignment in history.
   - Do not treat an Admin maintenance entry, approval, or customer notification as an effective booking cancellation or resource release.

3. **Urgent safety/fitness exception**
   - If inspection or an incident indicates that a Vehicle may be unsafe, Admin must immediately prevent new assignment and mark its fitness as unfit or under_review as supported by the existing approved fitness policy. Safety must not wait for customer/booking resolution.
   - Keep affected booking/resource history intact and create an auditable operational exception for each impacted service.
   - Contact affected customers and pursue a compliant replacement where available; otherwise follow the existing Carmada-caused service-failure/customer-choice remedy. Do not force an unsafe Vehicle into service or silently cancel the booking.

4. **Return to bookable status**
   - Maintenance completion alone does not restore bookability. Require recorded completion and a fitness confirmation consistent with Business Rules §12.1 and §12.4.
   - Preserve inspection, maintenance, replacement, customer communication, and decision history.

5. **State/schema boundary**
   - Do not introduce maintenance status values, new reservation statuses, new CHECK constraints, or physical columns based solely on this proposal. DEC-041 deferred these dimensions.
   - Define the final state machine, audit/event model, Admin permissions, customer-choice points, and schema mapping only after Project Owner approval.
   - Driver unavailability and Driver replacement exceptions remain governed by their separate approved eligibility/scheduling rules and require their own detailed workflow if new cases are identified.

**Rationale:**

This approach prevents a maintenance record from silently invalidating a customer commitment, protects safety immediately, preserves resource holds until a valid operational outcome is committed, and reuses the existing replacement, cancellation, resource-locking, and audit principles.

**Owner approval record:**

Project Owner approved the recommended safety-first workflow on 2026-12-27, including explicit Admin resolution for affected pre-confirmation holds (`created`, `awaiting_payment`, `pending_verification`) and confirmed bookings. Existing reservations must not be silently cancelled or released. Driver unavailability remains outside this Vehicle-specific decision and requires a separate workflow if needed. Physical state mapping, audit/event model, permissions, and tests remain design work; approval does not authorize implementation or database changes.

**Affected Documents:**

- CARMADA_BUSINESS_RULES_MASTER_v1.3.3_FINAL.md
- PHYSICAL_DATABASE_DESIGN.md
- Fleet operations, vehicle replacement, booking change/cancellation workflows, and tests.

**Related Decisions:** DEC-029, DEC-039, DEC-041.

#### DEC-043 — Private Bus Charter Additional-Day Billing

- **Category:** Business / Financial
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

DEC-040 establishes 1-, 2-, and 3-day Private Bus Charter base packages and an extra-day tariff beyond the 3-day package. The previous rules did not fully specify partial additional days or exact duration boundaries.

**Approved decision (Project Owner confirmed 2026-12-27):**

1. Charter duration is measured as elapsed time from the service start timestamp, not by calendar-day boundaries.
2. The 3-day base package covers 72 complete elapsed hours. The 1- and 2-day packages remain the applicable shorter-duration packages under DEC-040; this decision does not alter their package-selection rules.
3. Any positive duration beyond the 3-day package's exact 72-hour boundary is rounded up to one additional billable day.
4. An exact 72-hour boundary does not create an extra day. Exactly 72 hours uses the 3-day package with zero extra days; any duration greater than 72 hours requires at least one extra day.
5. Extra-day quantity is max(0, ceil((T - 72 hours) / 24 hours)), where T is elapsed service duration. Extra-day billing applies only after the 3-day base package, consistent with DEC-040. No additional grace period is introduced.

**Examples:**
- Exactly 72 hours with a 3-day package: 0 extra days.
- More than 72 hours and up to 96 hours with a 3-day package: 1 extra day.
- Exactly 96 hours: 1 extra day; any duration greater than 96 hours and up to 120 hours: 2 extra days.

**Explicitly not decided:**
- Whether extra days add mileage allowance, and how such allowance would be configured or calculated.
- Charter maximum duration, which remains TBD.
- Actual package, extra-day, or excess-kilometre amounts.

**Rationale:**

Elapsed 24-hour blocks provide deterministic billing boundaries independent of calendar-day changes. Rounding any positive remainder up avoids treating a partial additional service day as free while preserving exact-boundary behavior.

**Impact:**

- Charter quotation and final settlement must use this rule for extra-day quantity.
- The selected base package and its mileage allowance remain immutable booking snapshots.
- The extra-day tariff remains a separate price component.
- Tests must cover exact boundaries, the smallest positive duration beyond a boundary, partial additional days, and multiple additional days.
- This decision does not authorize application implementation, migrations, SQL execution, or database changes.

**Related Decisions:** DEC-040, DEC-041.

---
---
#### DEC-046 — Public Tracking Primary Network Identity Granularity

- **Category:** Security / Privacy / Database / Architecture
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

DEC-045 approved a composite public-tracking attempt identity but left the network bucket granularity unresolved. That granularity must be explicit so that implementation cannot silently choose a broad subnet or use inconsistent address representations.

**Approved decision (Project Owner confirmation received 2026-12-27):**

1. The primary composite verification-block identity uses the full canonical client IP address: IPv4 as a single-address /32 identity and IPv6 as a single-address /128 identity. No broader IPv4 or IPv6 subnet prefix is used for this primary identity.
2. The canonical address is obtained only from the explicitly trusted proxy configuration described by DEC-045. Untrusted client-supplied forwarding headers must never influence the identity.
3. The canonical IP address is included only as an input to the dedicated, versioned HMAC derivation of the composite identity. Raw IP addresses must not be persisted in the attempt ledger, aliases, analytics, or logs.
4. The primary identity remains composite: normalized booking-code digest plus the full-address network identity. It is not an IP-only block and does not replace booking-code verification.
5. The independent network-level abuse throttle remains a separate control. Its thresholds, window, response behavior, and operational exceptions remain unresolved and require separate review. It must not silently impose or extend the DEC-044 seven-day booking-verification block.
6. IPv6 privacy-address rotation and changes in client network may produce a different primary composite identity. The separate network-level abuse throttle is the designated complementary control; its policy parameters were subsequently resolved by DEC-047. Shared-network collateral validation remains mandatory before production activation.

**Rationale:**

Using a single canonical address rather than a broad subnet reduces collateral lockouts among unrelated customers sharing a larger network prefix. It does not eliminate sharing at one public IP address, and it does not by itself prevent identity rotation. Those residual risks are handled separately through the approved-but-not-yet-parameterized network abuse throttle rather than broadening the primary seven-day block.

**Impact:**

- DEC-045 remains in force; this decision resolves only its primary network bucket granularity.
- Security and physical-schema proposals must specify IPv4 /32 and IPv6 /128 canonical address identity.
- The HMAC input must use an unambiguous, versioned canonical encoding and must not expose raw addresses.
- DEC-047 resolves secondary throttle policy parameters; shared-network collateral validation is documented in `PUBLIC_TRACKING_SHARED_NETWORK_IMPACT_VALIDATION_PLAN_v1.0.md` and remains mandatory before production activation. Trusted proxy topology, HMAC provisioning/rotation, retention, phone normalization, session lifecycle, and exact physical schema remain separate open items.
- This decision does not authorize migrations, SQL, application code, production deployment, or database changes.

**Affected Documents:**

- `PUBLIC_TRACKING_SECURITY_DESIGN_PROPOSAL_v1.4.md`
- `PUBLIC_TRACKING_PHYSICAL_SCHEMA_PROPOSAL_v1.3.md`
- `TECHNICAL_DESIGN_READINESS_AUDIT_v1.6.md`
- `PUBLIC_TRACKING_SHARED_NETWORK_IMPACT_VALIDATION_PLAN_v1.0.md`
- `PHYSICAL_DATABASE_DESIGN.md` (reference alignment only; candidate tracking relations remain outside the final baseline).

**Related Decisions:** DEC-044, DEC-045, DEC-047.

---

#### DEC-047 — Secondary Public Tracking Network Abuse Throttle

- **Category:** Security / Privacy / Operations
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

DEC-045 approved a separate network-level abuse throttle to mitigate primary-identity rotation without changing the DEC-044 seven-day block. DEC-046 selected full canonical client IP (/32 IPv4, /128 IPv6) for the primary composite identity. The secondary throttle needs explicit aggregation and cooldown parameters, while shared NAT, carrier-grade NAT, enterprise, school, and public Wi-Fi networks create collateral-blocking risks.

**Approved decision (Project Owner confirmed 2026-12-27):**

1. The secondary network throttle aggregates IPv4 addresses by canonical /24 prefix and IPv6 addresses by canonical /64 prefix. This aggregation applies only to the secondary throttle; the primary DEC-044 identity remains full canonical IP (/32 IPv4, /128 IPv6) combined with the normalized booking-code identity under DEC-045/DEC-046.
2. The secondary throttle activates a cooldown when 30 failed public-tracking verifications occur within a rolling 15-minute window for the same canonical network prefix.
3. The cooldown lasts 15 minutes from imposition. Requests during an active cooldown do not append failure events for that bucket and do not extend or reset the cooldown.
4. The customer-facing response remains generic and must not disclose the prefix, counter, threshold, or whether the secondary throttle caused the response.
5. The secondary throttle uses a separate privacy-preserving HMAC purpose/key namespace. Raw IP addresses and raw network prefixes must not be persisted, logged, or exposed in analytics or exception context.
6. The secondary throttle must remain independent of the primary seven-day block. It must not create, clear, shorten, or extend a DEC-044 block, and a secondary cooldown must never be interpreted as a seven-day booking-level ban.
7. Before production activation, validate shared-network collateral impact using representative shared-NAT, carrier-grade-NAT, enterprise, school, public Wi-Fi, and IPv6 address-rotation scenarios. Record the results and obtain explicit owner acceptance of the residual risk. If validation is not satisfactory, do not silently change these approved values; return with evidence and a proposed DEC revision.

**Rationale:**

A bounded prefix-level throttle adds friction against repeated attempts distributed across changing full-IP identities, while the separate namespace and independent cooldown preserve the primary composite block's scope. The validation gate is necessary because many legitimate customers may share one public prefix.

**Consequences:**

- IPv4 /24 and IPv6 /64 are used only for secondary aggregation; primary identity remains /32 and /128.
- The secondary threshold is 30 failures in a rolling 15-minute window, followed by a 15-minute non-extending cooldown.
- Exact physical schema, atomic transaction implementation, retention/cleanup, trusted-proxy topology, HMAC provisioning/rotation, phone normalization, and session lifecycle remain subject to technical review.
- Shared-network impact validation is a mandatory pre-production gate.
- This decision does not authorize migrations, SQL, application code, production deployment, or database changes.

**Affected Documents:**

- `PUBLIC_TRACKING_SECURITY_DESIGN_PROPOSAL_v1.4.md`
- `PUBLIC_TRACKING_PHYSICAL_SCHEMA_PROPOSAL_v1.3.md`
- `TECHNICAL_DESIGN_READINESS_AUDIT_v1.6.md`
- `PHYSICAL_DATABASE_DESIGN.md` (reference alignment only; candidate relations remain outside the final baseline).

**Related Decisions:** DEC-044, DEC-045, DEC-046.

---

#### DEC-045 — Public Tracking Verification Technical Direction

- **Category:** Security / Privacy / Database / Architecture
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

DEC-044 defines the customer-facing public-tracking lockout policy but intentionally leaves its technical enforcement mechanism open. The project requires exact rolling-window behavior, protection against concurrent requests, shared state across application workers, and privacy-preserving rate-limit identity. A naive booking-code-only lockout creates a denial-of-service risk against a legitimate customer; a network-only lockout creates collateral blocking for unrelated customers sharing a network.

**Approved technical direction (Project Owner confirmed 2026-12-27):**

1. The seven-day verification block uses a composite attempt identity derived from a normalized booking-code digest and a privacy-preserving client/network bucket obtained only through trusted proxy configuration. It must not be keyed by booking code alone or network identity alone.
2. A separate network-level abuse throttle is an approved design direction to mitigate bucket rotation. It must remain separate from, and must not silently create or extend, the DEC-044 seven-day verification block. Its threshold and customer-facing behavior remain TBD and require a separate review before implementation.
3. PostgreSQL is the preferred primary persistence direction for an exact rolling-window attempt ledger and atomic enforcement. This is an architecture direction, not approval of exact physical schema, migrations, SQL, or database changes.
4. Successful verification does not clear prior failure events or reset a block unless a later explicit decision changes this behavior.
5. Successful verification issues an opaque, cryptographically random, server-side tracking session bound to exactly one booking. Only a token digest is persisted; expiry and revocation are enforced server-side. Session lifetime, idle timeout, renewal, and revocation details remain TBD.
6. Client/network identity must be derived only from explicitly trusted proxy configuration. Raw IP addresses must not be persisted in the attempt ledger; the canonical network identity is keyed/digested. Prefix granularity remains TBD pending deployment topology and shared-network impact review.
7. Attempt identity uses a dedicated, versioned HMAC key kept outside source control and database rows. Key rotation must preserve active seven-day blocks during the overlap period.
8. The implementation must fail closed if the authoritative persistence mechanism is unavailable; it must not bypass verification throttling.
9. No raw booking codes, WhatsApp values, client IP addresses, verification credentials, or tracking tokens may be written to logs, analytics, or rate-limit records.

**Explicitly unresolved:**

- Exact network bucket granularity and trusted proxy deployment configuration.
- Secondary network-throttle threshold, window, response semantics, and operational exceptions.
- Phone-number normalization implementation and handling of ambiguous legacy values.
- Physical table/column/index/retention design and cleanup cadence.
- HMAC key rotation overlap procedure and secret provisioning.
- Tracking-session lifetime, idle timeout, renewal, logout/revocation behavior.
- Exact rolling-window cutoff convention to be fixed consistently in implementation tests.

**Rationale:**

The selected direction balances brute-force resistance, avoidance of booking-code-only denial of service, and reduced collateral lockout on shared networks. PostgreSQL provides the project's existing shared transactional persistence layer, while a dedicated event ledger can represent an exact rolling window more accurately than a generic TTL counter. Keeping unresolved deployment and lifecycle values explicit avoids inventing production behavior.

**Impact:**

- Public tracking security design must be updated to v1.1 and identify these directions as owner-approved.
- The physical ledger and session schema remain proposals until separately reviewed and authorized.
- Implementation requires a serialized transaction boundary, row-level locking, server-authoritative timestamps, and tests for concurrency, exact time boundaries, worker sharing, privacy, and booking isolation.
- No business policy change is made to DEC-044; its five-failure/15-minute and seven-day block remain authoritative.
- This decision does not authorize migrations, SQL, extension installation, code changes, production deployment, or local database operations.

**Affected Documents:**

- `PUBLIC_TRACKING_SECURITY_DESIGN_PROPOSAL_v1.4.md`
- `TECHNICAL_DESIGN_READINESS_AUDIT_v1.6.md`
- `PUBLIC_TRACKING_PHYSICAL_SCHEMA_PROPOSAL_v1.3.md` (proposed physical design; implementation remains gated).
- Future implementation documents, after separate authorization.

**Related Decisions:** DEC-008, DEC-031, DEC-032, DEC-033, DEC-044.

---

#### DEC-044 — Public Booking Tracking Temporary Block Duration

- **Category:** Security / Privacy
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

DEC-008 already requires booking-code plus WhatsApp verification, a maximum of five failed attempts within fifteen minutes, generic errors, and temporary blocking. The duration of that temporary block was not specified.

**Approved decision (Project Owner confirmed 2026-12-27):**

1. A maximum of five failed public-tracking verification attempts is permitted within a rolling fifteen-minute failure window.
2. Once the threshold is reached, further verification attempts for the affected rate-limit identity are blocked for seven days (168 hours) from the time the block is imposed.
3. The block expires automatically after the seven-day period. No manual Admin unlock is required by this decision.
4. Attempts during an active block must not extend or reset the existing block duration.
5. The customer-facing response remains generic and must not reveal whether the booking code, WhatsApp value, or rate-limit state caused verification failure.
6. Raw booking codes, WhatsApp values, verification credentials, and tracking bearer tokens must not be written to application/security logs or analytics.

**Rationale:**

A fixed seven-day block gives a meaningful protective period for public booking tracking while avoiding an indefinite lockout or a month-long disruption from a mistaken or abusive attempt pattern.

**Impact:**

- Business Rules §3.2 and the public-tracking technical design must use the same seven-day duration.
- The backend must enforce the failure window and block expiry atomically across application workers/instances.
- The implementation must use a privacy-preserving rate-limit identity and must not rely on process-local counters.
- Tests must cover threshold behavior, exact block expiry, attempts during an active block, concurrent failures, and generic responses.
- DEC-044 approves the customer-facing lockout policy only. It does not approve a specific database schema, cache provider, key derivation implementation, Laravel code, migrations, SQL execution, or database changes.

**Related Decisions:** DEC-008, DEC-031, DEC-032.

---

#### DEC-048 — Free-Only Initial Hosting Target

- **Category:** Architecture / Operations / Financial
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

Carmada needs an initial hosted environment for development review and portfolio demonstration. The Project Owner requires a zero-cost starting option and does not want to pay for hosting.

**Decision:**

1. The initial hosting target is **Render Free** for the Laravel web application, using a Docker-based deployment, and **Neon Free** for PostgreSQL.
2. Use the provider-supplied free Render subdomain. Purchasing or configuring a paid custom domain is not part of this decision.
3. Keep both services on their free plans. Do not intentionally enable paid instances, paid add-ons, paid storage, or plan upgrades. Do not add a payment method to Render for this project setup.
4. This target is for development, testing, and portfolio demonstration only. It is not a production availability, performance, backup, or disaster-recovery commitment.
5. Render's application filesystem is ephemeral. User uploads and other durable files must not be stored on the web service's local filesystem. A persistent file-storage provider is not selected by this decision.
6. Do not place real customer personal data, identity documents, driving-license images, or payment evidence in the free demonstration environment. Use synthetic/demo data until an appropriately reviewed private storage and data-handling arrangement exists.
7. Before deployment, verify the current free-plan limits, service-region compatibility, environment-variable handling, database connection settings, and trusted-proxy behavior against the actual deployment configuration. Never trust forwarded client-IP headers without a verified proxy trust configuration.
8. Monitor free-tier usage and suspend or reduce demo activity if approaching provider limits. Do not upgrade or incur charges without a separate explicit Project Owner decision.

**Rationale:**

This combination provides a zero-cost initial route while keeping PostgreSQL as the project's database technology. Neon is selected for the database because Render's free PostgreSQL offering has a short-lived lifecycle unsuitable as the intended persistent database for this demo. The limitations are accepted for an early portfolio environment, not for production operations.

**Consequences:**

- Deployment documentation must describe cold starts, ephemeral application storage, provider quotas, and the absence of production SLA guarantees.
- Payment-evidence and customer-document upload workflows must remain disabled or use synthetic non-sensitive demo files until a separately approved persistent private-storage solution is available.
- Deployment must use environment-managed secrets; credentials and keys must never be committed to Git.
- The actual Render proxy topology and Laravel trusted-proxy configuration remain a pre-activation security check.
- This decision authorizes documentation of the hosting target only. It does not authorize application code changes, Dockerfile/workflow changes, database migrations, SQL, production data migration, account creation, or deployment activation.

**Affected Documents:**

- `DEPLOYMENT_BASELINE_v1.0.md`
- Future deployment and environment configuration documentation.

**Related Decisions:** DEC-001, DEC-038, DEC-045, DEC-046, DEC-047.

---

#### DEC-049 — Public Tracking P0 Technical Contract Closure

- **Category:** Security / Architecture / Database
- **Status:** Approved — Project Owner confirmation received 2026-12-27
- **Date:** 2026-12-27
- **Owner:** Project Owner

**Context:**

The Project Owner explicitly approved all five technical recommendations in Public Tracking P0 Closure Recommendation v1.0 on 2026-12-27.

**Decision:**

1. **Rolling-window boundary:** A qualifying event must satisfy event_at > decision_time - 15 minutes and event_at <= decision_time. The lower boundary is exclusive and upper boundary inclusive. Acquire all required serialization locks first, obtain PostgreSQL clock_timestamp() once, and reuse that captured instant consistently for the transaction's threshold calculations and event timestamps. Do not use a transaction-start timestamp after waiting on locks.
2. **Cross-throttle order and atomicity:** Evaluate the primary DEC-044 block first. If active, reject generically and append no event to either ledger. Otherwise evaluate the secondary DEC-047 prefix cooldown. If active, reject generically and append no event to either ledger. Only when neither is active and credential verification actually fails, append exactly one event to each ledger atomically and evaluate each threshold independently. Valid credentials append no failure events and do not clear/reset prior state. Neither control may create, clear, shorten, or extend the other's state.
3. **Session:** Issue a booking-scoped opaque token containing 256 bits of cryptographically secure randomness; persist only its SHA-256 digest. Absolute TTL is 30 minutes from issuance. No idle timeout, sliding renewal, or concurrent-session cap is required for MVP. Enforce expiry and server-side revocation on every tracking request. Cookie attributes: Secure, HttpOnly, SameSite=Lax, host-only (no Domain attribute), and Path scoped to the final public-tracking route prefix. Never expose the token in URLs, referrers, logs, or analytics.
4. **HMAC and rotation:** Use HMAC-SHA-256 with purpose-separated keys derived using HKDF. Encode canonical fields using an unambiguous, versioned, length-prefixed binary encoding, not delimiter concatenation. Primary and secondary purposes must use separate derived keys/namespaces. During planned rotation, the new key is write-active and old key read-only for alias lookup/migration. Maintain at least 168 hours plus a safety margin of overlap; do not retire an old key while active blocks/cooldowns depend on its aliases. Emergency rotation must preserve active state or fail closed. Exact HKDF parameters, secret source/provisioning, key IDs, and runbook remain review gates.
5. **WhatsApp normalization:** Evaluate giggsey/libphonenumber-for-php and use E.164 canonical form for valid, unambiguous values. Do not guess country codes for ambiguous inputs or silently rewrite historical booking snapshots. Define invalid/ambiguous handling and legacy snapshot compatibility before implementation. Package installation and version pinning are not authorized.

**Rationale:**
These contracts provide deterministic time semantics, atomic independent throttles, bounded booking-scoped sessions, rotation-safe privacy-preserving identities, and consistent international phone comparison.

**Consequences:**
- Update the security design, physical schema proposal, test specification, and readiness register to reflect these contracts.
- Exact physical schema, migrations, SQL, package installation, Laravel code, secret generation/provisioning, trusted-proxy configuration, deployment, and production activation remain separately gated.
- Trusted proxy topology, physical schema review, retention/cleanup, shared-network impact validation and explicit residual-risk acceptance, and security test execution remain open.

**Affected Documents:**
- PUBLIC_TRACKING_SECURITY_DESIGN_PROPOSAL_v1.6.md
- PUBLIC_TRACKING_PHYSICAL_SCHEMA_PROPOSAL_v1.5.md
- PUBLIC_TRACKING_SECURITY_TEST_SPECIFICATION_v1.1.md
- PUBLIC_TRACKING_MVP_READINESS_CLOSURE_v1.1.md

**Related Decisions:** DEC-044, DEC-045, DEC-046, DEC-047.

## 5. Deferred Decisions and MVP Exclusions

The following capabilities are intentionally excluded from the MVP:

| ID | Capability | Status |
|---|---|---|
| DEF-001 | Customer registration and customer accounts | Deferred |
| DEF-002 | Partner or third-party fleet management | Deferred |
| DEF-003 | Advanced role-based access control | Deferred |
| DEF-004 | Driver login and Driver dashboard | Deferred |
| DEF-005 | Payment gateway integration | Deferred |
| DEF-006 | Automatic bank reconciliation | Deferred |
| DEF-007 | Automated WhatsApp API integration | Deferred |
| DEF-008 | SMS and push notifications | Deferred |
| DEF-009 | Chatbot and automated customer support | Deferred |
| DEF-010 | GPS tracking and map-routing integration | Deferred |
| DEF-011 | Automatic vehicle dispatch | Deferred |
| DEF-012 | OCR-based identity verification | Deferred |
| DEF-013 | Advanced maintenance management | Deferred |
| DEF-014 | Data warehouse and advanced analytics | Deferred |
| DEF-015 | Automated backup infrastructure | Deferred |

These exclusions must not be implemented as MVP requirements without explicit project-owner approval.

---

## 6. Pending Values and Validation Requirements

The following items are deliberately unresolved. They are not approved production values.

| ID | Item | Current Status | Required Action |
|---|---|---|---|
| TBD-001 | Self-Drive minimum age | TBD / Needs Validation | Confirm applicable legal and operational requirements. |
| TBD-002 | Charter package prices | Configurable / TBD | Define actual tariffs. |
| TBD-003 | Charter mileage allowances | Configurable / TBD | Define allowances per applicable package and vehicle. |
| TBD-004 | Excess-kilometer tariffs | Configurable / TBD | Define actual rates. |
| TBD-005 | Charter maximum duration | Configurable / TBD | Define operational limits. |
| TBD-006 | Car rental tariffs | Configurable / TBD | Define vehicle and package tariffs. |
| TBD-007 | Vehicle operational buffer | Resolved by DEC-039 amendment (2026-12-27) | 120 minutes; Admin-configurable, applied before and after the resource service interval. |
| TBD-008 | Driver operational buffer | Resolved by DEC-039 amendment (2026-12-27) | 120 minutes; Admin-configurable, applied before and after the resource service interval. |
| TBD-009 | Baggage limits | Configurable / TBD | Define limits per bus or applicable vehicle. |
| TBD-010 | Driver qualifications | Needs Validation | Validate operational and legal requirements. |
| TBD-011 | Fleet specifications and facilities | Needs Validation | Verify actual fleet information before publication. |
| TBD-012 | Data retention periods | Partially resolved / Needs Validation | Payment evidence: DEC-038 sets a project policy of three years after booking completion, subject to dispute/review holds and legal/privacy validation before production. Retention for customer documents and all other data categories remains TBD and must be decided separately. |
| TBD-013 | Legal terms and customer agreements | Needs Validation | Review consumer protection, privacy, electronic agreements, refunds, accounting, and tax obligations. |

**Rule:** Developers must not invent these values. Where applicable, the implementation should support configuration or clearly mark the value as pending.

---

## 7. Decision Change Management

Any proposed change to an approved decision must follow this process:

1. Identify the existing decision ID.
2. Explain the problem or reason for the proposed change.
3. Describe business, technical, database, security, and operational impacts.
4. Identify all affected documentation.
5. Obtain project-owner approval.
6. Record the new decision or revision.
7. Update the relevant source documents.
8. Verify that implementation and tests follow the revised decision.

A previous approved decision must remain traceable after being superseded.

Do not silently rewrite historical decisions or remove their IDs.

## 8. Decision Record Template

Use the following template when recording a new decision:

### DEC-XXX — Decision Title

- **Category:** Business / Product / Architecture / Database / Security / Financial / Operations
- **Status:** Proposed / Pending / Approved / Superseded / Deferred
- **Date:** YYYY-MM-DD
- **Owner:** Project Owner

**Context:**

Explain the problem or situation requiring a decision.

**Decision:**

Describe the selected solution or rule.

**Rationale:**

Explain why this option was selected.

**Consequences:**

Describe the business and technical impacts.

**Affected Documents:**

List the documents that must be reviewed or updated.

**Related Decisions:**

List related decision IDs.

---

## 9. Final Authority and Consistency Rules

The following document responsibilities must remain distinct:

| Document | Primary Responsibility |
|---|---|
| `CARMADA_BUSINESS_RULES_MASTER_v1.3.3_FINAL.md` | Authoritative business rules baseline. |
| `DECISIONS.md` | Historical and approved project decision register. |
| `PRD.md` | Product scope, features, and acceptance expectations. |
| `REQUIREMENTS.md` | Functional and non-functional requirements. |
| `BUSINESS-FLOW.md` | Business process and workflow definitions. |
| `ARCHITECTURE.md` | Application and technical architecture. |
| `DATABASE.md` | Conceptual database design and data integrity requirements. |

If inconsistencies are discovered:

1. Do not silently choose one conflicting statement.
2. Identify the affected documents and decision IDs.
3. Check the authoritative business rules and latest approved decisions.
4. Request clarification from the project owner when the conflict cannot be resolved from existing approved sources.
5. Record the resolution and update affected documents.

No document in this register independently authorizes database migrations, production deployment, or changes to the approved project scope.

---

## 10. Revision History

| Version | Date | Description |
|---|---|---|
| 3.1 | 2026-12-27 | Approved DEC-049: closed five Public Tracking P0 technical contracts for rolling-window boundaries, cross-throttle ordering/atomicity, session lifecycle, HMAC construction/rotation, and E.164 normalization evaluation; implementation and production gates remain. |
| 3.0 | 2026-12-27 | Approved DEC-048: Render Free + Neon Free as zero-cost initial development/demo hosting target; documented ephemeral storage, no real customer/payment evidence, no paid upgrades/payment method, and pre-deployment proxy/limit checks. |
| 2.9 | 2026-12-27 | Approved DEC-047: secondary network throttle aggregates IPv4 /24 and IPv6 /64, triggers at 30 failures/rolling 15m, and imposes a 15m non-extending cooldown; generic response, separate HMAC namespace, independent from DEC-044, with shared-network impact validation required before production activation. Exact schema and implementation remain gated. |
| 2.8 | 2026-12-27 | Corrected DEC-045/DEC-046 affected-document pointers to the current tracking proposal revisions v1.3/v1.2 and readiness audit v1.5; no decision or implementation scope changed. |
| 2.7 | 2026-12-27 | Approved DEC-046 full canonical client IP identity for the primary composite tracking block (IPv4 /32, IPv6 /128), raw-IP-free HMAC persistence, and separate unresolved network throttle; preserved DEC-045 and all implementation gates. |
| 2.6 | 2026-12-27 | Approved DEC-045: composite privacy-preserving tracking attempt identity, PostgreSQL ledger direction, separate network throttle direction, no success-based reset, opaque booking-scoped tracking session, trusted-proxy identity, versioned HMAC, and fail-closed persistence direction. Technical schema and implementation remain separately gated. |
| 2.5 | 2026-12-27 | Approved DEC-044: public tracking is blocked for seven days after five failed attempts within a rolling fifteen-minute window; block expiry is automatic and attempts during the block do not extend it. Updated the active Business Rules authority to v1.3.5. |
| 2.3 | 2026-12-27 | Approved DEC-043: Charter additional days use elapsed 24-hour blocks; exact boundaries do not add a day and any positive remainder is rounded up. Extra-day mileage allowance and maximum duration remain unresolved. |
| 2.2 | 2026-12-27 | Approved DEC-042 after Project Owner confirmation: safety-first Vehicle maintenance conflict resolution, preservation of existing holds/bookings including pre-confirmation states, explicit Admin resolution, atomic replacement, service-specific customer remedy, and audit requirements. Physical state/audit design and implementation authorization remain separate. |
| 2.0 | 2026-12-27 | Amended DEC-039 after Project Owner confirmation: Vehicle and Driver buffers are each 120 minutes, applied before and after service intervals; prior configuration and conflict semantics retained. |
| 1.9 | 2026-12-26 | Finalized DEC-041 after Project Owner approval of all eight policy points: service-specific booking confirmation, aggregate payment precedence, verification states/history, cancellation and refund retries, trip/check-in transitions, and operational completion outside booking lifecycle. Implementation and migration authorization remain separate. |
| 1.8 | 2026-12-26 | Added proposed DEC-041 status transition matrix for owner review. |
| 1.7 | 2026-12-26 | Approved DEC-040 service-to-tariff route/vehicle scope matrix, including Regular Bus route fare per seat and no seat-class tariff dimension for MVP; tariff component catalogue and monetary/operational values remain unresolved. |
| 1.6 | 2026-12-26 | Added proposed DEC-040 tariff route/vehicle scope matrix for owner review; no schema constraint or pricing dimension was approved at that stage. |
| 1.5 | 2026-12-26 | Added approved DEC-039: independent Vehicle and Driver operational buffer configuration with one shared conflict-check mechanism; numeric durations initially remained TBD. |
| 1.4 | 2026-12-26 | Clarified TBD-012: DEC-038 resolves payment-evidence retention only; retention for customer documents and other data categories remains open. |
| 1.3 | 2026-12-26 | Added approved DEC-038 defining multi-file payment evidence, immutable submission attempts, secure file access, scan gating, audit, and evidence retention. |
| 1.2 | 2026-12-26 | Added approved DEC-037 defining deterministic Largest Remainder payment allocation rounding. |
| 1.1 | 2026-12-26 | Added approved DEC-036 clarifying aggregate booking payment status versus payment-proof verification; active Business Rules reference updated to v1.3.1. |
| 1.0 | 2026-12-26 | Initial consolidated Decision Register based on the Carmada Business Rules v1.3 baseline and established project decisions. |

**End of Document**