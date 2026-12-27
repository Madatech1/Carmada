# CARMADA — Business Rules Master v1.3.5 FINAL

**Project:** Car & Bus Rental Booking and Management System  
**Context:** Javatekno Internship Project 2026 — Commercial-Ready MVP  
**Document type:** Final consolidated business rules baseline  
**Status:** v1.3.5 FINAL — approved DEC-036, DEC-039, DEC-042, DEC-043, and DEC-044 clarifications  
**Stack:** Laravel (PHP), Blade, Tailwind CSS, JavaScript, PostgreSQL  
**Business model:** Single Operator; all MVP fleet units are simulated as Carmada-owned assets  
**Services:** Regular Bus Booking; Private Bus Charter; Car Rental With Driver; Car Rental Self-Drive  
**Positioning:** Premium fleet, transparent pricing, simple processes, accurate data, and clear policies  

> **Revision rule:** This file preserves the approved v1.3.3 baseline and incorporates the Project Owner-approved Charter extra-day billing clarification under DEC-043 and the public-tracking temporary-block duration under DEC-044. The archived v1.3, v1.3.1, v1.3.3, and v1.3.4 files remain unchanged. No other approved business rule is reopened or silently changed.

## Revision history

| Version | Date | Description |
|---|---|---|
| 1.3.5 | 2026-12-27 | Approved DEC-044 public tracking lockout: five failures in a rolling 15-minute window trigger a 7-day block; expiry is automatic and active-block attempts do not extend it. |
| 1.3.4 | 2026-12-27 | Incorporated approved DEC-043 Charter extra-day billing: elapsed-time calculation beyond 72 hours, exact-boundary behavior, and upward rounding by 24-hour blocks; extra-day mileage allowance and maximum duration remain unresolved. |
| 1.3.3 | 2026-12-27 | Added approved DEC-042 Vehicle maintenance-conflict policy: safety-first handling, preservation and explicit Admin resolution of existing holds/bookings, atomic replacement, service-specific remedies, and audit requirements; preserved DEC-039 120-minute buffers. |
| 1.3.1 | 2026-12-26 | Clarified that `rejected` is a payment-proof verification result, not an aggregate booking payment status; approved as DEC-036. All other v1.3 business policies remain unchanged. |
| 1.3 | 2026-12-26 | Archived consolidated business-rules baseline. |

## 1. Purpose, authority, and status conventions

This document is the consolidated business-rule reference for the Carmada MVP and the source for the PRD, customer/admin workflows, use cases, architecture, database design, validation, and tests.

### 1.1 Decision status

- **Approved:** Agreed business rule; implementation must follow it.
- **Configurable:** The rule is approved, but the operational value is configurable by Admin.
- **TBD:** A value or detail has not yet been decided. Do not invent a production value.
- **Needs Validation:** Requires legal/regulatory or stakeholder validation before public operation.
- **Deferred:** Explicitly outside the MVP; may be considered in a later development phase.

Approved decisions are not to be changed implicitly. Any change must be entered in the Decision Log and reflected in the PRD and relevant technical artifacts.

### 1.2 Terminology

- **Admin:** Internal Carmada user with access to the Admin Dashboard. MVP has one `admin` role; multiple Admin accounts are allowed.
- **Customer:** Person making a booking; all customer journeys are guest-based.
- **Booking:** A customer transaction for one of the four services.
- **Booking code:** Unique public reference in format `CRD-YYYYMMDD-NNNN`; never reused.
- **DP:** Down payment of at least 50% of the booking total. A customer may pay more than the minimum.
- **Full payment:** Payment of 100% of the currently due amount.
- **Resource:** Vehicle, Driver, seat, or another allocatable operational resource.
- **Snapshot:** Stored copy of the relevant price, service, passenger, vehicle, and booking details as applicable at the time of the transaction.
- **No-show:** Customer/passenger does not appear by the applicable service departure/handover rule.
- **WIB:** Asia/Jakarta local display time.

## 2. MVP business model and scope

1. Carmada is a **single-operator** service. Admin controls bookings, fleet, schedules, pricing, operational assignment, payment verification, and service status.
2. The MVP contains four services: Regular Bus Booking, Private Bus Charter, Car Rental With Driver, and Car Rental Self-Drive.
3. All MVP vehicles are treated as Carmada-owned for system simulation. Partner/third-party fleet operation is deferred.
4. Customers book as guests; no customer account or login is required.
5. There is one Admin role for MVP. Multiple Admin accounts may exist; advanced role-based access control is deferred.
6. Payment is manual: bank transfer or cash. No payment gateway, automatic bank reconciliation, or automatic QRIS confirmation.
7. No live GPS tracking, automatic dispatch, or map-routing API is required in MVP.
8. No automated WhatsApp API, SMS, or push notification is required. WhatsApp support is assisted/manual: the system may open a prefilled message, but opening it is not proof that a message was sent.

## 3. Customer journey, identity, and privacy

### 3.1 Guest booking and customer data

- Customer does not create an account or log in.
- Collect only data required for the selected service, booking, payment, communication, and verification.
- Customer name and WhatsApp number are required booking contact fields. Email is optional unless a later approved service requirement says otherwise.
- **NIK is not a general mandatory field for every customer or Regular Bus passenger.** Collect identity documents only where the Self-Drive verification rules require them.
- For Regular Bus, each passenger's full name is required. NIK/passenger identity number is not required for the MVP. Each child or baby occupies and pays for one full seat.
- Customer-entered booking details may be reviewed/edited before the booking is created. After creation, booking data is locked from direct customer editing.
- After confirmation, one formal request to correct personal/passenger data may be submitted and reviewed by Admin. This does not grant a right to directly change schedule, seat, vehicle, or other operational booking terms.
- Do not merge customer records merely because names or WhatsApp numbers match. There is no customer account identity in MVP.

### 3.2 Booking code and public tracking

- Booking code format: `CRD-YYYYMMDD-NNNN`; unique and never reused.
- Booking records are not permanently deleted when cancelled or expired.
- Public tracking requires booking code plus WhatsApp verification. No OTP/SMS/WhatsApp API is used in MVP.
- Maximum 5 failed attempts within a rolling 15-minute window; on reaching the threshold, block further verification attempts for 7 days (168 hours) from block creation. The block expires automatically. Attempts during an active block do not extend or reset it. (DEC-044, approved 2026-12-27.)
- Use generic error messages that do not reveal whether the booking code, WhatsApp value, or active rate limit caused verification failure. Do not log raw booking codes, WhatsApp values, verification credentials, or tracking bearer tokens.
- Public tracking may show service type, booking status, general payment status, schedule/trip or rental summary, operational progress, and general refund status.
- Public tracking must not expose NIK, full WhatsApp/email, identity documents, payment proof files, detailed passenger personal data, or other sensitive records.

### 3.3 Customer policy and help content

- Before booking submission, the customer must be able to review and agree to applicable Terms & Conditions, payment rules, cancellation/refund policy, service-specific conditions/SOP, privacy notice, and relevant help information.
- Store the applicable policy version and agreement timestamp. Privacy consent must be distinct where legally/operationally appropriate.
- Help Center MVP: FAQ, booking/payment guides, and WhatsApp contact. Chatbot and ticketing are deferred.

## 4. Admin access and security rules

### 4.1 Admin account

