# Step 1.2 — Requirements Analysis (Canonical)

**Project:** Railway Ticket Booking System (Bangladesh Railway-inspired)  
**Document status:** Approved baseline for requirements analysis; design/implementation not started  
**Last updated:** 2026-12-07  
**Scope of this document:** Persist owner-approved Step 1.2 decisions and carry forward consistent Step 1.1 baseline decisions. This document does **not** invent railway, refund, cancellation, rescheduling, pricing, or identity policies.

---

## 1. Document Purpose and Rules

- This is the canonical requirements document for Step 1.2.
- **Confirmed** items are owner-approved decisions.
- **Pending** items require owner approval before design/implementation decisions are finalized.
- **Assumptions** are labeled working assumptions only; they are not decisions.
- No source code, package installation, or architecture design is authorized by this document.

---

## 2. Confirmed Baseline (Approved)

| ID | Decision | Status |
|---|---|---|
| B-01 | Standalone Bangladesh Railway-inspired ticket booking platform. | Confirmed |
| B-02 | Synthetic/admin-managed railway data only; no official Bangladesh Railway API or live integration. | Confirmed |
| B-03 | Single railway operator. | Confirmed |
| B-04 | Two roles: **Passenger** and **Admin**. | Confirmed |
| B-05 | Production-oriented architecture. | Confirmed |
| B-06 | Segment-aware seat inventory. | Confirmed |
| B-07 | English initially; Bangla-ready architecture (externalized/localizable UI structure; no full Bangla translation required now). | Confirmed |
| B-08 | Independent branding; no official Bangladesh Railway branding, logo, or marks. | Confirmed |
| B-09 | Sandbox/development payments use SSLCommerz Sandbox; no real money is collected. | Confirmed |

---

## 3. Confirmed MVP Requirements

### 3.1 Product Capabilities (MVP)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| MVP-01 | Passenger can search trains/journeys. | Must | Confirmed |
| MVP-02 | System provides segment-aware seat availability for the requested journey segments. | Must | Confirmed |
| MVP-03 | Passenger can select seats manually or use automatic seat selection. | Must | Confirmed |
| MVP-04 | System creates a temporary seat reservation (hold) for exactly **15 minutes**. | Must | Confirmed |
| MVP-05 | Core SSLCommerz integration is included (Sandbox in development). | Must | Confirmed |
| MVP-06 | Server-side payment verification and IPN handling are included. | Must | Confirmed |
| MVP-07 | Booking/payment state management is included. | Must | Confirmed |
| MVP-08 | Basic booking confirmation page is provided. | Must | Confirmed |
| MVP-09 | Booking reference is the initial ticket artifact. | Must | Confirmed |
| MVP-10 | Essential payment and booking security controls are included. | Must | Confirmed |
| MVP-11 | Admin can manage synthetic/demo master data needed for operation (stations/routes/segments/trains/schedules/fares/seat maps/users as applicable to design). | Must | Confirmed (scope carried forward) |
| MVP-12 | System prevents double booking and duplicate ticket issuance. | Must | Confirmed |

### 3.2 Booking, Hold, and Inventory Rules (MVP)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| BK-01 | Temporary seat reservation lasts exactly **15 minutes**. | Must | Confirmed |
| BK-02 | Hold expiration is controlled by the backend (server time). | Must | Confirmed |
| BK-03 | Held seats cannot be booked by other customers. | Must | Confirmed |
| BK-04 | Unpaid expired bookings release their seats. | Must | Confirmed |
| BK-05 | Customer must complete the payment process within the 15-minute window. Payment must be completed on or before the booking's 15-minute expiry. | Must | Confirmed |
| BK-06 | If payment is unresolved at the 15-minute deadline, protect inventory temporarily while reconciliation occurs. Do not release the seat until a terminal outcome or reconciliation deadline is reached. | Must | Confirmed |
| BK-07 | Segment-aware seat conflict detection is required. No seat may be double-booked for overlapping segments of the same run/date. | Must | Confirmed |
| BK-08 | Partial-route reuse is deferred (not an MVP selling capability). | Must | Confirmed |
| BK-09 | Booking modification/rescheduling is deferred; no modification flow in MVP. | Must | Confirmed |

