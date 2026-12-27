# CARMADA — Entity Relationship Diagram (ERD)

**Project:** Car & Bus Rental Booking and Management System  
**Project Context:** Javatekno Internship Project 2026  
**Document Type:** Logical Entity Relationship Diagram  
**Version:** 1.4  
**Status:** Final — Logical ERD Baseline  
**Effective Date:** 2026-12-27  
**Database Engine:** PostgreSQL  
**Primary Database Reference:** `DATABASE.md`  
**Business Rules Reference:** `CARMADA_BUSINESS_RULES_MASTER_v1.3.4_FINAL.md`  
**Decision Register:** `DECISIONS.md`  
**Physical Database Design Reference:** `PHYSICAL_DATABASE_DESIGN.md` v1.20
**Next Design Stage:** Implementation-readiness review

---

## 1. Purpose and Document Authority

This document defines the final logical Entity Relationship Diagram (ERD) for the Carmada Commercial-Ready MVP.

The ERD translates the conceptual database baseline into an entity-and-relationship model. It establishes:

- The entities required by the four Carmada services.
- Primary-key and foreign-key relationships.
- Relationship cardinality and optionality.
- Service-specific booking details.
- Scheduled-bus seat inventory and passenger allocation.
- Centralized vehicle and Driver reservations.
- Pricing snapshots and financial transaction records.
- Customer document verification.
- Operational history and audit records.
- Database integrity rules that must be preserved in physical design.

`DATABASE.md` remains the conceptual database baseline and `CARMADA_BUSINESS_RULES_MASTER_v1.3.4_FINAL.md` remains the authoritative business-rule reference. This ERD does not change approved business policies or fill in any business values marked TBD.

**Finalization boundary:** the logical entity model and the representation choices identified in this document are finalized. Exact PostgreSQL data types, column nullability, indexes, exclusion constraints, generated/range expressions, migrations, transaction code, and test implementation belong to the Physical Database Design and implementation stages.

## 2. Scope

The ERD covers all four approved MVP services:

1. Regular Bus Booking.
2. Private Bus Charter.
3. Car Rental With Driver.
4. Car Rental Self-Drive.

It also covers guest customer records, Admin accounts, fleet, Drivers, routes, schedules, reservations, tariffs, payments, refunds, documents, inspections, maintenance, status histories, notifications, and audit trails.

Customer login, Driver login, partner-fleet management, payment gateway integration, automated WhatsApp API, GPS tracking, and other deferred capabilities are not introduced by this ERD.

## 3. Final Logical Modeling Decisions

The following modeling decisions resolve the bounded representation choices left open in the conceptual database baseline.

### 3.1 One booking, exactly one service detail

`bookings` is the parent transaction. Its `service_type` determines exactly one matching detail:

| `bookings.service_type` | Required detail entity |
|---|---|
| `regular_bus` | `bus_booking_details` |
| `private_bus_charter` | `charter_booking_details` |
| `car_with_driver` | `car_rental_details` with `rental_type = with_driver` |
| `car_self_drive` | `car_rental_details` with `rental_type = self_drive` |

A booking must have one and only one matching detail row. It must not have detail rows for other service types.

`charter_booking_details` gives an explicit entity name to the Private Bus Charter detail already required by `DATABASE.md`. It is not a fifth service or a new business feature.

The one-to-one subtype relationship and the matching `service_type` rule must be enforced by a combination of database constraints and transactional backend validation. A simple nullable-FK arrangement alone is not sufficient.

### 3.2 Dedicated seat reservation is the single seat-claim source of truth

The ERD uses `seat_reservations` as the only authoritative lifecycle record for a passenger's claim to a `schedule_seat`.

- `booking_passengers` stores passenger identity-for-the-booking and check-in information.
- `seat_reservations` stores which schedule seat is claimed, by which passenger, and the reservation lifecycle.
- `booking_passengers` does not also store a competing `schedule_seat_id` or seat-reservation status.

This separation preserves the previous allocation when a passenger is rescheduled and allows a new reservation row to be created without erasing history.

The physical design must enforce at most one active seat claim per schedule seat and at most one active seat claim per booking passenger.

### 3.3 Central vehicle and Driver reservation

`resource_reservations` is the only authoritative allocation record for exclusive Vehicle and Driver use.

Every row references:
- Exactly one source: `booking_id` XOR `schedule_id`.
- Exactly one resource: `vehicle_id` XOR `driver_id`.

Regular Bus reserves its Vehicle and Driver at the **schedule level**. Passenger bookings on that departure do not create duplicate Vehicle or Driver reservations.

Private Bus Charter and both car-rental services reserve resources at the **booking level**.

The resource reservation lifecycle is separate from booking, payment, cancellation, vehicle fitness, and trip status.

### 3.4 Actual rental handover and return are operational records

`rental_service_records` records the vehicle and, where applicable, Driver actually used, plus the operational handover/return facts. Planned allocations remain in `resource_reservations`.

This distinction preserves evidence of what actually happened even if an approved operational replacement occurs.

### 3.5 Guest customers are not login identities

`customers` stores customer contact information used for bookings. It is not an authentication table.

Customer records must not be automatically merged solely because names or WhatsApp numbers match. Booking-level customer/contact snapshots preserve the information agreed at booking time.

`users` stores authenticated Admin accounts only.

## 4. Entity Catalogue

The model contains the following logical entities. The two explicitly identified refinements are `charter_booking_details` and `seat_reservations`; the latter resolves the allowed seat-claim representation in the conceptual baseline.

| Domain | Entities |
|---|---|
| Identity & Customer | `users`, `customers` |
| Fleet | `vehicle_categories`, `vehicles`, `vehicle_facilities`, `vehicle_facility_assignments`, `vehicle_seats`, `drivers` |
| Resource Operations | `resource_reservations`, `driver_unavailability_periods`, `vehicle_unavailability_periods`, `vehicle_inspections`, `vehicle_maintenance_records`, `rental_service_records` |
| Routes & Scheduling | `routes`, `schedules`, `schedule_seats`, `schedule_seat_replacement_mappings` |
| Booking | `bookings`, `bus_booking_details`, `charter_booking_details`, `car_rental_details`, `booking_passengers`, `seat_reservations`, `booking_change_requests`, `cancellation_requests` |
| Pricing & Finance | `tariff_configurations`, `booking_price_items`, `payment_submissions`, `payment_submission_files`, `payments`, `payment_allocations`, `refunds`, `refund_transfer_attempts`, `financial_adjustments`, `charter_additional_charges` |
| Documents | `customer_documents`, `document_verification_records`, `booking_documents` |
| History & Communication | `booking_status_histories`, `trip_status_histories`, `audit_logs`, `notification_logs` |