- Admin Dashboard is restricted to authenticated Admin accounts; no public Admin registration.
- MVP uses one `admin` role with multiple Admin accounts. Initial account is provisioned through a controlled seeder/setup process.
- Admin accounts should be deactivated rather than deleted when they have operational history.
- Password minimum: 8 characters. Store only a secure Laravel password hash (bcrypt or Argon2id); never plaintext.
- Rotate session ID after login, invalidate session on logout, and enforce 30-minute inactivity timeout.
- Protect all Admin routes and actions with server-side authentication and authorization.
- Login rate limit: maximum 5 failed attempts per 15 minutes per username/IP combination, followed by temporary blocking and generic error messages.
- Use HTTPS and secure cookie settings in deployment.

### 4.2 High-risk Admin re-authentication — P1-10 (Approved)

Before executing a high-risk action, the system must:
1. Show the Admin a clear action summary, including affected records and material consequences.
2. Require the Admin to re-enter their current password.
3. Validate the password on the backend before applying the action.
4. Cancel the action if the password is incorrect; log the failed attempt without recording the password.
5. Record successful high-risk action details in the audit history.

High-risk actions include payment approval/rejection, refunds, financial corrections/adjustments, cancellation of confirmed/active bookings, replacement of an active vehicle or Driver, tariff changes, and important operational changes. Ordinary viewing, searching, and non-critical notes do not require re-authentication.

### 4.3 Application security baseline

- Backend validation is authoritative; frontend validation is for usability only.
- Use Laravel validation, CSRF protection, Blade escaping, Eloquent/query parameter binding, authorization checks, and safe mass-assignment configuration.
- Uploads allowed: JPG/JPEG, PNG, and PDF; maximum 5 MB per file. Validate MIME/content, generate random storage names, reject executable files, and keep sensitive uploads private/Admin-authorized.
- Never commit `.env`, credentials, tokens, private identity documents, or real customer data to GitHub.
- Use fictitious demo data.
- Use a free/basic anti-bot approach (e.g. honeypot, completion-time checks, and rate limits); no paid anti-bot API is required.

## 5. Pricing and tariff rules

### 5.1 General pricing

- Currency: Indonesian Rupiah (IDR), stored as integer values (e.g. PostgreSQL BIGINT), never floating-point money.
- Backend is the authoritative pricing/calculation source.
- Store a tariff/price snapshot for each booking. Later tariff changes apply only to new bookings unless a separately approved change workflow explicitly changes an existing booking.
- Invoice, customer summary, Admin dashboard, payment records, and reports must derive from the same authoritative financial records.
- Tariff changes are audited with actor, timestamp, reason where applicable, and before/after values.
- MVP has no general booking/service fee unless later explicitly approved.

### 5.2 Regular Bus

- Fixed fare per route per seat.
- Total ticket price = route fare per seat × number of seats.
- If the same fare applies to all seats in a booking, payment allocation for partial cancellation is divided evenly per seat.

### 5.3 Private Bus Charter — P1-02 (Approved)

- Base packages: 1, 2, or 3 days.
- For duration longer than 3 days: charge the 3-day package plus the configured extra-day tariff for each additional day.
- Measure duration from the service start timestamp using elapsed time, not calendar-day boundaries. The 3-day base package covers exactly 72 elapsed hours. Exactly 72 hours creates no extra day; any positive duration beyond 72 hours is rounded up to the next whole 24-hour extra-day unit. Extra-day quantity = `max(0, ceil((T - 72 hours) / 24 hours))`, where `T` is elapsed service duration. Exactly 96 hours remains one extra day; any positive duration beyond 96 hours and up to 120 hours is two extra days. No additional grace period applies. The 1- and 2-day package-selection rules are unchanged.
- Whether Charter extra days add mileage allowance is not yet decided; do not assume an additional daily allowance or repeat the selected package allowance.
- Admin configures mileage allowance/cap per package and excess-kilometer tariff; values are per vehicle/tariff configuration.
- Admin configures maximum allowed duration to prevent over-scheduling.
- Exact prices, mileage caps, excess-km rates, and maximum duration remain configurable/TBD until set by the project operator.
- Customer enters estimated distance; actual distance is determined from recorded odometer start/end readings, preferably supported by photos.
- System displays an initial price estimate before booking using configured package/tariff rules.

### 5.4 Car Rental With Driver

- Packages: 12 hours or 24 hours, with per-vehicle tariff configured by Admin.
- Overtime starts immediately after the selected package ends; no grace period.
- Overtime is rounded up to each full billed hour. Charge 10% of the selected package tariff per billed overtime hour.
- DP/full payment may be accepted at initial booking in line with the common payment rule, but the booking must be fully paid before the service begins.
- Carmada provides the Driver. Driver eligibility and global schedule conflicts must be checked.

### 5.5 Car Rental Self-Drive

- Base tariff is per 24-hour rental period, configured per vehicle by Admin.
- One-hour late-return grace period.
- After grace, late fee is rounded up to the next full hour at 10% of the 24-hour tariff per billed hour.
- Identity and valid active SIM A verification are required as described in Section 12. Payment must be fully settled before vehicle handover.

## 6. Common booking and payment rules

### 6.1 Booking flow

General flow: select service → enter service details → check availability → calculate/display price → enter customer details → review summary/policies → create booking → issue unique booking code → make payment → Admin verifies manual payment → confirm booking and issue applicable documents.

The exact steps vary by service; the common flow does not override service-specific verification or settlement rules.

### 6.2 Payment methods and amount

- MVP payment methods: bank transfer or cash only.
- Customer may choose full payment or DP of at least 50% of the booking total.
- Customer may pay more than the 50% minimum DP. Record the **actual amount received**, not a normalized 50% amount.
- DP must be verified before booking confirmation.
- Outstanding balance is recorded and monitored separately.
- Admin manually verifies bank transfer proof and records cash received.
- A payment proof upload is not itself proof that money has been received; Admin verifies the transaction.

### 6.3 Payment deadlines — common rules

- Standard initial payment deadline: 2 hours from booking creation.
- If the required initial payment is not received/recorded by the effective deadline, the booking expires and its reserved resources are released after the expiry becomes effective.
- For Regular Bus, effective deadline is the earlier of booking creation + 2 hours or 2 hours before departure (booking cutoff). A booking cannot be created inside the 2-hour pre-departure cutoff.
- If transfer proof is uploaded before the deadline, the payment timer is paused while Admin reviews it; it is not reset.
- If Admin rejects proof before the deadline, the customer may resubmit once using the remaining time. If rejected after the deadline, the booking expires.
- Cash must be received and recorded by Admin/staff before the deadline. Once cash receipt is recorded, the booking does not expire merely because the original timer later passes.
- If a proof submission or payment state is uncertain due to a system/network failure, do not report success or create duplicate payment records. Review the authoritative transaction state after recovery.

### 6.4 Self-Drive's two-stage deadline

Self-Drive has two separate stages; do not collapse them into one timer:
1. **Document verification stage:** Admin has up to 2 hours for manual document verification. If verification is rejected or times out, the booking is cancelled/expired and the vehicle resource is released.
2. **Payment stage:** After document approval, the customer receives a separate 2-hour payment deadline. If payment proof is uploaded before this payment deadline, the timer pauses during Admin payment verification. Payment timeout or final rejection expires/cancels the booking and releases the resource.

Document approval does not mean payment is confirmed. Payment approval does not replace the document verification requirement.

### 6.5 Financial records and corrections

- Each payment transaction has a unique identifier. A booking may have multiple payment transactions (e.g. DP and settlement).
- Refunds are separate transactions linked to the relevant booking/payment.
- Confirmed financial transactions must not be permanently deleted from the Admin Dashboard.
- Correct errors through a recorded adjustment/correction transaction containing reason, actor, timestamp, and before/after values.
- Prevent duplicate payment/refund processing through backend idempotency and database constraints.
- If the customer pays more than the total bill, record the excess separately; do not automatically count it as revenue. Admin contacts the customer and, if returned, records a separate manual refund transaction.