### 3.3 Payment and Verification Rules (MVP)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| PAY-01 | SSLCommerz is the selected payment gateway. | Must | Confirmed |
| PAY-02 | Use SSLCommerz Sandbox during development. | Must | Confirmed |
| PAY-03 | Backend initiates payment and creates the hosted checkout session. | Must | Confirmed |
| PAY-04 | Server records transaction initiation and the gateway transaction ID. | Must | Confirmed |
| PAY-05 | Never trust frontend payment success redirects. | Must | Confirmed |
| PAY-06 | Verify payment server-side before confirming a booking. | Must | Confirmed |
| PAY-07 | Handle success, failure, cancellation, and pending payment outcomes. | Must | Confirmed |
| PAY-08 | Duplicate callbacks/IPN/validation notifications must be handled idempotently. | Must | Confirmed |
| PAY-09 | Delayed gateway notifications must be reconciled safely. | Must | Confirmed |
| PAY-10 | A delayed notification alone does not prove that payment was late. | Must | Confirmed |
| PAY-11 | **Payment deadline business rule (CONFIRMED):** SSLCommerz server-side verified `tran_date` is the authoritative payment completion-time evidence. Payment must be completed on or before the booking's 15-minute expiry. Frontend redirect time must not be used as proof. | Must | Confirmed (owner-approved) |
| PAY-12 | If payment is completed on or before the booking's 15-minute expiry per SSLCommerz-verified `tran_date` but verification/notification arrives later, the booking remains eligible for acceptance after safe server-side verification/reconciliation. | Must | Confirmed |
| PAY-13 | Reconciliation deadline is configurable. | Must | Confirmed |
| PAY-14 | Prevent duplicate ticket issuance for the same successful payment/booking outcome. | Must | Confirmed |

### 3.4 Security and Integrity (MVP, Mandatory)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| SEC-01 | Server-side payment verification is mandatory for booking confirmation. | Must | Confirmed |
| SEC-02 | Transaction integrity controls are mandatory (no partial/duplicate confirmation). | Must | Confirmed |
| SEC-03 | Idempotency controls are mandatory for callbacks, IPN, and verification processing. | Must | Confirmed |
| SEC-04 | Error handling for success/failure/cancel/pending/unresolved outcomes is mandatory. | Must | Confirmed |
| SEC-05 | Store expected booking/payment amount and currency server-side; verification must compare gateway-reported values before confirming. | Must | Confirmed (required control) |
| SEC-06 | Use server UTC timestamps for hold expiry, verification, and reconciliation decisions; do not trust client time. | Must | Confirmed (required control) |
| SEC-07 | Keep SSLCommerz credentials and secrets server-side only (environment/config), never in frontend code. | Must | Confirmed (required control) |
| SEC-08 | Do not store real NID or real sensitive personal identity documents. | Must | Confirmed |
| SEC-09 | Every booking/payment path must end in a terminal, auditable outcome or a reconciliation-protected non-terminal state. | Must | Confirmed (required control) |

---

## 4. Out of Scope (Current Project)

The following are explicitly out of scope for the current implementation:

| ID | Out-of-scope item | Status |
|---|---|---|
| OOS-01 | Official Bangladesh Railway API/data integration, live PNR, or live operator systems. | Confirmed out of scope |
| OOS-02 | Real payment collection/refunds through production money movement. | Confirmed out of scope |
| OOS-03 | Real NID verification or storage of real identity documents/NID numbers. | Confirmed out of scope |
| OOS-04 | Booking modification/rescheduling flow. | Confirmed out of scope |
| OOS-05 | Partial-route reuse/complementary-segment resale. | Confirmed out of scope |
| OOS-06 | Full Bangla translation/localized content delivery (architecture readiness only). | Confirmed out of scope |
| OOS-07 | Official Bangladesh Railway branding or affiliated identity. | Confirmed out of scope |
| OOS-08 | Vendor settlement and payout facilities. | Confirmed out of scope (future) |
| OOS-09 | Advanced refund management interface and refund-policy execution beyond approved MVP rules. | Confirmed out of scope (future/blocked) |

---

## 5. Future Enhancements (Do Not Implement Now)

