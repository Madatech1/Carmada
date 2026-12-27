# CARMADA — Typed Tariff Catalogue Technical Proposal

**Document Type:** Technical design proposal  
**Version:** 1.2  
**Status:** Proposed — requires Project Owner review; not an approved schema baseline  
**Date:** 2026-12-27  
**Authorities:** Business Rules v1.3.4 §§5.1–5.5 and 9.1–9.4; DEC-040; DEC-043; DATABASE.md §9; PHYSICAL_DATABASE_DESIGN.md v1.20

---

## 1. Purpose and boundaries

This proposal resolves the technical representation problem identified in the tariff design: the current tariff row combines a free-form configuration key, a monetary amount, and an optional mileage allowance without a sufficiently explicit discriminator tying each value to its permitted meaning.

The proposal does not set or infer:
- any tariff amount;
- any Charter mileage allowance;
- any excess-kilometre rate;
- any maximum Charter duration;
- any mileage allowance increment for Charter extra days.

This is a technical representation proposal only. It does not authorize migrations, SQL execution, application implementation, or database changes.

## 2. Existing approved business semantics

The approved rules establish:

1. Regular Bus uses a route-scoped fare per seat.
2. Private Bus Charter uses vehicle-scoped 1-, 2-, and 3-day base packages.
3. A Charter longer than three days uses the 3-day package plus the configured extra-day tariff for each additional day.
4. Each applicable Charter package/vehicle configuration has a mileage allowance; excess distance is charged using the configured excess-kilometre tariff.
5. With Driver uses vehicle-scoped 12-hour and 24-hour packages.
6. Self-Drive uses a vehicle-scoped 24-hour tariff.
7. With Driver overtime is 10% of the selected package tariff per billed hour.
8. Self-Drive late return is 10% of the 24-hour tariff per billed hour after the approved one-hour grace period.
9. All money is integer IDR; backend calculation is authoritative; booking price and relevant package facts are snapshotted.
10. DEC-040 requires exactly one of route scope or vehicle scope.

## 3. Recommended typed component catalogue

Use a controlled tariff component discriminator instead of a free-form configuration key.

| Service | Component | Scope | Package discriminator | Monetary amount meaning |
|---|---|---|---|---|
| Regular Bus | route_seat_fare | Route | None | Price per seat |
| Private Bus Charter | charter_package | Vehicle | package_days = 1, 2, or 3 | Price for selected base package |
| Private Bus Charter | charter_extra_day | Vehicle | None | Price per additional day |
| Private Bus Charter | charter_excess_km | Vehicle | None | Price per excess kilometre |
| Car With Driver | with_driver_package | Vehicle | package_hours = 12 or 24 | Price for selected package |
| Car Self-Drive | self_drive_daily | Vehicle | package_hours = 24 | Price per 24-hour period |

The proposed typed columns are:

| Column | Type | Null | Meaning |
|---|---|---:|---|
| service_type | VARCHAR(32) | No | One of the four approved services |
| route_id | BIGINT | Yes | Populated only for Regular Bus |
| vehicle_id | BIGINT | Yes | Populated only for vehicle-scoped services |
| tariff_component | VARCHAR(40) | No | Controlled component catalogue above |
| package_days | SMALLINT | Yes | Charter base package discriminator |
| package_hours | SMALLINT | Yes | Car package discriminator |
| amount | BIGINT | No | Integer IDR amount for the component |
| mileage_allowance_km | BIGINT | Yes | Package mileage allowance, Charter package rows only |
| effective_from | TIMESTAMPTZ | No | Inclusive start of tariff validity |
| effective_until | TIMESTAMPTZ | Yes | Exclusive end; NULL means no scheduled end |

All tariff rows represent money, so amount is always an IDR amount. It must never be overloaded to store a distance, duration, percentage, or arbitrary setting.

## 4. Component/value invariants

The backend and database design should enforce the following combinations:

- Regular Bus: route_id required, vehicle_id NULL, component route_seat_fare, both package discriminators NULL, mileage allowance NULL.
- Charter base package: vehicle_id required, route_id NULL, component charter_package, package_days in 1/2/3, package_hours NULL, mileage allowance required.
- Charter extra day: vehicle_id required, route_id NULL, component charter_extra_day, both package discriminators NULL, mileage allowance NULL.
- Charter excess kilometre: vehicle_id required, route_id NULL, component charter_excess_km, both package discriminators NULL, mileage allowance NULL.
- With Driver: vehicle_id required, route_id NULL, component with_driver_package, package_hours in 12/24, package_days NULL, mileage allowance NULL.
- Self-Drive: vehicle_id required, route_id NULL, component self_drive_daily, package_hours = 24, package_days NULL, mileage allowance NULL.