### 6.6 Settlement timing by service

| Service | Settlement requirement |
|---|---|
| Regular Bus | Fully paid before departure. |
| Private Bus Charter | Initial DP/full payment at booking; final settlement after trip based on package, excess km, and approved actual costs. |
| Car Rental With Driver | Fully paid before service starts. |
| Car Rental Self-Drive | Fully paid before vehicle handover. |

## 7. Cancellation and refund rules

### 7.1 Customer cancellation tiers — all four services

The previously approved customer-initiated cancellation refund schedule is **uniform across all four Carmada MVP services**: Regular Bus Booking, Private Bus Charter, Car Rental With Driver, and Car Rental Self-Drive. Do not restrict these percentages to Regular Bus.

| Cancellation request time before the applicable service start | Refund of payment actually received for the cancelled booking/service portion |
|---|---:|
| More than 72 hours | 75% |
| 24 hours through 72 hours | 50% |
| Less than 24 hours | 0% |

The applicable time anchor differs by service:
- **Regular Bus:** scheduled departure time.
- **Private Bus Charter:** agreed charter start time.
- **Car Rental With Driver:** agreed rental/service start time.
- **Car Rental Self-Drive:** scheduled vehicle handover time.

Calculate the tier using the timestamp when the customer submits the cancellation request, compared with the applicable service start/hand-over time. Calculate the refund against the amount actually received for the cancelled booking/service portion; an unpaid amount is not refundable. Admin may review an exception where justified, but must record the reason, decision, actor, timestamp, and calculation. Carmada-initiated cancellation or Carmada-caused service failure follows the separate remedies in Section 7.4, not the customer-initiated tier schedule.

### 7.2 Service-specific cancellation application

- **Regular Bus:** For partial seat cancellation, allocate received payments proportionally to seats. If all seats have equal fare, divide evenly. Apply the common tier only to the allocation for cancelled seats; retained seats keep their allocation. Regular Bus no-show after departure receives no refund.
- **Private Bus Charter:** Apply the common tier against the payment actually received for the cancelled charter booking, using the agreed charter start time as the time anchor.
- **Car Rental With Driver:** Apply the common tier against the payment actually received for the cancelled rental booking, using the agreed service start time as the time anchor.
- **Car Rental Self-Drive:** Apply the common tier against the payment actually received for the cancelled rental booking, using the scheduled vehicle handover time as the time anchor.
- If transfer proof has been uploaded but is still unverified at cancellation time, Admin checks whether the funds were actually received. If received, calculate using the cancellation-request timestamp; if not received, no refund is due for that unreceived amount.

### 7.3 Customer cancellation workflow and resource release

1. Customer submits cancellation request and reason.
2. System displays estimated financial impact/refund and relevant consequences.
3. Customer explicitly confirms submission.
4. Admin reviews where required and records the decision.
5. The booking cancellation becomes effective only after the required approval/process is complete; do not release seats/vehicle/Driver prematurely.
6. After cancellation is effective, release the relevant resource and process any refund separately.
7. Prevent duplicate cancellation/refund processing and preserve a complete history (request time, reason, actor, status, calculations, and payment/refund links).

### 7.4 Carmada-initiated cancellation and service failure

- For a Regular Bus departure Carmada cannot operate (including insufficient passengers where Carmada proposes cancellation), the customer must be offered the choice to continue with the departure or cancel for a 100% refund of all payments received. Carmada must not unilaterally treat the customer's booking as cancelled without the applicable choice/consent.
- If Carmada cancels a Regular Bus departure, customer may choose 100% refund or a replacement schedule, provided the customer agrees to that replacement.
- If Carmada causes a Regular Bus delay exceeding 120 minutes, customer may choose: continue and receive a one-time 10% compensation of the paid ticket per affected passenger; cancel for 100% refund; or accept an alternative schedule without change fee.
- Carmada schedule changes require customer consent. If customer refuses, offer 100% refund or another mutually agreed alternative.
- For Carmada-caused service failures where Carmada cannot provide the agreed service, the customer may elect cancellation with a 100% refund of all payments received under the approved service-failure rule. This special remedy is separate from the common customer-initiated 75% / 50% / 0% cancellation tiers.

### 7.5 After service has started

- Ordinary customer cancellation after service start does not automatically create a refund. The used portion remains payable; Admin reviews any unused portion under the applicable service agreement and records the reason/calculation.
- If the service cannot be provided due to Carmada fault and the customer elects cancellation, the applicable Carmada-fault remedy may be a 100% refund of payments received.
- Emergencies and circumstances outside Carmada's control are reviewed case by case and documented. Do not impose arbitrary penalties without an agreed contractual basis.

### 7.6 Refund processing

- Refund SLA: within a maximum of 7 business days from Admin approval.
- Refund is manual bank transfer in MVP. Record amount, approval, date, method, evidence, actor, and linked original transaction.
- Refund is not complete merely because Admin clicks a button; completion requires the refund transaction to be recorded after the actual refund is made/verified.

## 8. Regular Bus Booking rules

### 8.1 Booking and seat reservation

- Flow: choose route and schedule → choose seats → enter passenger data → review → create booking → pay → Admin verifies → booking confirmed → issue e-ticket.
- Each departure is manually assigned one fleet bus by Admin. No automatic fleet rotation/allocation in MVP.
- Scheduled departures remain visible with a Scheduled-style status; they do not disappear merely because already scheduled.
- Seats are reserved immediately when booking is created, separately from payment status.
- Backend database transaction/locking must prevent two customers from reserving the same seat.
- Seats are released only when the relevant booking cancellation/expiry becomes effective.
- Seats are not resold after departure.
- Customer cannot directly change a seat after booking, except through the approved reschedule process.

### 8.2 Passenger and baggage rules

- Full name required for each passenger; NIK is not required for Regular Bus MVP.
- Every child/baby counts as one full seat and fare.
- Admin configures baggage limits per bus (e.g. count/weight); show policy during booking. Excess baggage is not accepted in MVP.
- Prohibit dangerous items according to the published service policy.

### 8.3 Reschedule — one-time rule

- Customer may reschedule once, at least 24 hours before scheduled departure.
- Customer selects a new schedule and seats; system checks capacity and fare difference.
- Higher fare: collect the difference under the approved change/payment process. Lower fare: reduce the bill and handle any paid excess as a separate manual refund.
- Old seats remain reserved until the new schedule/seat allocation is successfully committed. Apply the seat swap atomically; do not release old seats before successful completion.
- Issue updated ticket only after successful persistence; invalidate the superseded ticket. A button click alone is not proof of success.

### 8.4 Check-in, departure, and no-show

- Passenger should arrive 30 minutes before departure.
- Admin records check-in status (`not_checked_in`, `checked_in`, `no_show`) and relevant timestamps.
- If passenger is absent after bus departure, mark No-Show; no refund.
- No post-departure grace period and no resale of that passenger's seat after departure.

### 8.5 Trip status, delays, and route changes

- Admin manually manages trip status: `scheduled`, `boarding`, `departed`, `completed`, `delayed`, `cancelled`.
- Record status actor and timestamp.
- Delay communication: 1–30 minutes, standard update; 31–120 minutes, provide cause/estimate where known; over 120 minutes due to Carmada operations, apply customer choices in Section 7.4.
- Driver may use an alternate route for safety, road closure, or congestion. Admin records reason and informs customers if ETA/drop-off changes. No additional charge for such operational detour.

### 8.6 E-ticket and check-in validation