| ID | Future enhancement | Notes |
|---|---|---|
| FUT-01 | Advanced payment history and analytics. | Owner-approved future scope. |
| FUT-02 | Downloadable receipts. | Owner-approved future scope. |
| FUT-03 | Advanced refund management interface. | Owner-approved future scope; refund business rules are not approved. |
| FUT-04 | Financial dashboards. | Owner-approved future scope. |
| FUT-05 | CSV/export reports. | Previously identified future scope; keep deferred unless re-approved for MVP. |
| FUT-06 | Advanced audit-log interface. | Previously identified future scope; audit-safe records remain mandatory now. |
| FUT-07 | Vendor settlement and payout facilities. | Owner-approved future scope. |
| FUT-08 | Rich ticket artifact (PDF/QR) and validation workflow. | Pending product decision; not MVP unless approved. |

---

## 6. Pending Decisions and Technical Questions (PENDING)

These items are unresolved. They must not be silently decided during implementation.

### 6.1 Business/Policy Decisions (PENDING)

| ID | Pending decision | Why it matters |
|---|---|---|
| PEND-BIZ-01 | Cancellation policy (allowed in MVP or not; windows/fees/eligibility). | No cancellation rule may be assumed. |
| PEND-BIZ-02 | Refund policy (if any): triggers, amounts, timing, eligibility. | No refund rule may be assumed. |
| PEND-BIZ-03 | Rescheduling/modification policy (future constraints, if any). | Avoids accidental policy invention. |
| PEND-BIZ-04 | No-show/late-arrival handling. | May affect booking lifecycle states. |
| PEND-BIZ-05 | Passenger identity fields required for booking/checkout and whether simulated identity verification is required before checkout/ticket issuance. | Affects data contract and UX. |
| PEND-BIZ-06 | Fare model (flat/per-segment/class-based or other approved rule). | Needed for expected amount and pricing display. |
| PEND-BIZ-07 | Ticket validation policy/workflow (who validates, whether validation exists in MVP). | May introduce role/workflow gap. |

### 6.2 Payment/Booking Technical Decisions (PENDING)