## 5. ERD — Identity, Customer, and Booking Core

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email UK
        string password
        string account_status
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMERS {
        bigint id PK
        string full_name
        string whatsapp_number
        string email
        timestamp created_at
        timestamp updated_at
    }

    BOOKINGS {
        bigint id PK
        bigint customer_id FK
        string booking_code UK
        string service_type
        string booking_status
        string payment_status
        bigint total_amount_snapshot
        string customer_name_snapshot
        string customer_whatsapp_snapshot
        string customer_email_snapshot
        string policy_version
        timestamp policy_accepted_at
        timestamp privacy_consent_at
        timestamp created_at
        timestamp updated_at
    }

    BUS_BOOKING_DETAILS {
        bigint id PK
        bigint booking_id FK
        bigint schedule_id FK
        int passenger_count
    }

    CHARTER_BOOKING_DETAILS {
        bigint id PK
        bigint booking_id FK
        timestamp service_start_at
        timestamp service_end_at
        string origin_snapshot
        string destination_snapshot
        string trip_description_snapshot
        string package_type
        bigint estimated_distance_km
        bigint mileage_allowance_snapshot
    }

    CAR_RENTAL_DETAILS {
        bigint id PK
        bigint booking_id FK
        string rental_type
        timestamp service_start_at
        timestamp service_end_at
        string package_type
    }

    BOOKING_PASSENGERS {
        bigint id PK
        bigint booking_id FK
        string passenger_name
        string check_in_token UK
        string check_in_status
        timestamp checked_in_at
        bigint checked_in_by_user_id FK
        timestamp created_at
    }

    CUSTOMERS ||--o{ BOOKINGS : places
    BOOKINGS ||--o| BUS_BOOKING_DETAILS : has_regular_bus_detail
    BOOKINGS ||--o| CHARTER_BOOKING_DETAILS : has_charter_detail
    BOOKINGS ||--o| CAR_RENTAL_DETAILS : has_car_rental_detail
    BOOKINGS ||--o{ BOOKING_PASSENGERS : contains
    USERS o|--o{ BOOKING_PASSENGERS : checks_in
```

### 5.1 Booking relationship and subtype rules

- One customer record may be associated with multiple bookings, but automatic customer deduplication/merging by name or WhatsApp is prohibited.
- Every booking has exactly one service detail, selected by `service_type`.
- Each detail table has a unique `booking_id`, giving a maximum of one detail row of that type per booking.
- The database must additionally enforce that the one detail row matches the booking's `service_type`.
- `bus_booking_details.schedule_id` is mandatory for Regular Bus.
- Private Bus Charter has no passenger-seat allocation; the customer books the whole bus.
- `car_rental_details.rental_type` distinguishes With Driver from Self-Drive.
- Vehicle and Driver assignment does not belong in the service detail tables; it belongs in `resource_reservations`.
- `total_amount_snapshot` and the customer/policy snapshot fields preserve the agreed booking context. The precise snapshot field set is finalized in physical design in line with the booking and invoice requirements.
- Monetary fields use integer IDR values, never floating-point types.

### 5.2 Check-in

Each Regular Bus passenger has one unique, unpredictable, one-time check-in token. Check-in records the state, timestamp, and Admin actor. A token must not be reusable.

The business rule for check-in opening time and no-show handling remains governed by Business Rules v1.3.4.

## 6. ERD — Fleet, Routes, and Scheduled Bus Inventory

```mermaid
erDiagram
    VEHICLE_CATEGORIES {
        bigint id PK
        string name
        string description
    }

    VEHICLES {
        bigint id PK
        bigint vehicle_category_id FK
        string fleet_code UK
        string registration_number
        string brand
        string model
        int manufacture_year
        int capacity
        string availability_status
        string fitness_status
        string lifecycle_status
        boolean is_published
    }

    VEHICLE_FACILITIES {
        bigint id PK
        string name
        string description
    }

    VEHICLE_FACILITY_ASSIGNMENTS {
        bigint id PK
        bigint vehicle_id FK
        bigint vehicle_facility_id FK
    }

    VEHICLE_SEATS {
        bigint id PK
        bigint vehicle_id FK
        string seat_number
        string seat_class
        boolean is_active
    }

    DRIVERS {
        bigint id PK
        string full_name
        string phone_number
        string eligibility_status
        string lifecycle_status
    }

    ROUTES {
        bigint id PK
        string origin
        string destination
        bigint distance_km
        boolean is_active
    }

    SCHEDULES {
        bigint id PK
        bigint route_id FK
        timestamp departure_at
        timestamp arrival_at
        string schedule_status
    }

    SCHEDULE_SEATS {
        bigint id PK
        bigint schedule_id FK
        bigint vehicle_seat_id FK
        string seat_number_snapshot
        string seat_class_snapshot
        boolean is_active
    }

    SCHEDULE_SEAT_REPLACEMENT_MAPPINGS {
        bigint id PK
        bigint source_schedule_seat_id FK
        bigint replacement_schedule_seat_id FK
        bigint mapped_by_user_id FK
        string mapping_status
        string reason
        timestamp created_at
    }

    VEHICLE_CATEGORIES ||--o{ VEHICLES : classifies
    VEHICLES ||--o{ VEHICLE_FACILITY_ASSIGNMENTS : has
    VEHICLE_FACILITIES ||--o{ VEHICLE_FACILITY_ASSIGNMENTS : assigned_to
    VEHICLES ||--o{ VEHICLE_SEATS : configures
    ROUTES ||--o{ SCHEDULES : defines
    SCHEDULES ||--o{ SCHEDULE_SEATS : offers
    VEHICLE_SEATS ||--o{ SCHEDULE_SEATS : supplies_layout
    SCHEDULE_SEATS ||--o{ SCHEDULE_SEAT_REPLACEMENT_MAPPINGS : source_seat
    SCHEDULE_SEATS ||--o{ SCHEDULE_SEAT_REPLACEMENT_MAPPINGS : replacement_seat
    USERS o|--o{ SCHEDULE_SEAT_REPLACEMENT_MAPPINGS : records
```

### 6.1 Fleet status dimensions

Vehicle dimensions remain separate:

| Dimension | Meaning | Business-rule values |
|---|---|---|
| Availability | Operational scheduling state | `available`, `scheduled`, `in_use`, `maintenance`, `unavailable` |
| Fitness | Safety/operational suitability | `pending_inspection`, `fit`, `fit_with_notes`, `unfit`, `under_review` |
| Lifecycle | Fleet lifecycle | `active`, `inactive`, `retired` |
| Publication | Public catalog visibility | `is_published` flag |

A vehicle's date/time-specific bookability is computed from its resource reservations, conflict buffers, fitness, lifecycle, compatibility, maintenance, and unavailability. A stored `availability_status` alone is not proof that a requested interval is free.

`fleet_code` is unique and must never be reused, including after retirement.

### 6.2 Schedule seat inventory

- `vehicle_seats` represents a vehicle's configured seat layout.
- `schedule_seats` is the seat inventory for one schedule and preserves the seat number/class snapshot.
- A unique `(schedule_id, vehicle_seat_id)` prevents duplicate inventory rows.
- That unique key does **not** prevent two bookings from claiming the same seat. The active-claim guarantee is enforced through `seat_reservations`.
- An inactive/replaced inventory row remains available for historical references but cannot be selected for a new claim.
- A seat must not be resold after the relevant schedule has departed.

### 6.3 Vehicle replacement mappings

When an Admin replaces a vehicle on a Regular Bus schedule, `schedule_seat_replacement_mappings` records the explicit old-seat-to-new-seat mapping.

Mappings must be checked against the replacement vehicle's actual capacity and configuration. Incompatible seats must not be mapped automatically. The replacement and all affected passenger allocations must be committed atomically or not applied.

## 7. ERD — Seat Claims and Central Resource Reservations

```mermaid
erDiagram
    BOOKINGS {
        bigint id PK
        string booking_code UK
        string service_type
    }

    SCHEDULES {
        bigint id PK
        timestamp departure_at
        timestamp arrival_at
    }

    BOOKING_PASSENGERS {
        bigint id PK
        bigint booking_id FK
        string passenger_name
        string check_in_status
    }

    SCHEDULE_SEATS {
        bigint id PK
        bigint schedule_id FK
        bigint vehicle_seat_id FK
        string seat_number_snapshot
    }

    SEAT_RESERVATIONS {
        bigint id PK
        bigint booking_passenger_id FK
        bigint schedule_seat_id FK
        string reservation_status
        timestamp held_at
        timestamp confirmed_at
        timestamp released_at
        timestamp expired_at
    }

    VEHICLES {
        bigint id PK
        string fleet_code UK
    }

    DRIVERS {
        bigint id PK
        string full_name
    }

    RESOURCE_RESERVATIONS {
        bigint id PK
        bigint booking_id FK
        bigint schedule_id FK
        bigint vehicle_id FK
        bigint driver_id FK
        timestamp service_start_at
        timestamp service_end_at
        timestamp conflict_start_at
        timestamp conflict_end_at
        string reservation_status
        timestamp released_at
        timestamp created_at
    }

    BOOKINGS ||--o{ BOOKING_PASSENGERS : has
    BOOKING_PASSENGERS ||--o{ SEAT_RESERVATIONS : has_claim_history
    SCHEDULE_SEATS ||--o{ SEAT_RESERVATIONS : claimed_by

    BOOKINGS o|--o{ RESOURCE_RESERVATIONS : booking_source
    SCHEDULES o|--o{ RESOURCE_RESERVATIONS : schedule_source
    VEHICLES o|--o{ RESOURCE_RESERVATIONS : vehicle_resource
    DRIVERS o|--o{ RESOURCE_RESERVATIONS : driver_resource
```

### 7.1 `seat_reservations` integrity

The only active seat-claim source of truth is `seat_reservations`.

Required guarantees:

1. A reservation belongs to exactly one `booking_passenger`.
2. A reservation claims exactly one `schedule_seat`.
3. A booking passenger may have multiple historical seat-reservation rows, but at most one active claim.
4. A schedule seat may have multiple historical claims, but at most one active claim at a time.
5. A reschedule creates/commits the new claim and releases the old claim atomically.
6. Cancellation/expiry releases a claim only when it becomes effective and the transaction commits.
7. No claim is created for an inactive inventory row or after departure.

Recommended active states for the partial-unique-index predicate are `held` and `confirmed`. Released and expired claims remain historical records but no longer block the seat. Any additional terminal state must be defined consistently in physical design.

### 7.2 `resource_reservations` integrity

Each row represents one resource over one time interval.

**Source XOR:**
- Exactly one of `booking_id` and `schedule_id` is populated.

**Resource XOR:**
- Exactly one of `vehicle_id` and `driver_id` is populated.

**Interval:**
- `service_end_at > service_start_at`.
- `conflict_end_at > conflict_start_at`.
- Conflict intervals use half-open semantics `[start, end)`.
- Conflict intervals incorporate the applicable configurable buffer.

**Active lifecycle:**
- `held` blocks the resource.
- `confirmed` blocks the resource.
- `released` does not block the resource.
- `expired` does not block the resource.

A customer cancellation request or an uncommitted Admin action does not release a resource. The release happens only after the cancellation/expiry is effective and committed.

### 7.3 Resource allocation cardinality

- A Regular Bus schedule may have at most one active Vehicle allocation and at most one active Driver allocation.
- A Regular Bus passenger booking creates seat claims, not another Vehicle/Driver assignment.
- A Private Bus Charter booking reserves the required bus and Driver at booking level.
- A Car Rental With Driver booking reserves one Vehicle and one Driver at booking level.
- A Car Rental Self-Drive booking reserves one Vehicle and no Carmada Driver.
- All Vehicle and Driver conflicts are checked globally across services.
- Vehicle/Driver unavailability and maintenance must participate in the same eligibility/conflict evaluation.

The physical design should use PostgreSQL exclusion constraints for overlapping active time intervals where feasible, plus partial unique indexes for active schedule-level assignments. Transaction locks and backend rechecks remain mandatory.

## 8. ERD — Fleet Readiness and Actual Rental Operations

```mermaid
erDiagram
    VEHICLES {
        bigint id PK
        string fleet_code UK
    }

    DRIVERS {
        bigint id PK
        string full_name
    }

    USERS {
        bigint id PK
        string name
        string email UK
    }

    VEHICLE_INSPECTIONS {
        bigint id PK
        bigint vehicle_id FK
        bigint inspected_by_user_id FK
        string inspection_type
        string result
        text findings
        timestamp inspected_at
    }

    VEHICLE_MAINTENANCE_RECORDS {
        bigint id PK
        bigint vehicle_id FK
        bigint recorded_by_user_id FK
        timestamp planned_start_at
        timestamp planned_end_at
        timestamp actual_start_at
        timestamp actual_end_at
        string maintenance_status
        text description
    }

    VEHICLE_UNAVAILABILITY_PERIODS {
        bigint id PK
        bigint vehicle_id FK
        timestamp start_at
        timestamp end_at
        string reason
    }

    DRIVER_UNAVAILABILITY_PERIODS {
        bigint id PK
        bigint driver_id FK
        timestamp start_at
        timestamp end_at
        string reason
    }

    RENTAL_SERVICE_RECORDS {
        bigint id PK
        bigint booking_id FK
        bigint actual_vehicle_id FK
        bigint actual_driver_id FK
        bigint handover_by_user_id FK
        bigint return_by_user_id FK
        timestamp actual_handover_at
        timestamp actual_return_at
        bigint odometer_start
        bigint odometer_end
        string fuel_start
        string fuel_end
        text handover_condition
        text return_condition
    }

    BOOKINGS {
        bigint id PK
        string booking_code UK
    }

    VEHICLES ||--o{ VEHICLE_INSPECTIONS : inspected
    USERS o|--o{ VEHICLE_INSPECTIONS : performs
    VEHICLES ||--o{ VEHICLE_MAINTENANCE_RECORDS : maintained
    USERS o|--o{ VEHICLE_MAINTENANCE_RECORDS : records
    VEHICLES ||--o{ VEHICLE_UNAVAILABILITY_PERIODS : unavailable
    DRIVERS ||--o{ DRIVER_UNAVAILABILITY_PERIODS : unavailable
    BOOKINGS ||--o{ RENTAL_SERVICE_RECORDS : service_events
    VEHICLES ||--o{ RENTAL_SERVICE_RECORDS : actually_used
    DRIVERS o|--o{ RENTAL_SERVICE_RECORDS : actually_serves
    USERS o|--o{ RENTAL_SERVICE_RECORDS : hands_over
    USERS o|--o{ RENTAL_SERVICE_RECORDS : records_return
```

### 8.1 Inspection and fitness

Inspection records preserve inspection type, findings, result, timestamp, and responsible Admin.

Maintenance, unavailability, fitness, and lifecycle remain distinct facts. A maintenance record must not be replaced by a generic availability flag.

A vehicle returned from rental is not automatically eligible for another booking when its planned service interval ends. Post-use inspection or an explicit Admin fitness decision must be recorded before reallocation.

### 8.2 Rental service records

`rental_service_records` captures actual handover and return events, including the actual vehicle/Driver and operational readings. It does not replace planned resource reservations.

The exact checklist/photo evidence structure may be refined in physical design while preserving the required handover/return facts and private evidence access.

## 9. ERD — Tariffs, Booking Price Snapshots, and Finance

```mermaid
erDiagram
    ROUTES {
        bigint id PK
        string origin
        string destination
    }

    VEHICLES {
        bigint id PK
        string fleet_code UK
    }

    BOOKINGS {
        bigint id PK
        bigint customer_id FK
        string booking_code UK
        string service_type
        string payment_status
    }

    BOOKING_PASSENGERS {
        bigint id PK
        bigint booking_id FK
        string passenger_name
    }

    TARIFF_CONFIGURATIONS {
        bigint id PK
        bigint route_id FK
        bigint vehicle_id FK
        string service_type
        string tariff_type
        string configuration_key
        bigint amount
        bigint mileage_allowance
        timestamp effective_from
        timestamp effective_until
        boolean is_active
    }

    BOOKING_PRICE_ITEMS {
        bigint id PK
        bigint booking_id FK
        bigint tariff_configuration_id FK
        string item_type
        string description
        bigint quantity
        bigint unit_amount_snapshot
        bigint subtotal_amount_snapshot
    }

    PAYMENT_SUBMISSIONS {
        bigint id PK
        bigint booking_id FK
        bigint reviewed_by_user_id FK
        bigint claimed_amount
        string verification_status
        smallint submission_attempt_no
        timestamp submitted_at
        timestamp reviewed_at
    }

    PAYMENT_SUBMISSION_FILES {
        bigint id PK
        bigint payment_submission_id FK
        string original_file_name
        string storage_name UK
        string storage_reference UK
        string mime_type
        bigint file_size_bytes
        string scan_status
        timestamp uploaded_at
        timestamp storage_deleted_at
    }

    PAYMENTS {
        bigint id PK
        bigint booking_id FK
        bigint recorded_by_user_id FK
        bigint amount
        string payment_method
        string transaction_reference
        timestamp received_at
    }

    PAYMENT_ALLOCATIONS {
        bigint id PK
        bigint payment_id FK
        bigint booking_passenger_id FK
        bigint allocated_amount
    }

    REFUNDS {
        bigint id PK
        bigint booking_id FK
        bigint payment_id FK
        bigint approved_by_user_id FK
        bigint amount
        string refund_status
        timestamp approved_at
        timestamp executed_at
    }

    REFUND_TRANSFER_ATTEMPTS {
        bigint id PK
        bigint refund_id FK
        int attempt_no
        string attempt_status
        string transaction_reference
        string idempotency_key UK
        text failure_reason
        text evidence_storage_reference
        timestamp started_at
        timestamp completed_at
    }

    FINANCIAL_ADJUSTMENTS {
        bigint id PK
        bigint booking_id FK
        bigint admin_user_id FK
        string adjustment_type
        bigint amount
        text reason
        timestamp created_at
    }

    CHARTER_ADDITIONAL_CHARGES {
        bigint id PK
        bigint booking_id FK
        bigint recorded_by_user_id FK
        bigint amount
        string charge_description
        string approval_status
        timestamp customer_approved_at
    }

    ROUTES o|--o{ TARIFF_CONFIGURATIONS : route_tariffs
    VEHICLES o|--o{ TARIFF_CONFIGURATIONS : vehicle_tariffs
    BOOKINGS ||--o{ BOOKING_PRICE_ITEMS : snapshots
    TARIFF_CONFIGURATIONS o|--o{ BOOKING_PRICE_ITEMS : tariff_source
    BOOKINGS ||--o{ PAYMENT_SUBMISSIONS : receives_proof
    USERS o|--o{ PAYMENT_SUBMISSIONS : reviews
    PAYMENT_SUBMISSIONS ||--o{ PAYMENT_SUBMISSION_FILES : evidence_files
    BOOKINGS ||--o{ PAYMENTS : receives_funds
    USERS o|--o{ PAYMENTS : records
    PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : allocated
    BOOKING_PASSENGERS o|--o{ PAYMENT_ALLOCATIONS : passenger_portion
    BOOKINGS ||--o{ REFUNDS : refund_records
    PAYMENTS ||--o{ REFUNDS : returned_from
    USERS o|--o{ REFUNDS : approves
    REFUNDS ||--o{ REFUND_TRANSFER_ATTEMPTS : transfer_attempt_history
    BOOKINGS ||--o{ FINANCIAL_ADJUSTMENTS : adjusted
    USERS o|--o{ FINANCIAL_ADJUSTMENTS : records
    BOOKINGS ||--o{ CHARTER_ADDITIONAL_CHARGES : additional_costs
    USERS o|--o{ CHARTER_ADDITIONAL_CHARGES : records
```

### 9.1 Tariffs and price snapshots

`tariff_configurations` supports the approved tariff families:

- Regular Bus route/seat fares.
- Private Bus Charter 1/2/3-day packages, extra-day rate, mileage cap, excess-kilometre rate, and maximum duration.
- Car Rental With Driver 12/24-hour packages and overtime rate.
- Car Rental Self-Drive 24-hour tariff and late-return rate.

`route_id` and `vehicle_id` are optional scope references and must be populated only where relevant to the tariff type. The allowed combinations must be enforced in physical design.

`booking_price_items` is the authoritative itemized record of immutable booking-time price components. `bookings.total_amount_snapshot` must reconcile to the applicable itemized total. Later tariff changes must not rewrite historical price items. Non-price package/operational terms such as mileage allowance, route/destination, and agreed service interval are snapshotted in the relevant service detail where they affect the agreement.

Unapproved tariff values remain configurable/TBD. This ERD does not assign prices or mileage caps.

### 9.2 Payment submission vs actual funds received

| Entity | Responsibility |
|---|---|
| `payment_submissions` | Customer-submitted proof/evidence, claimed amount, submission time, and verification lifecycle. |
| `payments` | Actual funds received and recorded by Carmada. |
| `payment_allocations` | Distribution of a received payment to a booking/passenger portion. |
| `refunds` | Refund obligation, approval, and aggregate execution lifecycle. |
| `refund_transfer_attempts` | Independently traceable manual transfer attempts, failures, and retries for each refund. |
| `financial_adjustments` | Traceable financial corrections without overwriting original transactions. |
| `charter_additional_charges` | Charter-specific actual/additional costs and explicit customer approval where required. |

A payment proof submission is not a payment receipt. Only an actual received-funds record belongs in `payments`. Each `payment_submissions` row represents one verification attempt; a permitted resubmission creates a new row and preserves the prior attempt. One submission may have up to two immutable evidence files in `payment_submission_files`, each limited to 5 MB and JPEG, PNG, or PDF. Evidence is privately stored, content-validated server-side, and unavailable to Admin until its scan state is explicitly `passed`. Access is restricted to the customer’s own booking and authorized Admin users; Admin view/download and relevant security/retention events are audited. Payment evidence content is retained for three years after booking completion, subject to active dispute/review holds and legal/privacy validation. These details implement DEC-038.

### 9.3 Payment allocations

- Every allocation references one actual `payment`.
- A payment belongs to one booking.
- An allocation may optionally reference a `booking_passenger` when passenger/seat-level allocation is needed.
- If passenger-level allocation is used, the passenger must belong to the same booking as the payment.
- Total allocations must not exceed the underlying received payment.
- Partial Regular Bus seat cancellation uses allocations to identify the cancelled portion.
- Allocation rounding/remainder distribution must be deterministic and documented in physical design.

### 9.4 Refunds and adjustments

Refund approval and actual execution are separate events. Each transfer attempt is a separate `refund_transfer_attempts` row; failed attempts remain in history and an authorized retry creates a new row with a new idempotency key. A refund is complete only when an attempt's actual transfer has been verified and its evidence is recorded. DEC-041 does not set a maximum retry count.

If a refund is attributable to multiple received payment transactions, create traceable refund records against the relevant payment transactions or define a dedicated refund-allocation structure during physical design. Do not conceal the source of returned funds.

Confirmed financial records must not be permanently deleted. Corrections are represented by `financial_adjustments` with actor, reason, amount/direction, and timestamp.

### 9.5 Charter additional charges

`charter_additional_charges` applies only to Private Bus Charter. Unexpected additional costs require explicit customer approval regardless of amount. Silence is not consent.

Do not generalize this rule to Regular Bus, Car Rental With Driver, or Self-Drive without a separately approved business rule.

## 10. ERD — Customer Documents and Verification

```mermaid
erDiagram
    CUSTOMERS {
        bigint id PK
        string full_name
        string whatsapp_number
    }

    BOOKINGS {
        bigint id PK
        bigint customer_id FK
        string booking_code UK
    }

    USERS {
        bigint id PK
        string name
        string email UK
    }

    CUSTOMER_DOCUMENTS {
        bigint id PK
        bigint customer_id FK
        string document_type
        string storage_reference
        string original_filename
        string mime_type
        bigint file_size
        string document_status
        timestamp uploaded_at
    }

    DOCUMENT_VERIFICATION_RECORDS {
        bigint id PK
        bigint customer_document_id FK
        bigint verified_by_user_id FK
        string verification_result
        text rejection_reason
        timestamp verified_at
    }

    BOOKING_DOCUMENTS {
        bigint id PK
        bigint booking_id FK
        bigint customer_document_id FK
        string document_purpose
        timestamp linked_at
    }

    CUSTOMERS ||--o{ CUSTOMER_DOCUMENTS : owns
    CUSTOMER_DOCUMENTS ||--o{ DOCUMENT_VERIFICATION_RECORDS : verification_history
    USERS o|--o{ DOCUMENT_VERIFICATION_RECORDS : reviews
    BOOKINGS ||--o{ BOOKING_DOCUMENTS : requires_or_references
    CUSTOMER_DOCUMENTS ||--o{ BOOKING_DOCUMENTS : linked_document
```

### 10.1 Document rules

- Documents are private and accessible only through authorized Admin workflows.
- Each upload/document version is preserved as a record; verification decisions are preserved in `document_verification_records`.
- `booking_documents` associates the relevant document/version with a booking.
- Self-Drive identity and active SIM A verification are separate from payment verification.
- Vehicle handover is blocked until required documents are approved and the booking is fully paid.
- Upload types and size follow Business Rules v1.3.4: JPG/JPEG/PNG/PDF, maximum 5 MB per file.
- Physical paths, filenames, and storage references must not be exposed through public booking tracking.
- Retention periods remain TBD and subject to legal validation.

## 11. ERD — Changes, Cancellations, Status History, Audit, and Notifications

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email UK
    }

    BOOKINGS {
        bigint id PK
        string booking_code UK
        string booking_status
    }

    BOOKING_CHANGE_REQUESTS {
        bigint id PK
        bigint booking_id FK
        bigint reviewed_by_user_id FK
        string request_type
        string request_status
        json old_data
        json proposed_data
        bigint additional_amount
        timestamp submitted_at
        timestamp decided_at
        timestamp applied_at
    }

    CANCELLATION_REQUESTS {
        bigint id PK
        bigint booking_id FK
        bigint reviewed_by_user_id FK
        string cancellation_status
        string cancellation_reason
        bigint refundable_amount
        timestamp requested_at
        timestamp decided_at
        timestamp effective_at
        timestamp resources_released_at
    }

    BOOKING_STATUS_HISTORIES {
        bigint id PK
        bigint booking_id FK
        bigint changed_by_user_id FK
        string previous_status
        string new_status
        text reason
        timestamp created_at
    }

    TRIP_STATUS_HISTORIES {
        bigint id PK
        bigint booking_id FK
        bigint changed_by_user_id FK
        string previous_status
        string new_status
        text notes
        timestamp created_at
    }

    AUDIT_LOGS {
        bigint id PK
        bigint admin_user_id FK
        string action
        string entity_type
        bigint entity_id
        json before_data
        json after_data
        timestamp created_at
    }

    NOTIFICATION_LOGS {
        bigint id PK
        bigint booking_id FK
        bigint handled_by_user_id FK
        string channel
        string recipient_snapshot
        string attempt_status
        timestamp attempted_at
    }

    BOOKINGS ||--o{ BOOKING_CHANGE_REQUESTS : change_requests
    BOOKINGS ||--o{ CANCELLATION_REQUESTS : cancellation_requests
    USERS o|--o{ BOOKING_CHANGE_REQUESTS : reviews
    USERS o|--o{ CANCELLATION_REQUESTS : reviews
    BOOKINGS ||--o{ BOOKING_STATUS_HISTORIES : status_history
    BOOKINGS ||--o{ TRIP_STATUS_HISTORIES : trip_history
    USERS o|--o{ BOOKING_STATUS_HISTORIES : changes
    USERS o|--o{ TRIP_STATUS_HISTORIES : changes
    USERS o|--o{ AUDIT_LOGS : performs
    BOOKINGS o|--o{ NOTIFICATION_LOGS : related_to
    USERS o|--o{ NOTIFICATION_LOGS : handles
```

### 11.1 Booking change requests

Change requests preserve the original terms, proposed terms, decision, any price difference, relevant deadline, and application timestamp.

The original booking remains effective until the requested change has been successfully committed. The approved detailed P0-02 workflow applies to pre-service Car Rental With Driver; it must not be generalized to the other services.

### 11.2 Cancellation lifecycle

Cancellation records distinguish:

1. Request submission.
2. Admin decision.
3. Cancellation becoming effective.
4. Seat/resource release committed.
5. Refund obligation/approval.
6. Actual refund execution.

Approval alone does not release a seat, Vehicle, or Driver. Effective cancellation and resource release must commit consistently in a transaction or a recoverable, idempotent workflow.

### 11.3 Status and audit history

Booking, payment, payment-submission verification, cancellation, refund, trip, seat claim, resource reservation, document verification, passenger check-in, vehicle availability, vehicle fitness, and vehicle lifecycle are separate status dimensions.

`audit_logs.entity_type` and `entity_id` form an intentional polymorphic audit target because audit records may refer to different entity types. This does not replace ordinary foreign keys on the operational tables. The actor reference remains a normal FK to `users` where an Admin actor exists; system-generated events must be distinguishable from Admin actions.

History and audit records are append-oriented. Correct historical facts by adding a traceable event/adjustment, not by silently rewriting or deleting the original event.

### 11.4 Notification records

`notification_logs` records a notification attempt and its outcome. Opening WhatsApp or another messaging application is not proof of delivery. The status must distinguish manual assistance/attempt from confirmed delivery where a reliable confirmation exists.

## 12. Relationship and Cardinality Register

| Parent | Child | Cardinality | Rule |
|---|---|---|---|
| `customers` | `bookings` | 1:N | A customer record can be associated with multiple bookings; do not auto-merge records by name/WhatsApp. |
| `bookings` | `bus_booking_details` | 1:0..1 | Required only for `regular_bus`; exactly one matching detail overall. |
| `bookings` | `charter_booking_details` | 1:0..1 | Required only for `private_bus_charter`; exactly one matching detail overall. |
| `bookings` | `car_rental_details` | 1:0..1 | Required only for either car rental service; exactly one matching detail overall. |
| `bookings` | `booking_passengers` | 1:N | Used for Regular Bus passengers. |
| `booking_passengers` | `seat_reservations` | 1:N | Preserves seat-claim history; at most one active claim per passenger. |
| `schedule_seats` | `seat_reservations` | 1:N | Preserves claims over time; at most one active claim per seat. |
| `routes` | `schedules` | 1:N | A schedule belongs to one route. |
| `schedules` | `schedule_seats` | 1:N | A schedule has its own seat inventory. |
| `vehicles` | `vehicle_seats` | 1:N | A vehicle has configured seats. |
| `vehicles` | `vehicle_facility_assignments` | 1:N | Vehicle/facility many-to-many junction. |
| `vehicle_facilities` | `vehicle_facility_assignments` | 1:N | Facility may be assigned to multiple vehicles. |
| `bookings` | `resource_reservations` | 1:N | Booking-level Vehicle/Driver allocations. |
| `schedules` | `resource_reservations` | 1:N | Schedule-level Regular Bus Vehicle/Driver allocations. |
| `vehicles` | `resource_reservations` | 1:N | Historical Vehicle reservations. |
| `drivers` | `resource_reservations` | 1:N | Historical Driver reservations. |
| `bookings` | `booking_price_items` | 1:N | Immutable itemized price snapshots. |
| `bookings` | `payment_submissions` | 1:N | Proof submission attempts. |
| `payment_submissions` | `payment_submission_files` | 1:0..2 | Immutable private evidence files for one attempt; each file has independent validation, scan, and retention state. |
| `bookings` | `payments` | 1:N | Actual received-funds transactions. |
| `payments` | `payment_allocations` | 1:N | Distribution of a received payment. |
| `payments` | `refunds` | 1:N | Refunds traced to the received payment. |
| `bookings` | `financial_adjustments` | 1:N | Traceable financial correction records. |
| `bookings` | `charter_additional_charges` | 1:N | Charter-only additional charges. |
| `customers` | `customer_documents` | 1:N | Private customer-provided documents. |
| `customer_documents` | `document_verification_records` | 1:N | Verification history. |
| `bookings` | `booking_documents` | 1:N | Documents associated with a booking. |
| `bookings` | `booking_change_requests` | 1:N | Booking change request history. |
| `bookings` | `cancellation_requests` | 1:N | Cancellation request history. |
| `bookings` | `booking_status_histories` | 1:N | Booking lifecycle history. |
| `bookings` | `trip_status_histories` | 1:N | Trip/service lifecycle history. |

## 13. Required Integrity Constraints

The physical PostgreSQL schema must implement these logical invariants.

### 13.1 Identity and master data

- Primary key on every entity.
- Unique `bookings.booking_code`; booking records are not permanently deleted, so codes are never reused.
- Unique `vehicles.fleet_code`; fleet codes are never reused after retirement.
- Unique `booking_passengers.check_in_token`.
- Unique `users.email` where Admin authentication requires it.
- Unique `(vehicle_id, seat_number)` for vehicle seat configuration.
- Unique `(schedule_id, vehicle_seat_id)` for schedule seat inventory.
- Do not impose uniqueness on customer name or WhatsApp solely to merge guest customers.

### 13.2 Booking subtype integrity

- Each booking must have exactly one detail row.
- The detail table must match `bookings.service_type`.
- `car_rental_details.rental_type` must match `car_with_driver` or `car_self_drive`.
- Service intervals must satisfy `end > start`.
- Any denormalized service/customer/price snapshot must be written consistently and treated as historical data.

### 13.3 Seat integrity

- One active `seat_reservations` row per `schedule_seat_id`.
- One active `seat_reservations` row per `booking_passenger_id`.
- Active-only uniqueness should use partial unique indexes or an equivalent database-enforced strategy.
- New claims must be created within a transaction after locking/rechecking relevant inventory.
- Seat swap/reschedule must commit all old/new allocation changes atomically.
- Do not resell after departure.

### 13.4 Resource integrity

- `resource_reservations` must have exactly one source FK (`booking_id` XOR `schedule_id`).
- It must have exactly one resource FK (`vehicle_id` XOR `driver_id`).
- Enforce valid service and conflict intervals.
- Held and confirmed reservations block resources.
- Released and expired reservations do not block resources.
- Enforce at most one active Vehicle and one active Driver assignment per Regular Bus schedule.
- Prevent overlapping active intervals for the same Vehicle or Driver, including configured buffers.
- Vehicle/Driver conflicts are global across services.

### 13.5 Financial integrity

- All monetary values use integer IDR (`BIGINT`).
- No floating-point financial arithmetic.
- Payment submissions are not actual payments.
- Allocation totals must not exceed the underlying received payment.
- If an allocation references a passenger, that passenger must belong to the same booking as the payment.
- A refund's `booking_id` must match the booking referenced by its `payment_id`; enforce this with a composite FK/unique key or equivalent transactional constraint.
- Actual payment references should be unique when present and meaningful; optional references require a partial unique index.
- Retryable financial operations require idempotency protection.
- Refund approval and refund execution must remain distinguishable.
- Confirmed financial transactions must not be hard-deleted.
- Financial adjustments must carry a reason, actor, timestamp, and direction/amount.

### 13.6 Document and audit integrity

- Private document/evidence storage; validate file type, actual content, and size server-side.
- Payment evidence: maximum two files per submission, maximum 5 MB each, JPEG/PNG/PDF; enforce the cap under a transaction/parent-row lock.
- Submitted payment evidence and its metadata are immutable; a permitted resubmission creates a new attempt row.
- Payment evidence content remains private and is available to Admin only after scan status is explicitly `passed`; unknown/pending/failed states are denied.
- Customer evidence access is limited to the customer’s own booking; Admin view/download requires authorization and is audited.
- Payment evidence content retention is three years after booking completion, subject to dispute/review hold; retain payment/file metadata and audit after content deletion. Validate legal/privacy basis before production.
- Never expose private storage paths in public tracking.
- Verification history must identify the reviewing Admin.
- Audit/history records should be append-oriented.
- System-generated actions must be distinguishable from Admin-performed actions.
- Historical records must survive retirement of referenced master data.

## 14. Delete and Update Behavior

| Relationship | Recommended behavior | Reason |
|---|---|---|
| Customer → Booking | `RESTRICT` | Preserve booking identity and history. |
| Booking → Service detail | `RESTRICT` | Preserve the service terms for the transaction. |
| Booking → Passenger | `RESTRICT` | Preserve passenger and seat history. |
| Passenger → Seat reservation | `RESTRICT` | Preserve allocation history. |
| Schedule → Schedule seats | `RESTRICT` | Preserve inventory and claim history. |
| Schedule seat → Seat reservations | `RESTRICT` | Preserve claim history. |
| Vehicle → Vehicle seats | `RESTRICT` when historically referenced | Preserve configuration history. |
| Vehicle/Driver → Resource reservations | `RESTRICT` | Preserve allocation evidence. |
| Booking/Payment → Financial records | `RESTRICT` | Preserve financial traceability. |
| Customer → Customer documents | `RESTRICT` | Preserve verification/audit history subject to retention policy. |
| Admin → Audit records | Preserve actor snapshot or restrict deletion | Preserve accountability. |
| Master data → Historical operational records | Retire/archive; do not hard-delete | Preserve historical facts. |

Use soft retirement/status changes for master data where appropriate. Cascading deletes must not erase booking, financial, document-verification, resource, or audit history.

## 15. Physical Database Design Requirements

The following implementation details are mandatory topics for the next stage; their exact SQL definitions are not part of this logical ERD.

| Area | Required physical-design work |
|---|---|
| Keys and types | Define PostgreSQL identity keys, exact column types, precision, and nullability. |
| Booking subtype | Implement exactly-one-matching-detail enforcement. |
| Seat claims | Implement partial unique indexes for active seat and passenger claims. |
| Resource conflicts | Define timestamp range expressions and exclusion constraints, preferably with PostgreSQL range types and `btree_gist` where available. |
| Schedule allocation | Implement partial uniqueness for one active Vehicle and one active Driver per schedule. |
| Source/resource XOR | Define database `CHECK` constraints for the two mutually exclusive FK pairs. |
| Money | Define BIGINT amount columns and consistent non-negative/direction constraints. |
| Allocations | Enforce payment allocation sums and same-booking passenger allocation in transactional logic or suitable constraints. |
| Idempotency | Define keys and unique scopes for retry-safe booking/payment/refund/cancellation operations. |
| Transactions | Define lock order and transaction boundaries for booking, seat/resource allocation, cancellation, reschedule, payment, refund, and replacement. |
| Indexes | Index booking code, schedule/departure lookup, active seat claims, resource conflict queries, payment/document verification queues, and justified Admin queries. |
| Time | Store timestamps in UTC; display in `Asia/Jakarta` (WIB); use server time for deadlines. |
| Private files | Define private disk/storage configuration and authorized download route. |
| Statuses | Define allowed values and transition guards for each independent lifecycle. |
| Tests | Include concurrency, duplicate retry, rollback, timeout, cancellation, reschedule, refund, and post-use inspection tests. |

Do not rely only on Laravel validation or frontend checks for invariants that must survive concurrent requests. Database constraints, transactions, row locks, and idempotency safeguards are required.

## 16. Explicitly Unresolved Values

The ERD does not decide the following business/policy values:

- Self-Drive minimum age and legal eligibility.
- Operational Vehicle/Driver buffer durations.
- Charter package prices, mileage allowances, excess-kilometre tariffs, and maximum duration.
- Car rental tariffs.
- Baggage limits.
- Driver qualification details.
- Retention periods for customer documents and data categories other than payment evidence remain TBD and subject to legal validation. Payment evidence specifically follows DEC-038’s three-year-after-booking-completion project policy, with dispute/review holds and production legal/privacy validation.
- CAPTCHA/provider and deployment/hosting decisions.
- Exact public tracking verification implementation under D-014.

The following are physical implementation choices, not missing business rules:

- Exact PostgreSQL exclusion/partial unique index definitions.
- Exact transaction lock order and recovery/state-machine implementation.
- Exact payment allocation rounding/remainder distribution.
- Payment evidence storage structure, file limits, and immutable resubmission history are resolved by DEC-038 and specified in `PHYSICAL_DATABASE_DESIGN.md`; implementation details and tests remain required.
- Exact schema enforcement mechanism for booking subtype exclusivity.
- Exact range type/index strategy in the deployment PostgreSQL environment.

No developer or AI agent may invent an unresolved policy value. A change to approved business policy requires a documented decision and project-owner approval.

## 17. Traceability to Source Documents

| ERD area | Primary source |
|---|---|
| Four services and one-service-per-booking rule | `DATABASE.md` §1–3; Business Rules v1.3.4 §2 |
| Guest customer and Admin identity | `DATABASE.md` §1–3; Business Rules v1.3.4 §3–4 |
| Vehicle/Driver/facility/seat model | `DATABASE.md` §4; Business Rules v1.3.4 §12 |
| Central resource reservations | `DATABASE.md` §5; Business Rules v1.3.4 §12 and §15 |
| Regular Bus seat claims and reschedule | `DATABASE.md` §6; Business Rules v1.3.4 §8 |
| Rental intervals, inspection, and readiness | `DATABASE.md` §7–8; Business Rules v1.3.4 §10–12 |
| Tariffs, snapshots, payments, allocations, refunds | `DATABASE.md` §9; Business Rules v1.3.4 §5–7 |
| Customer documents and verification | `DATABASE.md` §10; Business Rules v1.3.4 §11 and §16 |
| Booking code and tracking | `DATABASE.md` §11; Business Rules v1.3.4 §3 |
| Status dimensions and lifecycle boundaries | `DATABASE.md` §12; Business Rules v1.3.4 §14 |
| Audit, history, notification attempts | `DATABASE.md` §13; Business Rules v1.3.4 §13–16 |
| Constraints, transactions, concurrency, idempotency | `DATABASE.md` §14–16; Business Rules v1.3.4 §15 |
| Pending business values | `DATABASE.md` §17; Business Rules v1.3.4 §17 and §24 |

## 18. Finalization and Change Control

This document is the **Final Logical ERD Baseline v1.3** for Carmada MVP.

It is ready to serve as the input to Physical Database Design. It is not a claim that PostgreSQL migrations, constraints, transactions, or concurrency tests have already been implemented or executed.

Any substantive change must identify:

1. The entity, relationship, constraint, or business rule affected.
2. The reason for the change.
3. Business and technical consequences.
4. Data migration and historical-record implications.
5. Required tests.
6. Affected documentation (`DATABASE.md`, `DECISIONS.md`, Business Rules, Architecture, PRD, and Requirements as applicable).

If a change modifies an approved business rule, it must be approved and recorded in the Decision Register before implementation.

## Revision History

| Version | Date | Description |
|---|---|---|
| 1.4 | 2026-12-27 | Synchronized the active Business Rules authority to v1.3.4 and the downstream Physical Database Design reference to v1.20; incorporated DEC-043 traceability without changing the logical entity model. |
| 1.3 | 2026-12-27 | Synchronized all authoritative Business Rules references to v1.3.3 and updated the downstream Physical Database Design reference to v1.17; no logical entity or business policy changed. |
| 1.2 | 2026-12-27 | Added the logical `refund_transfer_attempts` entity and its one-to-many relationship to `refunds`, reflecting DEC-041's independently traceable transfer failure/retry requirement. |
| 1.1 | 2026-12-26 | Aligned payment evidence entities, cardinality, integrity rules, retention scope, and source references with approved DEC-038; updated active Business Rules reference. |
| 1.0 | 2026-12-26 | Initial logical ERD baseline. |

**Physical Database Design:** `PHYSICAL_DATABASE_DESIGN.md` v1.20.

**End of Document**