- Issue e-ticket only after required payment verification/confirmation.
- Each passenger receives a unique QR identifier.
- QR check-in is online and one-time; cancelled or superseded tickets are invalid.
- Customer may re-download current documents through booking tracking.
- If QR scanning fails, Admin may use manifest/booking-code fallback and record the check-in.

### 8.7 Vehicle replacement for a Regular Bus departure

- Replacement vehicle must meet or exceed the original in class, facilities, safety, service quality, and required capacity.
- Validate replacement capacity and seat configuration against all existing passenger bookings.
- Do not automatically transfer seat numbers when configurations differ. Admin must establish and validate a seat mapping and resolve incompatibilities with affected customers before applying replacement.
- For a material change, notify affected customers and obtain consent where required by the approved service policy.
- Record old/new vehicle, reason, actor, timestamp, validation/mapping outcome, and customer-impact resolution.
- If no safe/valid replacement can be provided, do not force an unfit vehicle into service; follow the applicable customer choice/refund or mutually agreed schedule remedy.

## 9. Private Bus Charter rules

### 9.1 Customer booking flow

- Customer selects a bus and enters trip details, dates, duration, route/estimated distance.
- System immediately checks availability and calculates price using configured package rules.
- Customer books the entire bus; no seat selection.
- Price is based on published/configured packages; no manual price negotiation in MVP.
- Admin verifies payment and confirms booking. Driver assignment is managed by Admin and checked against global schedule conflicts.

### 9.2 Package and operational calculation

- Apply 1-, 2-, or 3-day package; over 3 days use 3-day package plus configured extra-day tariff.
- For durations beyond the 3-day package, calculate extra days using elapsed service duration: `max(0, ceil((T - 72 hours) / 24 hours))`. Exact 72-hour and 96-hour boundaries do not add another day; any positive remainder beyond a 24-hour boundary rounds up. Do not use calendar-day changes or add a grace period. This does not alter the 1- and 2-day package-selection rules.
- Extra-day mileage allowance remains undecided and must not be inferred.
- Apply configured mileage allowance and excess-km rate for the selected package/vehicle.
- Admin records odometer at trip start and end; photos are preferred supporting evidence.
- Admin-configured maximum duration applies.

### 9.3 Additional actual costs and consent — P1-09 (Private Bus Charter scope)

**Scope:** The approved P1-09 Additional Cost Approval Policy is specifically recorded for Private Bus Charter. Do not silently generalize this decision to Regular Bus, Car Rental With Driver, or Car Rental Self-Drive. Any separate additional-charge policy for those services requires its own approved rule.

- Toll, parking, ferry, and other pre-agreed actual costs may be charged at actual cost without markup.
- Disclose expected costs and obtain agreement before charging where practicable. Retain receipts where available; otherwise Admin records the item, reason, amount, and evidence/notes.
- Unexpected additional charges require explicit customer approval before charging, regardless of amount. Silence is not consent.
- In a genuine safety/emergency situation, prioritize safety; document the reason, amount, and evidence afterward. This exception is not retrospective customer consent and must not be represented as such.
- Record charge category, reason, amount, evidence, customer approval/status, and whether paid/outstanding.

### 9.4 Final settlement

After the trip, Admin records final odometer and approved actual costs. Final amount is calculated as:

`package tariff + extra-day tariff (if any) + excess-km charge + approved actual costs - payments already received`.

- Provide an itemized final statement to the customer.
- Customer settles by bank transfer or cash.
- Admin verifies/records actual receipt. Issue payment receipt only after payment is confirmed.
- Any overpayment is recorded separately and handled through the manual refund process; it is not silently netted or counted as revenue.

## 10. Car Rental With Driver rules

- Packages are 12 or 24 hours with per-vehicle tariff.
- Carmada supplies the Driver; validate Driver qualification and global schedule availability.
- Full payment is required before service start, even if a DP was accepted at initial booking.
- Before service, customer receives handover/meeting location, time, and staff contact details.
- Admin verifies booking and customer identity; staff and customer inspect vehicle condition, odometer, fuel, and relevant photos/checklist.
- Service duration starts when the vehicle and Driver begin the agreed service. If Carmada causes a handover delay, the clock starts at actual service/handover time; Admin records the delay.
- Overtime begins immediately after package end, with no grace; round up to full hours at 10% of selected package tariff per billed hour.
- Extensions require Admin approval and a global vehicle/Driver availability check. An extension must not displace or overlap any existing resource hold, including bookings awaiting payment or verification.
- Early return does not automatically create a refund. Vehicle is not marked available until post-use inspection and fitness approval are complete.
- Record pre- and post-service inspection, odometer, fuel, condition, and photos as applicable.
- For customer-caused damage/loss, charge only actual evidenced damage/loss under the agreed terms; no arbitrary penalty.
- If Carmada vehicle fault prevents service, customer may choose an equal/better replacement at no extra charge or cancel for 100% refund of all payments received, even if partial service has been consumed, under this approved Carmada-fault rule. Force majeure is reviewed and documented.

### 10.1 Pre-service booking changes (P0-02)

**Scope note:** The detailed P0-02 workflow currently documented and approved here is the pre-service Car Rental With Driver change workflow. Do not assume that it automatically authorizes identical changes for Regular Bus, Private Bus Charter, or Self-Drive; those services remain governed by their own stated change/reschedule/extension rules unless a separate service-specific approval is recorded.

- Customer may request one combined pre-service change to schedule, pickup/return location, destination, or duration, subject to Admin review and resource availability.
- Before submitting the request, customer sees a summary of old vs. proposed details, price difference, payment/refund obligations, and consequences, then explicitly confirms submission.
- Admin reviews the same summary and explicitly confirms before applying an approved change.
- **If the new price is higher:** the original booking remains effective while the customer pays the difference. The difference is due within 2 hours from approval/notification. Proof uploaded before the deadline pauses the timer during Admin verification. If the deadline expires without verified payment, cancel the change request; the original booking remains unchanged and effective.
- **If the new price is lower:** reduce the booking amount. If the customer has already paid more than the revised amount, record the excess and process any return as a separate manual refund transaction.
- Apply the change only after all required checks and persistence succeed. Then notify the customer and issue updated documents if needed; supersede/void old documents as appropriate.
- A click on Approve/Confirm is not success. Confirm the database operation completed before reporting the change as applied.
- Active rental extension is handled separately under the extension rule, not as a pre-service change.

## 11. Car Rental Self-Drive rules

### 11.1 Eligibility and document verification

- Customer must provide valid identity documents and an active SIM A; the person named in the documents must match the person who will drive.
- Minimum age is Admin-configurable/TBD and must be validated against applicable law before public operation.
- Admin manually verifies documents in MVP. No OCR or automated identity verification.
- Vehicle handover is prohibited until required documents are approved and payment is fully settled.

### 11.2 Separate verification and payment timers

- First stage: up to 2 hours for Admin document verification. Rejection or timeout cancels/expires the booking and releases the vehicle resource.
- Second stage: after document approval, a separate 2-hour payment deadline applies. A timely proof upload pauses the payment timer during Admin verification. Payment rejection/timeout expires the booking and releases the resource.
- Document approval is not payment confirmation. The two stages must have separate states and timestamps.

### 11.3 Handover, rental clock, and return

- Before handover, provide location/time/staff contact details and verify booking/customer identity.
- Staff and customer inspect vehicle condition, odometer, fuel, and relevant photos/checklist. Admin records handover and activates rental.
- Rental clock starts at official vehicle handover recorded by Admin.
- Each rental period is 24 hours. One-hour grace applies to late return; after grace, charge 10% of the 24-hour tariff per billed hour, rounded up to the next full hour.
- Extension requires Admin approval, availability check, and applicable tariff settlement. Original return deadline remains unchanged until extension is approved and recorded.
- Customer may notify Admin of late-return circumstances. A request does not automatically stop the late-fee clock. Admin may approve/reject/adjust with a recorded reason.
- Early return does not automatically create a refund.
- After return, Admin performs post-rental inspection and marks vehicle available only after fitness approval.