| ID | Pending decision | Why it matters |
|---|---|---|
| PEND-TECH-01 | Technical details for applying the confirmed `tran_date` deadline rule: timezone normalization, timestamp parsing/validation, missing or ambiguous timestamps, and gateway timestamp reliability verification. (Business rule is confirmed: SSLCommerz server-side verified `tran_date` is authoritative; payment must be completed on or before the booking's 15-minute expiry.) | Must align hold rule, delayed notifications, and reconciliation. |
| PEND-TECH-02 | Configurable reconciliation deadline value/default (duration). | Controls inventory protection window. |
| PEND-TECH-03 | Retry policy after fail/cancel within hold (allowed? same booking/hold? new gateway tran_id?). | Affects attempt model and UX. |
| PEND-TECH-04 | Terminal outcome when reconciliation deadline expires with no verified success (e.g., failed/expired-unresolved + seat release). | Prevents inventory lock leakage. |
| PEND-TECH-05 | Admin manual reconciliation/override authority and required audit record. | Operational governance and abuse prevention. |
| PEND-TECH-06 | Booking/payment state-machine names and allowed transitions. | Required for idempotency, recovery, and testing. |
| PEND-TECH-07 | Idempotency key scope (booking ID + tran_id/val_id/callback fingerprint) and conflict rules for repeated callbacks with different statuses. | Prevents duplicate/conflicting confirmation. |
| PEND-TECH-08 | Reconciliation job cadence/trigger and failure handling when SSLCommerz validation is unavailable. | Needed for pending/unresolved recovery. |
| PEND-TECH-09 | Auto-assignment rule details (preferences, group seating, fallback, override/priority behavior). Manual + automatic seat selection is CONFIRMED in MVP scope; only these rule details are pending. | Scope and UX/assignment behavior. |
| PEND-TECH-10 | Minimum booking confirmation/ticket data fields (booking reference, passenger, journey, seat, amount, verification status, timestamps). | Needed for confirmation page and support. |

### 6.3 Carry-Forward Technical/Product Questions (PENDING)

| ID | Pending decision | Why it matters |
|---|---|---|
| PEND-CF-01 | Inventory model details: station sequence, direction, boarding/alighting rules, uniqueness keys for run/date/coach/seat/segment. | Blocks schema and availability logic. |
| PEND-CF-02 | Reuse semantics after deferment is lifted (if ever): trip-level lock vs complementary-segment resale. | Impacts future segment model. |
| PEND-CF-03 | Auto-assignment rule details (preferences, group seating, fallback, override). Manual + automatic seat selection is CONFIRMED in MVP; these details remain pending. | Affects AC/UX. |
| PEND-CF-04 | Admin governance (who can override, audit retention, approval authority). | Affects admin design. |
| PEND-CF-05 | Bangla-readiness depth (UI only vs tickets/receipts/PDF/notifications). | Affects i18n scope. |
| PEND-CF-06 | Non-functional targets (concurrency/load/performance/availability). | Affects architecture sign-off. |

---

## 7. Edge Cases and Required Handling (MVP)

| Case | Required handling |
|---|---|
| Two users attempt the last seat at once | Only one booking may hold/confirm the seat; other receives conflict/unavailable result. |
| Hold expires with no payment initiation/verified in-window payment | Seat is released (subject to normal expiry flow). |
| Payment completed on/before expiry but verification delayed past 15 minutes | Do not reject solely because notification is late; use SSLCommerz-verified `tran_date` and server-side verification/reconciliation. |
| Payment unresolved at 15-minute deadline | Protect inventory temporarily; place/keep in reconciliation-protected state until terminal outcome or configured reconciliation deadline. |
| Duplicate IPN/callback/validation response | Process idempotently; no duplicate confirmation or ticket issuance. |
| Conflicting callback statuses | Do not overwrite a verified terminal success with an untrusted later conflicting signal; resolve via server-side validation/reconciliation rules (detailed rule pending). |
| Frontend shows success but server verification fails/pending | Booking is not confirmed until server-side verification succeeds. |
| SSLCommerz amount/currency mismatches booking | Reject confirmation; mark for failure/review per approved state rules. |
| Gateway unavailable during validation | Keep unresolved booking in safe pending/reconciliation path; retry reconciliation per approved rules. |

---

## 8. Acceptance Criteria (Requirements-Level)

- **AC-R01:** A 15-minute backend-controlled hold is created for selected seats and blocks other customers.
- **AC-R02:** A booking is confirmed only after server-side SSLCommerz verification succeeds.
- **AC-R03:** Frontend redirect/callback UI is never treated as payment proof.
- **AC-R04:** Success, failure, cancellation, and pending outcomes are representable and handled.
- **AC-R05:** Duplicate IPN/callback/validation events do not create duplicate confirmations or tickets.
- **AC-R06:** If unresolved at the 15-minute deadline, inventory is protected temporarily during reconciliation.
- **AC-R07:** A delayed notification alone does not prove late payment; SSLCommerz-verified `tran_date` is the authoritative payment completion-time evidence, and payment must be completed on or before the booking's 15-minute expiry.
- **AC-R08:** No double booking is possible for overlapping segment occupancy on the same seat/run/date.
- **AC-R09:** Basic confirmation page shows booking reference and verification-aware booking status.
- **AC-R10:** No out-of-scope/future feature is implemented as part of MVP unless explicitly approved.

---

## 9. Assumptions (Labeled, Not Decisions)

| ID | Assumption | Status |
|---|---|---|
| ASM-01 | Technical handling of the confirmed `tran_date` deadline rule (timezone normalization, timestamp parsing/validation, missing/ambiguous timestamps, gateway timestamp reliability verification) is pending; business rule is confirmed. | Assumption |
| ASM-02 | Booking reference is a unique internal system reference, not an official railway ticket number. | Assumption |
| ASM-03 | A basic confirmation page is sufficient for MVP; no downloadable PDF/QR ticket is required. | Assumption |
| ASM-04 | SSLCommerz Sandbox supports the needed redirect/validation/IPN behaviors for development testing. | Assumption |
| ASM-05 | Audit-safe records are stored for booking/payment state changes, but an advanced audit-log UI is future scope. | Assumption |

---

## 10. Approval / Next-Step Gate

- This document captures approved Step 1.2 requirements and explicitly marks unresolved items as **PENDING**.
- **No architecture design or implementation may begin by implication from this document** until the owner reviews it and approves the next stage.
- Pending decisions in Section 6 must be resolved before the affected design/implementation work is finalized.