The component defines the unit basis. A generic amount field remains safe only because the component constrains what that amount means.

## 5. Charter package allowance and booking snapshot

The mileage allowance belongs to the selected Charter base package row for the relevant vehicle. Thus the 1-day, 2-day, and 3-day packages can have independently configured allowances without a free-form key or ambiguous association.

At booking/quotation time, the system must snapshot:
- selected base package duration (1, 2, or 3 days);
- selected package mileage allowance;
- package base amount;
- extra-day component and calculated quantity, when applicable;
- excess-kilometre component and calculated quantity, when applicable;
- each unit amount and subtotal.

The Charter booking detail should store a non-null package-day snapshot and non-null mileage-allowance snapshot. The package allowance must not change when an Admin later edits tariff configuration.

The extra-day and excess-kilometre charges must remain separate price items. Final settlement adds approved actual costs and subtracts payments already received without overwriting the original quotation or payment facts.

## 6. Effective-period integrity

For the same service scope, tariff component, and package discriminator, effective periods must not overlap.

Use half-open intervals: [effective_from, effective_until). Adjacent tariff versions may meet at the same timestamp.

A preferred PostgreSQL enforcement candidate is an exclusion constraint using btree_gist and a timestamp range. Nullable scope/package dimensions require deliberate normalization in the exclusion expression; a plain equality operator over nullable dimensions is not sufficient proof that duplicates cannot overlap. The exact DDL must be reviewed and concurrency-tested before migration work.

The effective period should be the authoritative applicability mechanism. A second is_active flag risks contradictory states. Deactivation should close the effective period unless a separately defined operational enable/disable policy is approved.

## 7. Important policy gaps requiring owner decision

### 7.1 Approved extra-day billing rule (DEC-043)

The Project Owner approved the following rule on 2026-12-27:

- Measure duration as elapsed time from the service start timestamp, not calendar-day boundaries.
- The 3-day base package covers 72 complete elapsed hours. The 1- and 2-day packages remain the applicable shorter-duration packages under DEC-040; this decision does not alter their package-selection rules.
- Exact package boundaries do not create an extra day.
- Any positive duration beyond the 3-day package's exact 72-hour boundary is rounded up to one additional billable day.
- Extra-day quantity is max(0, ceil((T - 72 hours) / 24 hours)), where T is elapsed service duration. Extra-day billing applies only after the 3-day base package, consistent with DEC-040.
- No additional grace period is introduced.

Examples: exactly 72 hours uses the 3-day package with zero extra days; any positive duration beyond 72 hours and up to 96 hours yields one extra day. Exactly 96 hours still yields one extra day; any positive duration beyond 96 hours and up to 120 hours yields two extra days.

The calculation must use exact timestamp/duration arithmetic, not floating-point day calculations. This is approved business policy in DEC-043; it does not approve a database migration or application implementation.

### 7.2 Mileage allowance on extra days

The approved rules associate a mileage allowance with each selected package but do not say whether extra days:
- add a separately configured daily mileage allowance;
- reuse the selected 3-day package allowance without increase; or
- use another rule.

Do not assume a pro-rata or repeated daily allowance. The owner must decide whether this is a business rule and, if so, approve the exact semantics before adding any extra-day allowance field.

### 7.3 Charter maximum duration

Maximum duration is an operational limit, not a tariff component. Its value remains TBD. Its storage location should be designed with operational settings, not encoded in amount or mileage allowance.

## 8. Formula constraints retained from approved rules

Do not create independent Admin-editable overtime or late-return percentages:
- With Driver overtime = 10% of selected package tariff per billed hour.
- Self-Drive late-return fee = 10% of 24-hour tariff per billed hour after one-hour grace.

The application must use exact integer-safe monetary arithmetic and a documented rounding rule for monetary results. No floating-point arithmetic is permitted.

## 9. Review checklist

Before this proposal can be promoted into the physical baseline, review:

1. Whether the component names and package discriminator columns are accepted.
2. Whether the Charter package allowance is stored on each selected base package row.
3. Whether extra days add mileage allowance, and under what exact rule.
4. Whether Charter extra days add mileage allowance and, if approved, the precise increment/configuration rule.
5. Whether effective-period enforcement should use the proposed exclusion-constraint strategy.
6. Whether any existing conceptual/ERD references need adjustment.

Approval of this proposal does not authorize implementation. Migration, SQL, database changes, and application code require separate explicit authorization.

---

**End of Proposal**