### 11.4 Breakdown and damage

- Record evidence and determine cause. Customer-caused liability is limited to actual evidenced damage/loss under agreed terms.
- If Carmada vehicle fault prevents the service, customer may choose an equal/better replacement at no extra charge or cancel for 100% refund of all payments received, even if partial service has been consumed, under the approved Carmada-fault rule.
- Force majeure is reviewed case by case with reason/evidence. No arbitrary penalty.

## 12. Fleet, Driver, and operational management

### 12.1 Availability and fitness are separate dimensions

**Availability statuses:** `available`, `scheduled`, `in_use`, `maintenance`, `unavailable`.  
**Fitness statuses:** `pending_inspection`, `fit`, `fit_with_notes`, `unfit`, `under_review`.  
**Lifecycle statuses:** `active`, `inactive`, `retired`.

- Availability answers whether a resource is operationally free for a requested period; fitness answers whether it is safe/acceptable for service; lifecycle controls whether it is in active fleet records.
- A vehicle may be bookable only when lifecycle is active, fitness permits service, it is compatible with the requested service, and there is no schedule overlap/buffer conflict.
- `fit_with_notes` is bookable only after explicit Admin review/approval and only if notes do not affect safety, capacity, or promised service quality. Any safety concern means `unfit` or `under_review`.
- A new simulated vehicle may be initialized as Active + Fit only on the assumption that its initial inspection has been completed and recorded. Subsequent fitness changes follow the inspection process.
- A vehicle is not automatically set to Available at the end of a booking. Admin must complete post-use inspection and explicitly approve fitness/availability.

### 12.2 Public catalog vs booking availability vs Admin dashboard — P1-06

These are three distinct views:

1. **Public fleet catalog:** Shows static published information for active/published vehicles only: photo, name/brand/model/type, class, capacity, facilities, supported services, and accurate detailed specifications. It does **not** expose dynamic operational states such as Available, Scheduled, Maintenance, or In Use.
2. **Booking flow:** Dynamically checks the requested dates/duration against availability, fitness, lifecycle, service compatibility, global vehicle/Driver schedule conflicts, and operational buffer. It shows only valid bookable choices and the availability result relevant to the requested period.
3. **Admin dashboard:** Shows the full fleet and operational status/history, including scheduled, in-use, maintenance, unavailable, fitness, lifecycle, inspection, and audit details.

The older visibility list (`available` visible/bookable; `scheduled`/`in_use` unavailable for overlapping period; maintenance/unavailable/inactive/retired hidden) applies to booking availability/operational selection, not to the public static catalog. Do not expose dynamic fleet status on the public catalog.

### 12.3 Vehicle data and lifecycle

- Maintain accurate vehicle identity and specifications: internal code, brand/model/variant, type/class, capacity and seat configuration, facilities, service compatibility, and relevant technical specifications.
- Internal fleet code is unique and never reused (e.g. `BUS-001`, `CAR-001`); license plate is a separate field.
- Carmada-provided facilities should use centrally managed facility records (many-to-many relationship where appropriate).
- New records may remain draft until required fields are complete. Public catalog publication requires all mandatory catalog fields and valid photos/specifications.
- Changes to capacity, seat layout, specifications, facilities, service compatibility, or tariff must be audited and checked for impact on existing bookings before application.
- A master record referenced by a transaction or important history must not be permanently deleted. Retire/archive/deactivate it instead. Inactive records are excluded from new booking choices; historical bookings retain their original references and snapshots.
- Permanent deletion is permitted only for temporary, unused, unreferenced records after backend integrity checks. PostgreSQL foreign keys and safe delete behavior must prevent removal of referenced history.

### 12.4 Inspection, maintenance, and unavailability

- Admin records inspections, fitness decisions, follow-up actions, maintenance periods, and reasons for unavailability.
- Maintenance period blocks new bookings and schedule changes that overlap it.
- A vehicle returns to bookable status only after maintenance completion and fitness confirmation.
- Do not force an unfit or unsafe vehicle into service.
- MVP maintenance is basic recordkeeping; workshop workflow, parts inventory, and advanced maintenance management are deferred.

### 12.5 Global vehicle and Driver scheduling — CR-FLEET-AUDIT-002 / P1-05

- Check vehicle schedule conflicts across all four services, not separately per service.
- A resource reservation/hold blocks another overlapping booking from the moment the booking is successfully created and the resource hold is persisted; this includes `created`, `awaiting_payment`, and `pending_verification` bookings, not only `confirmed`/`active` bookings. Payment confirmation is a separate state and is not the start of the resource hold. Apply operational buffer before and after bookings as configured.
- Operational buffer is independently Admin-configurable for Vehicles and Drivers: initial `vehicle_buffer_minutes = 120` and `driver_buffer_minutes = 120` (2 hours each), as approved by the Project Owner under the DEC-039 amendment dated 2026-12-27.
- Apply each resource's configured buffer both before and after its service interval. The two settings remain independent; changing one does not change the other. Missing/invalid configuration must fail safely and must never silently bypass conflict checks or be treated as zero.
- Apply checks during booking creation, reschedule, pre-service change, extension, vehicle replacement, and Driver replacement.
- Do not bypass unresolved conflicts. Use backend transaction/locking to prevent concurrent double booking.
- A pending booking continues to block its held resource while payment or required verification is pending. Expired/cancelled/rejected bookings stop blocking only after the applicable expiry/cancellation is effective and resource release is committed. A customer cancellation request alone does not release a resource.



### 12.5.1 Vehicle maintenance conflicts with existing reservations — DEC-042 (Approved 2026-12-27)

- Vehicle maintenance/unavailability takes precedence over dispatch safety. A Vehicle assessed as unsafe/unfit must not be dispatched, even when an existing booking reserves it.
- Before committing a planned maintenance/unavailability blocker, the system must identify all active resource reservations whose buffered conflict intervals overlap the proposed period. Use the approved Vehicle buffer semantics (120 minutes before and after the service interval); do not add an extra buffer around the maintenance interval unless separately approved.
- A committed maintenance/unavailability period blocks new bookings and conflicting changes for its interval. Existing reservations, including holds in `created`, `awaiting_payment`, and `pending_verification` as well as confirmed bookings, must remain recorded and visibly flagged for explicit Admin resolution. Do not silently cancel bookings, expire payment deadlines, release resource holds, alter prices, or trigger refunds.
- Resolve each affected reservation explicitly before its affected service starts: retain the original assignment only when safety/fitness is confirmed and maintenance can be rescheduled safely; otherwise assign a suitable replacement after checking lifecycle, fitness, service compatibility, capacity/specification, facilities, schedule conflicts, and buffers; or follow the already-approved service-specific customer-choice/cancellation and Carmada-caused service-failure remedies. Do not invent remedies where existing policy is silent; escalate for Project Owner decision.
- For Regular Bus replacement, validate schedule seat inventory and every affected passenger's seat mapping. Do not automatically map incompatible seats. Other services follow their own compatibility and customer-impact rules.
- Apply replacement resource/reservation, schedule/seat mapping where relevant, and history changes atomically with concurrency protection. Do not release the old resource reservation until the replacement and required mapping/customer-impact steps have succeeded. On failure, rollback and preserve the original reservation and open conflict.
- For urgent safety concerns, immediately prevent new assignments and apply the existing fitness policy (such as `unfit` or `under_review`) without waiting for booking/customer resolution. Preserve booking/resource history and resolve the customer impact through an approved replacement or existing Carmada-caused service-failure remedy.
- Maintenance completion alone does not restore bookability. Require recorded completion and fitness confirmation consistent with §12.1 and §12.4.
- Record an audit trail for maintenance reason/evidence reference, affected reservations, conflict assessment, proposed/final resolution, old/new resource, customer communication/consent outcome, Admin actor, timestamps, and before/after values. Do not log sensitive document contents or secrets.
- Driver unavailability is not expanded by DEC-042; define a separate workflow if operational exceptions require it.
- DEC-042 approval is business-policy approval only. Physical maintenance/conflict status mapping, audit/event schema, Admin permission design, tests, application implementation, and database changes remain separate work and authorization gates.

### 12.6 Driver management

- Driver master data is Admin-only; no Driver login in MVP.
- Store required operational details such as name, contact, license type/validity, active/inactive state, and service eligibility.
- Carmada Driver assignment applies to Regular Bus, Private Charter, and Car Rental With Driver. Self-Drive does not use a Carmada Driver.
- Validate license/qualification and global Driver schedule conflicts before assignment.
- Driver replacement requires eligibility and schedule validation; record old/new Driver, reason, Admin actor, and timestamp. Notify customer when the change is material under service policy.

### 12.7 Fleet and operational audit history — CR-FLEET-AUDIT-011

Centralized audit history must retain important changes, including:
- Vehicle availability, lifecycle, and fitness changes.
- Inspections, inspection outcomes, and follow-up actions.
- Maintenance and unavailability periods.
- Vehicle and Driver replacements.
- Important vehicle specifications, capacity/seat configuration, facilities, and service-compatibility changes.
- Tariff changes.

Each record captures responsible Admin/staff member, timestamp, reason where applicable, and before/after values. Admin cannot permanently delete these audit records.

## 13. Documents, notifications, and assisted communication

- Applicable documents include invoice, payment record/receipt, booking confirmation, e-ticket, charter settlement statement, rental handover/return record, and other service-specific documents.
- Documents reference booking and issue timestamp/version. Reissued documents supersede prior versions; superseded/cancelled tickets are invalid.
- Payment receipt is issued only after actual payment has been verified/recorded. An invoice or e-ticket does not itself prove payment.
- File names must not include customer names. Use a safe pattern such as `CARMADA_[DOCUMENT_TYPE]_[BOOKING_CODE]_[YYYYMMDD].pdf`.
- Sensitive identity/payment uploads are private and access-controlled.
- WhatsApp integration is assisted only: generate/open a prefilled message for manual sending. Do not claim a message was sent merely because WhatsApp opened.
- No automated WhatsApp API, SMS, or push notification in MVP.

## 14. Status dimensions and state integrity

Keep status dimensions separate; do not overload one status field to represent unrelated processes.

| Dimension | Example states / notes |
|---|---|
| Booking | `created`, `awaiting_payment`, `pending_verification`, `confirmed`, `cancelled`, `expired` |
| Booking payment (aggregate) | `unpaid`, `pending_verification`, `partial`, `paid` |
| Payment submission verification | Pending review, accepted/verified, or rejected; these describe evidence review, not aggregate booking payment state. |
| Document verification | `pending`, `verified`, `failed` (Self-Drive) |
| Cancellation | `requested`, `under_review`, `approved/processed`, `rejected` as applicable |
| Refund | `requested`, `approved`, `processing`, `completed`, `rejected` as applicable |
| Trip | `scheduled`, `boarding`, `departed`, `completed`, `delayed`, `cancelled` |
| Vehicle availability | `available`, `scheduled`, `in_use`, `maintenance`, `unavailable` |
| Vehicle fitness | `pending_inspection`, `fit`, `fit_with_notes`, `unfit`, `under_review` |
| Vehicle lifecycle | `active`, `inactive`, `retired` |
| Driver | Active/inactive/eligible and schedule assignment state; no Driver login |
| Passenger check-in | `not_checked_in`, `checked_in`, `no_show` |
| Document | `issued`, `superseded`, `void` |

**Payment status clarification — approved in DEC-036:** The `Booking payment (aggregate)` row above refers only to the aggregate payment condition of a booking. The aggregate values are `unpaid`, `pending_verification`, `partial`, and `paid`. The value `rejected` belongs to an individual payment-proof submission's verification result, not to the booking's aggregate payment status. Rejecting one proof submission does not erase funds already received or force a booking with another accepted payment back to `unpaid`; aggregate status is recalculated from accepted/recorded payments and the amount due. A later permitted proof resubmission is a separate verification attempt. This clarification separates two status dimensions and does not change payment amounts, deadlines, DP rules, settlement requirements, or refund policy.

- Backend validates every state transition. Terminal booking states (`cancelled`, `expired`) cannot be reactivated; create a new booking if a new transaction is needed.
- Payment state must not move from `paid` back to `unpaid`; financial corrections use adjustment transactions.
- Resource release is tied to the effective booking cancellation/expiry transaction, not merely a UI request.
- Keep booking, payment, verification, cancellation, refund, trip, vehicle, Driver, check-in, and document state histories traceable.

## 15. System integrity, reliability, and time

- Use database transactions for booking, seat/resource allocation, payment state changes, refunds, cancellation, reschedule, replacement, and other multi-record critical operations.
- Use database constraints/locking to prevent duplicate seats, vehicle/Driver overlap, and duplicate financial processing.
- Important operations must be idempotent: safe retries must not create duplicate bookings, payments, refunds, cancellations, schedule changes, or replacements.
- Admin concurrent edits use version checks (e.g. `updated_at`/version). If the record has changed since it was loaded, reject the stale update and require reload/review; do not silently overwrite newer data.
- If database/server/network failure prevents a critical write, do not report success and do not issue a document based on an uncommitted transaction. Review uncertain cases after recovery.
- If database is unavailable, no new booking/payment confirmation is allowed. No offline mode is required for MVP.
- Store timestamps in UTC in the database; display local time as Asia/Jakarta (WIB). Server time is authoritative for deadlines and expiry.
- Record actor and timestamps for important operational, financial, and status changes.
- Avoid sensitive information in logs (passwords, tokens, identity-document contents, full payment credentials). Set `APP_DEBUG=false` in production.
- Manual PostgreSQL backup using `pg_dump`; store backups separately and securely, not in GitHub. Test restore before the demo. Automated backups are deferred.

## 16. Privacy, data retention, and legal validation

- Collect and process personal data only for booking, verification, payment, communication, operations, and legitimate legal/accounting requirements.
- Restrict access to NIK, SIM, identity documents, payment proofs, and other sensitive information to authorized Admin users.
- Retention must be determined by data category, operational necessity, and applicable law. Do not treat unverified retention durations as approved fixed policy.
- Identity documents for Self-Drive should be retained only as long as necessary for the stated verification/operational/legal purpose; exact deletion timing requires legal and operational validation.
- Booking/payment records and audit histories must be retained as required for legitimate operational, dispute, and legal/accounting needs. Exact periods remain TBD/Needs Validation.
- Audit records for important financial/operational actions are not deletable through the Admin Dashboard; retention implementation must also account for applicable law.
- Validate Indonesian Personal Data Protection requirements, consumer protection, electronic contract/consent, tax/accounting retention, and any transport/rental-specific obligations before public commercial operation.
- Use fictitious data in development/demo. Do not use real customer personal data in screenshots, sample seeders, or public repositories.

## 17. Configurable values and unresolved items

The following values are not to be invented by implementation. Keep them configurable or mark them TBD until formally decided:

| Item | Current rule/status |
|---|---|
| Minimum DP | Fixed at 50%; customer may pay more. |
| Initial payment deadline | 2 hours; Self-Drive has separate verification and payment stages. |
| Customer cancellation tiers | Fixed across all four services: >72h 75%; 24–72h 50%; <24h 0%; service-specific time anchor. |
| Self-Drive minimum age | TBD/configurable; legal validation required. |
| Charter package prices | Admin-configured; exact values TBD. |
| Charter mileage caps/excess-km rates | Admin-configured per package/vehicle; exact values TBD. |
| Charter maximum duration | Admin-configurable; exact value TBD. |
| Car tariffs | Admin-configured per vehicle/package. |
| Public tracking lockout | 5 failed attempts in a rolling 15-minute window trigger a 7-day (168-hour) automatic block; attempts during the block do not extend it (DEC-044, 2026-12-27). |
| Operational buffer | Vehicle: 120 minutes; Driver: 120 minutes. Separate Admin-configurable settings, each applied before and after its resource service interval (DEC-039 amendment, 2026-12-27). |
| Fleet/Driver qualification details | Must be set consistently with applicable law and service operation. |
| Data retention periods | TBD/Needs Validation by data category and applicable law. |
| Baggage limits | Admin-configured per bus. |
| Published fleet specifications/facilities | Must be factually verified; no invented specifications. |

## 18. Deferred scope / known MVP limitations

The following are not required for MVP unless separately approved:

- Customer accounts, login, loyalty/points.
- Multi-vendor/partner fleet management.
- Advanced Admin role hierarchy/RBAC beyond one Admin role.
- Driver/mechanic login or driver self-service portal.
- Payment gateway, automatic bank reconciliation, QRIS auto-confirmation.
- Automated WhatsApp API, SMS, push notifications, chatbot, and ticketing.
- GPS/live tracking, maps API routing, automatic dispatch, automatic vehicle rotation.
- OCR/automated identity or SIM verification; AI vehicle inspection.
- Automatic seat-lock expiry policy beyond the approved payment expiry flow, if a separate timed seat-hold enhancement is later desired.
- Workshop management, spare-parts inventory, and advanced maintenance planning.
- Advanced analytics/data warehouse.
- Automated database backups.

Deferred items must not be represented as existing MVP capabilities in the PRD, demo, or presentation.

## 19. Cross-service matrix

| Aspect | Regular Bus | Private Charter | Rental With Driver | Self-Drive |
|---|---|---|---|---|
| Resource | Seat(s) on assigned bus; Driver and bus | Whole bus and Driver | Car and Carmada Driver | Car; no Carmada Driver |
| Selection | Route, schedule, seats | Bus, trip details, duration | Car, 12h/24h package | Car, 24h periods |
| Initial payment | DP/full; 2h effective deadline and 2h pre-departure cutoff | DP/full; common 2h deadline | DP/full initially; fully paid before service start | Document verification 2h, then separate payment 2h; fully paid before handover |
| Final settlement | Before departure | After trip: package + extra day/km + approved actual costs | Before service starts | Before handover |
| Driver | Carmada Driver assigned | Carmada Driver assigned | Carmada Driver supplied | Customer is driver; valid identity/SIM A |
| Customer cancellation tier | 75/50/0; anchor = departure | 75/50/0; anchor = charter start | 75/50/0; anchor = service start | 75/50/0; anchor = vehicle handover |
| Operational completion | Trip status and passenger check-in | Trip completion and final settlement | Handover, service, return/inspection | Handover, return/inspection |

## 20. Traceability and implementation requirements

The PRD and technical design must trace each relevant feature to the rule sections/IDs in this document. At minimum, implementation/test coverage must include:

- Guest booking, unique non-reused booking codes, tracking verification/rate limit, and public data masking.
- Manual payment verification, DP minimum, actual amount received, two-hour deadlines, proof-upload pause, and Self-Drive's two separate timers.
- Payment/refund idempotency, overpayment handling, financial adjustment, and immutable confirmed transaction history.
- Regular Bus seat reservation locking, partial cancellation allocation, one-time reschedule, check-in/no-show, ticket invalidation, and replacement seat mapping.
- Charter package calculation, odometer capture, P1-09 additional-cost consent (Charter only), and itemized final settlement.
- With Driver overtime, full settlement before start, and pre/post inspection.
- Self-Drive eligibility/document verification, payment before handover, late fee, extension, and inspection.
- Public catalog/static data separation from booking availability and Admin operational status.
- Global vehicle/Driver overlap and operational buffer checks.
- Master-data archive/retirement and historical reference preservation.
- High-risk Admin re-authentication and audit trail.
- UTC storage/WIB display, stale Admin edit rejection, database-failure handling, and safe retries.
- Privacy controls, upload restrictions, backup/restore, and no sensitive demo data.

## 21. Consistency and risk controls

1. **Refund scope:** Customer-initiated 75/50/0 tiers apply uniformly to all four services, with a service-specific time anchor. Carmada-caused cancellation/service failure follows its separate remedy.
2. **Self-Drive timers:** document verification and payment are distinct 2-hour stages; proof upload pauses only the payment timer while under review.
3. **Booking vs payment:** resource reservation begins when the booking and its resource hold are successfully persisted, including while `awaiting_payment` or `pending_verification`; payment status is separate. Release occurs only after effective expiry/cancellation/rejection and committed resource release.
4. **Fleet views:** public catalog is static; booking availability is date/time-specific; Admin sees operational status/history.
5. **Change request:** customer and Admin both review explicit old/new summary; higher-price difference deadline does not cancel original booking; timeout cancels only the change request.
6. **Resource scheduling:** vehicle and Driver checks are global across services and include configured buffer.
7. **Replacement safety:** vehicle replacement validates class, safety, facilities, capacity, and seat mapping; do not auto-map incompatible seats.
8. **Historical integrity:** referenced master data is archived/deactivated, not deleted; confirmed financial records and audit history are not deleted.
9. **Transaction reliability:** no false success, duplicate processing, or document issuance before database persistence.
10. **Legal uncertainty:** retention, minimum age, consumer policy, and statutory obligations remain subject to validation; do not turn assumptions into approved policy.

## 22. P0/P1 decision preservation register

This revision preserves the previously approved P0/P1 decisions. The following summary is an index, not a replacement for the detailed rules above.

### P0 decisions preserved

- P0-01: Regular Bus minimum passenger count does not automatically cancel a departure; customer choice applies if Carmada proposes cancellation.
- P0-02: Pre-service Car Rental With Driver booking change workflow as detailed in Section 10.1: customer and Admin review/confirm old-vs-new summary; when price increases, the difference is due within 2 hours from approval and notification; timely proof upload pauses the timer during Admin verification; timeout cancels only the change request and leaves the original booking effective; resource/document changes apply only after successful persistence. The detailed workflow is not automatically extended to other services.
- P0-03: Regular Bus online booking cutoff is 2 hours before scheduled departure. A new booking is rejected if there is insufficient time to complete the applicable payment window before departure. A timely proof upload pauses the payment timer during Admin verification; unpaid timeout expires the booking and releases the seat after expiry is effective.
- P0-04: Partial Regular Bus seat cancellation with proportional payment allocation and refund applied only to cancelled-seat allocation.
- P0-05: Regular Bus reschedule with new seat selection and atomic seat replacement; old seat remains held until success.
- P0-06: Refund processing SLA maximum 7 business days from Admin approval.
- P0-07: Ordinary customer cancellation after service start does not automatically refund; used portion remains payable, unused portion is reviewed by Admin under the applicable terms, and Carmada-caused inability to provide the service may trigger a 100% refund if the customer elects cancellation. Emergencies/force majeure are reviewed and documented; no arbitrary penalty without an agreed contractual basis.
- P0-01 through P0-07 are the approved P0 decision set. Their detailed rules are represented in Sections 6–8 and 10–11; the index above identifies the approved decision scope without replacing those operative rules.

### P1 decisions preserved

- P1-01: Centralized per-vehicle/service tariffs, snapshots for existing bookings, and tariff history.
- P1-02: Charter 1–3 day packages, extra-day pricing beyond 3 days, mileage cap/excess-km configuration, and Admin-configurable maximum duration.
- P1-03: Charter final settlement after trip, itemized package/km/approved actual costs minus payments received.
- P1-04: Rental arrival/check-in, identity check, inspection, odometer/fuel/condition/photo recording, and service activation.
- P1-05: Configurable operational buffer for both vehicles and Drivers, applied to booking and change checks.
- P1-06: Separation of public fleet catalog, booking availability, and Admin operational dashboard.
- P1-07: Data retention by category and operational/legal need; exact values remain TBD/subject to validation.
- P1-08: Self-Drive age configurable/TBD, valid identity, active SIM A, matching driver identity, and manual Admin approval before handover.
- P1-09 (Private Bus Charter): Additional-cost category/reason/amount/supporting evidence where available, explicit customer approval for unexpected costs regardless of amount, Admin note, and paid/outstanding status; customer silence is not consent. Safety emergencies are handled first and documented afterward. This approved scope is not automatically extended to the other three services.
- P1-10: Admin re-authentication by password after action summary for high-risk actions; backend validation, failed attempt cancellation/logging, and no re-auth for ordinary viewing/search/non-critical notes.

## 23. Decision-to-rule traceability index

This index maps the approved decision IDs to their operative sections. A decision ID must remain traceable through PRD requirements, implementation tasks, and test cases. If a scope is not explicitly approved, it must not be inferred from a similarly named rule in another service.

| Decision ID | Approved subject / scope | Operative section(s) |
|---|---|---|
| P0-01 | Regular Bus low-passenger handling and customer choice if Carmada proposes cancellation | 7.4, 22 |
| P0-02 | Pre-service Car Rental With Driver change workflow and higher-price difference deadline | 10.1, 22 |
| P0-03 | Regular Bus two-hour pre-departure booking cutoff and payment timer | 6.3, 8.1, 22 |
| P0-04 | Regular Bus partial-seat cancellation and proportional payment allocation | 5.2, 7.2, 8.1, 22 |
| P0-05 | Regular Bus reschedule, new seat selection, atomic seat swap | 8.3, 15, 22 |
| P0-06 | Refund SLA, all four services, maximum 7 business days after Admin approval | 7.6, 22 |
| P0-07 | Cancellation after service start; Carmada-fault remedy; force majeure review | 7.4–7.5, 22 |
| P1-01 | Central tariff management, snapshots, tariff history | 5.1, 17, 22 |
| P1-02 | Charter packages, extra days, mileage cap/excess km, maximum duration | 5.3, 9.2, 17, 22 |
| P1-03 | Charter post-trip itemized final settlement | 6.6, 9.4, 22 |
| P1-04 | Rental arrival/check-in, identity check, inspection, service activation | 10, 11.3, 22 |
| P1-05 | Vehicle and Driver operational buffer/global schedule checks | 12.5, 17, 22 |
| P1-06 | Public catalog vs booking availability vs Admin dashboard | 12.2, 19, 22 |
| P1-07 | Data retention by category and legal/operational need | 16, 23, 22 |
| P1-08 | Self-Drive eligibility, identity/SIM A, Admin verification | 11.1–11.2, 17, 22 |
| P1-09 | Additional-cost approval policy for Private Bus Charter only | 9.3–9.4, 20, 22 |
| P1-10 | Admin password re-authentication for high-risk actions | 4.2, 20, 22 |

## 24. Open questions / Needs Validation

These items are intentionally not resolved by this final baseline and remain configurable or subject to validation:

- Exact Self-Drive minimum age and legal eligibility details.
- Final charter package tariffs, mileage caps, excess-km tariffs, and maximum duration.
- Final car rental tariffs and any operational package configuration.
- Exact baggage limits per vehicle.
- Data retention periods by category and the applicable legal basis/deadlines.
- Final legal review of customer terms, cancellation/refund, electronic consent/contracts, consumer protection, privacy, and accounting/tax obligations.
- Any additional values explicitly marked TBD/configurable in Section 17.

## 25. Final revision notes and changelog

### v1.2.1 inherited corrective changes

- Corrected the cancellation rule to preserve the previously approved uniform 75%/50%/0% customer-cancellation tiers across all four services, with service-specific time anchors and refund calculated from payments actually received.
- Corrected P0-02 higher-price change handling: original booking remains active while difference is paid; timeout cancels the change request, not the original booking.
- Explicitly separated Self-Drive document-verification timer and payment timer, including proof-upload pause during payment verification.
- Expanded P1-10 high-risk re-authentication scope and required backend password validation, cancellation/logging on failure, and no password logging.
- Resolved P1-06 visibility conflict: public catalog shows static published vehicle information; dynamic availability belongs to booking flow; full operational statuses belong to Admin.
- Clarified Charter odometer-based settlement, itemized final statement, actual costs, explicit approval for unexpected charges, and emergency documentation.
- Clarified With Driver full payment before service start and package-based overtime calculation.
- Consolidated vehicle/Driver global scheduling and operational buffer rules.
- Added/clarified historical master-data retention, audit history, fleet inspection/fitness, replacement validation, stale Admin edit handling, UTC/WIB, and database-failure safeguards.
- Marked unsupported or unresolved retention/legal/configuration values as TBD/Needs Validation instead of treating assumptions as approved fixed values.
- Preserved approved P0/P1 decisions; no approved decision is intentionally changed by this revision.

### Version history

- **v1.0:** Initial business-rule consolidation.
- **v1.1:** P0 decision additions and cross-service organization.
- **v1.2:** P1 integration, status/service matrices, catalog separation, configurable values, and risk audit. Preserved unchanged as archive/draft.
- **v1.2.1:** Corrective revision; retained as an intermediate review version. Does not overwrite the archived v1.2 file.
- **v1.3:** Final consolidated baseline; clarifies pending-payment resource holds, records P0-03 explicitly, scopes P1-09 to Private Bus Charter, and adds decision-to-rule traceability. Does not overwrite v1.2 or v1.2.1.

---

**Document status:** v1.3.5 FINAL baseline for downstream project artifacts. This revision preserves v1.3.3 and incorporates the approved DEC-043 Charter extra-day billing clarification and DEC-044 public-tracking lockout duration. Open values and legal-validation items remain explicitly marked TBD/Needs Validation and are not blockers to drafting the PRD.  
**Next stage:** PRD development, then workflow/use cases, architecture, ERD/database design, and implementation planning.  
**Archive rule:** Keep `CARMADA_BUSINESS_RULES_MASTER_v1.2.md` unchanged and retain `CARMADA_BUSINESS_RULES_MASTER_v1.2.1.md` as the intermediate corrective revision. Keep `CARMADA_BUSINESS_RULES_MASTER_v1.3.3_FINAL.md` and `CARMADA_BUSINESS_RULES_MASTER_v1.3.4_FINAL.md` unchanged as prior approved baselines and save this revision as `CARMADA_BUSINESS_RULES_MASTER_v1.3.5_FINAL.md`.
