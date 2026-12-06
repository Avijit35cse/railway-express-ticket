# Step 1.3 â€” System Architecture Design (Proposed)

**Project:** Railway Ticket Booking System (Bangladesh Railway-inspired)  
**Status:** Proposed architecture for owner review (no implementation started)  
**Based on:** `docs/requirements/step-1.2-requirements.md` (approved baseline)  
**Date:** 2026-12-07 (updated)

## 0. Architecture Principles and Traceability

- **Follow confirmed requirements exactly.** No refund/cancellation/rescheduling/fare/identity policy is invented.
- **Correctness over convenience:** inventory and payment confirmation are server-authoritative.
- **Security boundary:** browser is untrusted for payment outcome, time, seat ownership, user identity, and role.
- **Maintainability:** separate client/server applications with a modular monolith backend; split only when measured need exists.
- **Traceability:** key sections reference requirement IDs (`B-*`, `MVP-*`, `BK-*`, `PAY-*`, `SEC-*`, `PEND-*`).

**Labels used:** **Confirmed** = owner-approved requirement/decision. **Recommendation** = architect proposal. **Assumption** = working assumption. **PENDING** = owner decision required.

---

## 1. Approved Technology Stack (Confirmed)

| Layer | Approved choice | Justification / responsibility | Notes |
|---|---|---|---|
| Frontend | Next.js + TypeScript + Tailwind CSS | App Router/React UI for search, seat selection, hold countdown, checkout, confirmation; TypeScript for DTO/state safety; Tailwind for consistent English-first UI with locale-ready structure (`B-07`). | Separate client application. |
| Backend | Express.js + TypeScript | REST API modular monolith; clear route/controller/service/repository boundaries; middleware for auth, validation, errors, idempotency, logging. | Separate server application. |
| Database | MongoDB (replica set) | Document model for catalog/bookings/payments/audit snapshots; replica set required for multi-document transactions used by hold/confirm flows. | Source of truth. |
| Authentication | Better Auth | Authentication authority for session/login lifecycle; role-aware access control enforced server-side. | See Section 8 for secure Next.js/Express integration. |
| Architecture | Separate client/server applications; modular monolith backend | Keeps UI and API deployable independently while preserving simple transactional boundaries in one backend codebase. | No microservices in MVP. |
| Payment | SSLCommerz Sandbox (development) | Hosted checkout, server-side validation, IPN handling (`PAY-01..14`). | Production gateway config is deployment concern; no real money in scope. |

**Confirmed stack alignment:** The approved stack above is used consistently throughout this document.

---

## 2. High-Level System Architecture

```text
[Passenger/Admin Browser]
        | HTTPS
        v
[Next.js App (TypeScript/Tailwind)]
  - UI pages/components
  - Better Auth client flows
  - Calls backend REST API with session credentials/cookies
        |
        v
[Reverse Proxy / TLS / rate limit]
        |
        v
[Express.js + TypeScript API (Modular Monolith)]
  |- Auth/session verification adapter (Better Auth-aware)
  |- RBAC middleware (Passenger/Admin)
  |- Catalog/Search module
  |- Inventory/Hold module  <---- critical section
  |- Booking module
  |- Payment/SSLCommerz module
  |- Reconciliation/Expiry jobs
  |- Admin module
  |- Audit/Logging module
        |                         \
        | MongoDB (replica set)    \ HTTPS server-to-server
        v                           v
[Collections + transactions]     [SSLCommerz Sandbox API]
                                        |
                             IPN/redirect callbacks (untrusted signals)
                                        v
                               [Express callback endpoints]
```

### Component Responsibilities

| Component | Responsibility | Key requirements |
|---|---|---|
| Next.js frontend | Search, seat selection (manual/auto), hold countdown display, checkout initiation, confirmation/status polling. Never confirms payment; never supplies trusted role/user ID. | MVP-01..04, MVP-08, B-07, SEC-01 |
| Express API | All business rules, state transitions, authorization, payment verification, reconciliation. | MVP-05..07, BK-*, PAY-*, SEC-* |
| Better Auth integration | Authenticates users and manages sessions. Backend resolves trusted identity/role from session. | B-04, SEC-07 |
| Inventory/Hold service | Atomic seat hold creation, expiry, conflict prevention, seat release rules. | BK-01..08, MVP-12, SEC-02 |
| Booking service | Booking lifecycle, booking reference, confirmation record, status reads. | MVP-07..09, SEC-09 |
| Payment service | Create SSLCommerz session, store initiation/tran_id, verify server-side, treat redirect/IPN as untrusted. | PAY-01..14 |
| Reconciliation/expiry jobs | Expire unpaid holds; protect unresolved payments; reconcile pending outcomes. | BK-02, BK-04, BK-06, PAY-09 |
| Audit/logging | Append-only audit events, structured logs, correlation IDs. | SEC-04, SEC-09, ASM-05 |
| MongoDB | Persistent source of truth for catalog, holds, bookings, payments, audit records. | SEC-02, AC-R08 |

---

## 3. Frontend / Backend Module Structure

### 3.1 Frontend (Next.js, Recommendation)

```text
client/
  src/
    app/                  # Next.js routes/layouts/providers
    features/
      auth/               # login/register/session UI
      search/             # journey search
      booking/            # seat map, manual/auto selection, hold timer
      payment/            # checkout handoff, return/pending pages
      confirmation/       # booking reference + verification-aware status
      admin/              # catalog/ops screens (basic)
    components/           # shared UI
    lib/
      api-client/         # typed fetch wrapper, error normalization
      auth/               # Better Auth client helpers
      i18n/               # en locale now, Bangla-ready keys
      time/               # server-time based countdown display
    types/                # shared DTO/view types
```

**Responsibilities**
- Hold countdown uses server `expiresAt` (UTC) for display only; expiry authority is backend.
- Payment return pages poll backend booking/payment status; redirect query params never mark a booking paid (`PAY-05`).
- Manual and automatic seat selection are both available in MVP (`MVP-03`); auto-assignment rule details remain PENDING (`PEND-TECH-09`, `PEND-CF-03`).
- Frontend may send selected seats/booking intent, but never trusted `userId`, `role`, price, or payment status.

### 3.2 Backend (Express.js Modular Monolith, Recommendation)

```text
server/
  src/
    app.ts                # express app wiring
    server.ts             # bootstrap
    config/               # env validation
    middleware/           # auth, rbac, validation, errors, request-id
    modules/
      auth/               # Better Auth integration/session verification
      users/
      catalog/            # stations/routes/trains/schedules/seats
      inventory/          # availability, holds, concurrency control
      bookings/
      payments/           # sslcommerz client, init, ipn, validation
      reconciliation/     # expiry/reconcile jobs
      admin/
      audit/
    shared/
      db/                 # mongo client, transaction helpers
      utils/              # time, money, ids, idempotency
      types/
```

**Boundary rule:** routes/controllers are thin; services enforce state transitions; repositories/DB helpers perform conditional atomic writes. Only inventory/payment services mutate hold/payment/booking-confirmation state.

---

## 4. MongoDB Collection Design and Relationships (Recommendation)

> Logical design only. All money stored as integer minor units or Decimal128 with currency; never float.

| Collection | Purpose | Key fields (logical) | Key indexes / constraints |
|---|---|---|---|
| `users` | Passenger/Admin accounts | `_id`, role (`PASSENGER`/`ADMIN`), name, email/phone, status, createdAt | unique email/phone per approved rule (PENDING), role index |
| `better_auth_*` (or equivalent) | Better Auth-managed auth/session records | session token/id, userId, expiresAt, provider/account data as required by Better Auth | per Better Auth schema; unique session/token identifiers |
| `stations` | Synthetic stations | `_id`, code, name, active | unique `code` |
| `routes` | Route template | `_id`, name, stationSequence[] | name index |
| `trains` | Train metadata | `_id`, code, name, active | unique `code` |
| `schedules` | Run/date instance | `_id`, trainId, routeId, serviceDate, departureTime, status | unique (`trainId`,`routeId`,`serviceDate`) |
| `seat_inventory` | Sellable seats per run | `_id`, scheduleId, coach, seatNumber, class, status | unique (`scheduleId`,`coach`,`seatNumber`) |
| `seat_holds` | Hold/occupancy guard records | `_id`, bookingId, scheduleId, seatId, fromStopOrder, toStopOrder, holdExpiresAt, status, protectedUntil | see Section 5.4 |
| `bookings` | Booking lifecycle | `_id`, bookingRef, userId, scheduleId, fromStopOrder, toStopOrder, seatIds[], passengerSnapshot, amountMinor, currency, status, holdExpiresAt, reconciliationDeadlineAt, createdAt | unique `bookingRef`; index (`userId`,`createdAt`) |
| `payment_attempts` | Gateway attempts | `_id`, bookingId, tranId, sessionKey, amountMinor, currency, status, initiatedAt, gatewaySessionRef | unique `tranId`; index (`bookingId`,`createdAt`) |
| `payment_verifications` | Server-side validation/IPN evidence | `_id`, bookingId, tranId, valId, verifiedTranDateRaw, verifiedTranDateUtc, gatewayStatus, amountMinor, currency, rawPayloadHash, result, verifiedAt | dedupe unique/fingerprint index (PEND-TECH-07) |
| `idempotency_keys` | Callback/reconciliation dedupe | `_id`, scope, key, requestHash, status, responseSnapshot, createdAt | unique (`scope`,`key`) |
| `audit_logs` | Append-only audit events | `_id`, actorType, actorUserId, action, entityType, entityId, before/after summary, metadata, createdAt | index (`entityType`,`entityId`,`createdAt`) |

### Relationships (logical)

- `schedule` belongs to `train` + `route`.
- `seat_inventory` belongs to `schedule`.
- `booking` belongs to trusted `userId` + `schedule` and references selected seats.
- `seat_holds` are one row per reserved seat per booking/schedule (recommended for atomic uniqueness guards).
- `payment_attempt` belongs to `booking`; multiple attempts only if approved (`PEND-TECH-03`).
- `payment_verifications` belong to booking/payment attempt.
- `audit_logs` reference any entity.

### Segment Model (Recommendation; details PENDING)

**PENDING:** exact station sequence/boarding-alighting rules/keys (`PEND-CF-01`).

**Recommended logical model:**
- Route has ordered stops: `stopOrder` 1..N.
- Requested journey is `[fromStopOrder, toStopOrder)`.
- Occupancy stores `scheduleId`, `seatId`, `fromStopOrder`, `toStopOrder`, `status`.
- Segment overlap exists when same `scheduleId` + `seatId` is active and `req.from < occ.to && occ.from < req.to` (`BK-07`, AC-R08).

---

## 5. Atomic Seat Concurrency, Trip-Level Exclusivity, Hold/Reconciliation, and MongoDB Strategy

### 5.1 Atomic Seat Concurrency Prevention (Strengthened)

**Goal:** exactly one active winner for a contested seat (`MVP-12`, `BK-03`, `BK-07`, `SEC-02`).

**Recommended write path (single transaction):**
1. **Authenticate and derive trusted user** from Better Auth server-side session verification (Section 8.1). Ignore any client-supplied userId/role.
2. **Validate request**: schedule exists, seats belong to schedule, requested segment valid, mode is manual or automatic.
3. **Start MongoDB transaction** (replica set required).
4. **Load candidate seats** and compute assignment for auto mode deterministically (details PENDING).
5. **Check active occupancy guards** for each candidate seat (`seat_holds` active guard rows) for same `scheduleId`.
6. **Insert booking** as `HELD` with server-calculated `holdExpiresAt = nowUtc + 15 minutes`, bookingRef, expected amount/currency.
7. **Insert one `seat_holds` row per seat** with `status='ACTIVE_HOLD'`, `activeGuard=true`, same `holdExpiresAt`, `protectedUntil=null`. Unique partial index makes concurrent conflicting insert fail.
8. **Insert audit event** (`BOOKING_HELD`).
9. **Commit transaction**. On duplicate-key/write conflict, abort and return `409 SEAT_CONFLICT`.

**Why this is safe:**
- Seat conflict is enforced by DB uniqueness/conditional guards, not by read-then-write alone.
- Transaction ensures booking + hold rows are created together or not at all.
- All timestamps are server UTC (`SEC-06`).

### 5.2 Trip-Level Seat Exclusivity (Strengthened)

**Confirmed:** segment-aware conflict detection required; partial-route reuse deferred (`BK-07`, `BK-08`).

**MVP enforcement rule (Recommendation, explicit):**
- For MVP, an **active hold or confirmed/reconciliation-protected booking makes the seat exclusive for the entire schedule/trip instance** (same `scheduleId` + `seatId`).
- The system still stores `fromStopOrder`/`toStopOrder` on hold/booking records for future segment-aware reuse design.
- Any request that targets an already exclusive active seat returns conflict/unavailable, even if segments do not overlap.

**Why:** this satisfies "segment-aware seat inventory" correctness and "partial-route reuse deferred" without inventing resale policy. It prevents ambiguous sellability decisions before `PEND-CF-01/02` are resolved.

**PENDING:** if future product wants segment-level resale, `PEND-CF-02` must be approved and indexes/queries revised before implementation.

### 5.3 15-Minute Hold and Reconciliation Protection (Strengthened)

**Confirmed rules enforced:**
- Hold lasts exactly 15 minutes, backend-controlled (`BK-01`, `BK-02`).
- Customer must complete payment process within 15-minute window; payment must be completed on or before booking expiry (`BK-05`).
- SSLCommerz server-side verified `tran_date` is authoritative payment completion-time evidence (`PAY-11`).
- Unpaid expired bookings release seats (`BK-04`).
- Unresolved at 15-minute deadline => protect inventory temporarily while reconciliation occurs (`BK-06`).
- Delayed notification alone does not prove late payment (`PAY-10`, `PAY-12`).

**State/transition guard (Recommendation):**

| Condition | Allowed transition | Seat effect |
|---|---|---|
| Hold active, no payment attempt recorded, `nowUtc > holdExpiresAt` | `HELD -> EXPIRED` | Release seat holds atomically |
| Payment attempt initiated before expiry, gateway outcome unresolved at expiry | `HELD/PAYMENT_INITIATED/PENDING_VERIFICATION -> RECONCILIATION_PENDING` | **Do not release**; set `protectedUntil = reconciliationDeadlineAt` |
| Server-side verified success, verified `tran_date <= holdExpiresAt` | `PENDING/RECONCILIATION_PENDING -> CONFIRMED` | Convert hold to sold/confirmed occupancy atomically |
| Server-side verified failure/cancel | `PENDING/RECONCILIATION_PENDING -> FAILED/CANCELLED` | Release seat holds atomically |
| Reconciliation deadline reached with no verified success | `RECONCILIATION_PENDING -> FAILED_UNRESOLVED` (name PENDING) | Release seat holds atomically |

**Protected hold rule (Recommendation):** a hold row is releasable only when:
- `status == ACTIVE_HOLD' and holdExpiresAt <= nowUtc` and booking has no unresolved in-window payment/protection; OR
- booking is in reconciliation-protected state and `reconciliationDeadlineAt <= nowUtc` and no verified success exists.

**PENDING:** reconciliation deadline value/default (`PEND-TECH-02`), terminal unresolved name/behavior (`PEND-TECH-04`), retry policy (`PEND-TECH-03`), reconciliation cadence (`PEND-TECH-08`), exact "payment initiated" server event for protection (`PEND-TECH-01` technical handling only; business rule confirmed).

### 5.4 Active Seat Guard Lifecycle (Strengthened)

**Purpose:** the active seat guard is the DB-enforced lock that prevents double booking for a `scheduleId + seatId` while a booking is actively holding, reconciling, or confirmed.

**Lifecycle states (Recommendation):**
- `ACTIVE_HOLD` (`activeGuard=true`): created in hold transaction; blocks other bookings.
- `RECONCILIATION_PROTECTED` (`activeGuard=true`): unresolved at 15-minute deadline; blocks other bookings until terminal outcome.
- `SOLD_CONFIRMED` (`activeGuard=true`): verified successful payment confirmed; blocks other bookings for that trip instance (trip-level exclusivity).
- `RELEASED` (`activeGuard=false`, `releasedAt` set): terminal non-sold outcome; seat becomes available.
- `EXPIRED` (`activeGuard=false`, `expiredAt` set): unpaid hold expired with no protection; seat becomes available.

**Creation**
- Created only inside the MongoDB booking/seat-hold transaction (Section 5.1).
- Insert one row per seat with unique partial index on (`scheduleId`,`seatId`) where `activeGuard=true`.

**Retention / protection**
- `ACTIVE_HOLD` may remain past `holdExpiresAt` only when transitioned to `RECONCILIATION_PROTECTED`.
- `RECONCILIATION_PROTECTED` is retained until a server-side verified terminal outcome or reconciliation deadline expiry outcome is applied.
- `SOLD_CONFIRMED` is retained permanently for the schedule/trip instance (or until an explicitly approved future business action; no such policy invented).

**Safe release**
- Release is a conditional state transition inside a MongoDB transaction: only rows with `activeGuard=true` and booking-owned releasable status are updated to `RELEASED/EXPIRED` with `activeGuard=false`.
- Release never happens for `SOLD_CONFIRMED`.
- Release never happens for `RECONCILIATION_PROTECTED` unless reconciliation deadline/terminal negative outcome condition is satisfied.

**Expiry cleanup safety (required):**
- Expiry job query must target only `status='ACTIVE_HOLD'` AND `holdExpiresAt <= nowUtc` AND booking status is releasable (not `RECONCILIATION_PENDING`, not `CONFIRMED`).
- Expiry job must NOT match `RECONCILIATION_PROTECTED` or `SOLD_CONFIRMED` rows.
- Use conditional update: `updateMany({ bookingId, status:'ACTIVE_HOLD', activeGuard:true, holdExpiresAt:{ $lte: nowUtc } }, { $set:{ status:'EXPIRED', activeGuard:false, expiredAt: nowUtc } })` and only after booking transition `HELD -> EXPIRED` succeeds in same transaction.

**Confirmation**
- On verified success (`tran_date <= holdExpiresAt`): transaction updates booking to `CONFIRMED` and seat guards `ACTIVE_HOLD/RECONCILIATION_PROTECTED -> SOLD_CONFIRMED` with `activeGuard=true`.

### 5.5 MongoDB Transaction, Conditional-Write, and Index Strategy (Strengthened)

**Transaction requirement (Recommendation):** MongoDB replica set is required. Use transactions for multi-document invariants:
- create booking + seat hold rows;
- expire/release hold + update booking;
- protect unresolved hold at deadline (`RECONCILIATION_PENDING`) + retain guard;
- confirm booking + mark seat occupancy sold + record verification outcome;
- reconciliation terminal transition + seat release/protection update.

**No external calls inside DB transactions (required):**
- Never keep a MongoDB transaction open during SSLCommerz init/validation/IPN network calls or any other external HTTP call.
- Pattern: **DB transaction (create HELD booking + active guards) -> commit -> call SSLCommerz init API -> DB write(s) for attempt/session result**.

**Checkout-init failure after hold commit (explicit handling):**
- If SSLCommerz init fails/timeouts after hold commit, do **not** release seats immediately.
- Mark booking/payment attempt as `PAYMENT_INIT_NOT_CONFIRMED`/pending-init-failure state (name PENDING in `PEND-TECH-06`) with error details; keep hold active until normal 15-minute expiry unless a verified in-window payment later exists.
- Client may retry init while hold is still active; retries create a new payment attempt only if allowed by PENDING retry policy (`PEND-TECH-03`) and must reuse/target the same held booking.
- If no successful in-window payment is verified and no unresolved reconciliation protection applies, expiry job releases the hold at/after `holdExpiresAt`.

**Conditional writes (all critical transitions):**
- Booking confirmation: `updateOne({ _id, status: { $in: ['PENDING_VERIFICATION','RECONCILIATION_PENDING'] } }, { $set: { status:'CONFIRMED', confirmedAt,... } })`
- Expiry: `updateOne({ _id, status:'HELD', holdExpiresAt: { $lte: nowUtc }, reconciliationProtected: { $ne: true } }, { $set: { status:'EXPIRED' } })`
- Reconciliation protect: `updateOne({ _id, status: { $in: ['HELD','PAYMENT_INITIATED','PENDING_VERIFICATION'] }, holdExpiresAt: { $lte: nowUtc } }, { $set: { status:'RECONCILIATION_PENDING', reconciliationDeadlineAt } })`
- Hold release: `updateMany({ bookingId, status:{ $in:['ACTIVE_HOLD','RECONCILIATION_PROTECTED'] }, activeGuard:true }, { $set: { status:'RELEASED', activeGuard:false, releasedAt: nowUtc } })` only when booking transition to releasable terminal state succeeded.
- Confirm guards: `updateMany({ bookingId, status:{ $in:['ACTIVE_HOLD','RECONCILIATION_PROTECTED'] }, activeGuard:true }, { $set:{ status:'SOLD_CONFIRMED', activeGuard:true, confirmedAt: nowUtc } })`.
- Always check matched/modified counts; if zero, re-read state and return idempotent/no-op or conflict.

**Index strategy (Recommendation):**

| Collection | Index | Purpose |
|---|---|---|
| `seat_holds` | unique partial (`scheduleId`, `seatId`) where `activeGuard=true` | **Atomic trip-level exclusivity guard**: prevents two active/protected/sold guards for same seat/schedule. |
| `seat_holds` | (`scheduleId`, `status`, `holdExpiresAt`) | Expiry scans and availability checks. |
| `seat_holds` | (`bookingId`, `status`) | Booking reconciliation/release/confirm. |
| `bookings` | unique (`bookingRef`) | Booking reference lookup. |
| `bookings` | (`status`, `holdExpiresAt`) | Expiry/reconciliation workers. |
| `bookings` | (`status`, `reconciliationDeadlineAt`) | Reconciliation deadline worker. |
| `payment_attempts` | unique (`tranId`) | One gateway transaction ID per attempt; callback lookup. |
| `payment_attempts` | (`bookingId`, `createdAt`) | Attempt history. |
| `payment_verifications` | unique (`scopeKey`) or unique (`tranId`,`eventFingerprint`) (PENDING exact key) | Idempotent verification/IPN processing. |
| `idempotency_keys` | unique (`scope`,`key`) | Generic dedupe for callbacks/retries. |
| `audit_logs` | (`entityType`,`entityId`,`createdAt`) | Audit trail lookup. |
| `seat_inventory` | unique (`scheduleId`,`coach`,`seatNumber`) | Seat identity. |

**Implementation note (Recommendation):** `activeGuard` is set only for active/protected/sold occupancy states. Released/expired rows must not carry the active guard. Cleanup jobs must never clear guards except through the conditional releasable transitions above.

---

## 6. Booking and Payment State Machines (Proposed)

> State names are **Recommendation / PENDING approval** (`PEND-TECH-06`). Transitions must be atomic, conditional, and auditable.

### 6.1 Booking State Machine

```text
HELD
  -> PAYMENT_INITIATED            (server created SSLCommerz session + tran_id)
  -> EXPIRED                      (no protected in-window payment; expiry job)
  -> RECONCILIATION_PENDING       (unresolved at 15-min deadline; inventory protected)

PAYMENT_INITIATED
  -> PENDING_VERIFICATION         (redirect/IPN received or gateway pending)
  -> FAILED / CANCELLED           (server-side verified negative outcome)
  -> RECONCILIATION_PENDING       (deadline reached unresolved)

PENDING_VERIFICATION
  -> CONFIRMED                    (server-side verified success; tran_date <= holdExpiresAt)
  -> FAILED / CANCELLED           (server-side verified negative outcome)
  -> RECONCILIATION_PENDING       (deadline reached unresolved)

RECONCILIATION_PENDING
  -> CONFIRMED                    (server-side verified success; verified tran_date <= holdExpiresAt)
  -> FAILED / CANCELLED           (server-side verified negative outcome)
  -> FAILED_UNRESOLVED            (reconciliation deadline expired, no verified success) [name/outcome PENDING]

CONFIRMED / FAILED / CANCELLED / EXPIRED / FAILED_UNRESOLVED = terminal
```

**Invariants**
- Only server-side verified success can enter `CONFIRMED` (`PAY-06`, `SEC-01`).
- `CONFIRMED` is idempotent; duplicate verified success does not create duplicate ticket/confirmation (`PAY-14`).
- No seat release while `RECONCILIATION_PENDING` (`BK-06`).
- Untrusted redirect/IPN cannot directly set `CONFIRMED`.

### 6.2 Payment Attempt State Machine

```text
CREATED
  -> SESSION_CREATED
  -> SESSION_FAILED

SESSION_CREATED
  -> PENDING
  -> VALIDATION_SUCCESS
  -> VALIDATION_FAILED
  -> CANCELLED

PENDING
  -> RECONCILING
  -> VALIDATION_SUCCESS
  -> VALIDATION_FAILED
  -> CANCELLED

RECONCILING
  -> VALIDATION_SUCCESS
  -> VALIDATION_FAILED / CANCELLED
  -> EXPIRED_UNRESOLVED (PENDING)
```

---

## 7. SSLCommerz Sandbox Integration, Validation, IPN, and Reconciliation

### 7.1 Integration Flow (Confirmed)

```text
1. Passenger clicks Pay on held booking
2. Backend authenticates session server-side; loads booking by trusted user ownership + bookingRef; verifies HELD and not expired
3. Backend DB transaction: create payment_attempt (server-generated unique tran_id, expected amount/currency) and mark booking PAYMENT_INITIATED intent metadata
4. Backend commits DB transaction
5. Backend calls SSLCommerz Sandbox init API server-to-server (NO Mongo transaction open)
6. Backend stores gateway session response / init status in DB (separate write)
7. Backend returns gateway URL; browser redirects to hosted checkout
8. SSLCommerz sends browser redirect and/or IPN to backend
9. Backend treats redirect/IPN as untrusted notification; stores payload hash/ref and runs verification workflow
10. Backend calls SSLCommerz validation API server-side (NO Mongo transaction open)
11. Backend applies atomic DB transaction for idempotent state transition:
    verify tran_id/booking match, amount/currency match, verified success, and SSLCommerz-verified tran_date <= booking.holdExpiresAt
12. Frontend confirmation page polls backend status
```

**Transaction boundary rule (required):** external SSLCommerz HTTP calls happen only before or after a MongoDB transaction, never inside it. DB transactions contain only local MongoDB reads/writes/conditional updates.

### 7.2 Payment Deadline Rule (Confirmed)

- Authoritative evidence: **SSLCommerz server-side verified `tran_date`** (`PAY-11`).
- Payment must be completed **on or before booking 15-minute expiry** (`BK-05`, `PAY-11`).
- Frontend redirect time is never proof.
- Delayed notification does not prove late payment (`PAY-10`, `PAY-12`).

**Technical handling PENDING (`PEND-TECH-01`, ASM-01):** timezone normalization, timestamp parsing/validation, missing/ambiguous timestamps, gateway timestamp reliability verification. Recommendation: store raw `tran_date`, normalized UTC value, parser/validation result, and verification evidence; ambiguous/missing timestamp cannot confirm payment.

### 7.3 IPN/Callback Handling (Recommendation)

| Endpoint | Purpose | Trust level | Action |
|---|---|---|---|
| `POST /api/payments/sslcommerz/ipn` | Server-to-server IPN | Untrusted notification | Validate shape, persist payload hash, lookup by tran_id, run idempotent server-side verification |
| `GET|POST /api/payments/sslcommerz/success` | Browser redirect | Untrusted | Never confirm; redirect user to frontend status page |
| `GET|POST /api/payments/sslcommerz/fail` | Browser redirect | Untrusted | Never confirm; show backend status |
| `GET|POST /api/payments/sslcommerz/cancel` | Browser redirect | Untrusted | Never confirm; show backend status |

**Idempotency (Recommendation, PEND-TECH-07):**
- Dedupe key: `scope=sslcommerz_verification`, key based on `tran_id` + verification fingerprint (`val_id`/status/amount/currency/verifiedTranDateUtc/payload hash as available).
- Insert idempotency record first (unique index). Duplicate key returns stored outcome.
- Apply conditional state transition in transaction; repeated same verified success is a no-op success.
- Conflicting later status after verified success: keep CONFIRMED, record audit anomaly.

### 7.4 Reconciliation (Confirmed + PENDING)

- **Confirmed:** unresolved at 15-minute deadline => protect inventory temporarily (`BK-06`); delayed notifications reconciled safely (`PAY-09`); configurable reconciliation deadline (`PAY-13`).
- **Recommendation:** worker scans pending/reconciliation-protected bookings, calls SSLCommerz validation API outside DB transactions, then applies atomic DB outcome.
- **PENDING:** deadline value/default (`PEND-TECH-02`), cadence/failure handling (`PEND-TECH-08`), terminal unresolved outcome (`PEND-TECH-04`), admin manual resolution (`PEND-TECH-05`).

---

## 8. Authentication, Authorization, and Security Boundaries (Better Auth)

### 8.1 Secure Better Auth Integration (Recommendation; owner stack confirmed)

**Goal:** Better Auth is the authentication authority; Express is the authorization and business-rule authority. No client-supplied identity is trusted.

**Concrete server-side session verification approach (recommended):**
- **Auth authority placement:** Better Auth is configured server-side in the Express backend (`/api/auth/*` handler) using MongoDB-backed trusted auth/session/user records and server-only secrets. The Next.js app uses Better Auth client/browser flows that call the Express auth endpoints.
- **Session creation:** login/register/logout/session refresh are handled by Better Auth server handlers. Session cookies/tokens are issued by Better Auth server-side; browser JavaScript never receives a role authority signal.
- **Request verification (every protected Express route):** an Express `requireAuth` middleware resolves the session by passing the incoming request headers/cookies to Better Auth's server-side session resolver (e.g., server `getSession`/session verification API). The resolver reads trusted session data from server-side storage (MongoDB/session store) and returns the authenticated session + user record, or null.
- **Trusted identity context:** middleware loads the application user record from MongoDB by the Better Auth-verified user ID and resolves role from trusted DB field (`PASSENGER`/`ADMIN`). It sets request context only from server-side data: `req.auth = { trustedUserId, trustedRole, sessionId }`.
- **Authorization:** `requireRole(...)` middleware checks `trustedRole`. Services/queries scope data by `trustedUserId` (owner checks) unless an ADMIN-authorized path is explicitly used.
- **Hard rule:** client-supplied `userId`, `role`, `isAdmin`, booking ownership, seat price, or payment status is ignored for authorization/business decisions.

**Cookie forwarding, CORS/credentials, trusted origins, CSRF (concrete):**
- **Preferred deployment (same origin):** Next.js and Express behind one reverse proxy/domain (e.g., app `/`, API `/api`). This keeps cookies same-site and minimizes CORS/CSRF complexity.
- **Cross-origin deployment (if used):** configure explicit allowlist CORS on Express: `origin` = trusted frontend origins only (no `*` with credentials), `credentials: true`; Next.js/ browser fetch uses `credentials: 'include'`; server-side Next.js-to-Express calls forward only the incoming cookie/session header.
- **Cookies:** `HttpOnly`, `Secure` in production, `Path=/`, bounded `Domain`; `SameSite=Lax` for same-origin flows, `SameSite=None; Secure` only when cross-site cookie is required. No session token in localStorage for API authorization.
- **Trusted origins:** Better Auth trusted origins and Express CORS origin allowlist must match the approved frontend/backend origins per environment. Reject unknown origins.
- **CSRF protections:** use Better Auth built-in CSRF/origin checks for auth endpoints; for state-changing API routes require verified session + `Origin`/`Referer` validation against trusted origins, and `Content-Type: application/json` for JSON POSTs. For cross-site cookie mode, add CSRF token/double-submit token as defense-in-depth (implementation detail at build time). GET requests must be side-effect free.
- **No open redirects:** success/fail/cancel return URLs are server-configured allowlisted URLs.

### 8.2 Authorization Matrix (Recommendation)

| Action | Passenger | Admin |
|---|---|---|
| Search/availability | Allow | Allow |
| Create hold / pay / view own booking | Allow (own only) | Allow if explicitly supported (PENDING) |
| Manage catalog/schedules/seat maps | Deny | Allow |
| View all bookings/payments (basic ops) | Deny | Allow |
| Manual reconciliation/override | Deny | PENDING (`PEND-TECH-05`) |

### 8.3 Security Boundaries

```text
Untrusted: browser, query/body params, redirect URLs, IPN payloads, client clock,
           client-supplied userId/role/amount/payment status
Trusted after server verification: Better Auth session resolved server-side,
           trusted DB user role/ownership, Express RBAC decision, MongoDB transaction result,
           server UTC clock, SSLCommerz server-side validation response cross-checked against stored booking/attempt
```

**Controls:** SEC-01..09, PAY-05/PAY-06/PAY-11, rate limiting, input validation, CORS allowlist, secure headers, secret management, log redaction.

---

## 9. REST API Module Overview (Proposed)

> Endpoint names are illustrative; final contract in API design step.

| Module | Method/Endpoint (example) | Auth | Responsibility |
|---|---|---|---|
| Auth | Better Auth routes (Next.js/server-side integration) + `GET /api/me` | Public/Authenticated | Session/login; trusted identity lookup |
| Catalog/Search | `GET /api/search` | Public | Journey search (`MVP-01`) |
| Availability | `GET /api/schedules/:id/seats` | Public/Passenger | Segment-aware availability (`MVP-02`) |
| Holds/Bookings | `POST /api/bookings/holds` | Passenger (trusted session) | Atomic 15-min hold, manual/auto selection (`MVP-03/04`) |
| Bookings | `GET /api/bookings/:bookingRef` | Owner Passenger/Admin | Status/confirmation (`MVP-08/09`) |
| Payments | `POST /api/bookings/:bookingRef/payments/sslcommerz/init` | Owner Passenger | Backend-initiated checkout (`PAY-03/04`) |
| Payments | `POST /api/payments/sslcommerz/ipn` | Untrusted gateway callback | IPN ingestion + idempotent verification (`PAY-08/09`) |
| Payments | `GET|POST /api/payments/sslcommerz/success|fail|cancel` | Public redirect | Untrusted redirect; no confirmation |
| Admin catalog | `CRUD /api/admin/stations|routes|trains|schedules|seat-inventory` | Admin | Synthetic data management (`MVP-11`) |
| Admin ops | `GET /api/admin/bookings`, `POST /api/admin/payments/:id/reconcile` | Admin | Basic ops; reconcile action PENDING (`PEND-TECH-05`) |
| Health | `GET /health/live`, `/health/ready` | Internal/Public | Liveness/readiness |

**API rules:** consistent error envelope; server-side ownership checks; idempotency for payment callbacks; no secrets or internal stack traces in responses.

---

## 10. Error Handling, Logging, and Audit Requirements

### Error Handling

- Normalize errors to `{ code, message, details?, requestId }`.
- Map domain conflicts to `409` (seat conflict), validation to `400`, unauthenticated to `401`, unauthorized to `403`, not found to `404`, unexpected to `500`.
- Return safe booking/payment states (`pending_verification`, `failed`, `reconciliation_pending`) without leaking internals.

### Logging

- Structured JSON logs with `requestId`, `bookingRef`, `tranId`, `trustedUserId` (when appropriate), `action`, `outcome`.
- Log state transitions and verification decisions; redact secrets, cookies, tokens, and sensitive payload fields.
- Separate operational logs from audit records.

### Audit (Mandatory)

Minimum audit events: hold created/expired/released/protected, payment initiated, IPN received (hash/ref), verification result, booking confirmed/failed/cancelled/reconciliation-pending, admin actions. Audit records are append-only.

---

## 11. Deployment Architecture (Recommendation)

```text
Internet
  -> Next.js app (Vercel/Node container) over HTTPS
  -> Reverse Proxy / Load Balancer (TLS, rate limit)
      -> Express.js API container(s) (+ worker process/role for expiry/reconciliation)
          -> MongoDB Replica Set (managed)
          -> SSLCommerz Sandbox / production endpoint
```

**Environments:** local dev, sandbox/staging, production-like. Sandbox uses SSLCommerz Sandbox credentials (`PAY-02`).
**Config:** env vars/secret manager; no secrets committed.
**Deployment safety:** health checks, rolling deploy, index migration scripts, Mongo backup/restore.
**Worker safety:** if multiple API instances run jobs, use leader lock (Mongo/Redis) to avoid duplicate scans; handlers remain idempotent.

---

## 12. Major Technical Risks and Mitigation Strategies

| Risk | Traceability | Mitigation |
|---|---|---|
| Double booking race | BK-03, BK-07, MVP-12 | Mongo transaction; per-seat active-hold unique guard; conditional writes; 409 on conflict. |
| Hold expiry vs delayed verification | BK-04, BK-06, PAY-10..12 | Reconciliation-protected state; never release protected unresolved bookings; verify `tran_date <= holdExpiresAt`. |
| Duplicate/conflicting callbacks | PAY-08, PAY-14, SEC-03 | Idempotency keys/fingerprints, unique indexes, atomic conditional transitions, no downgrade after verified success. |
| Frontend spoofed success/identity | PAY-05, SEC-01, B-04 | Redirect is untrusted; server-side payment verification; Better Auth server-side session verification; no client-supplied userId/role trust. |
| Amount/currency tampering | SEC-05 | Store expected amount/currency at initiation; strict comparison before confirm. |
| Gateway timestamp ambiguity | PAY-11, PEND-TECH-01 | Store raw + normalized UTC; reject ambiguous/missing timestamps from confirmation path. |
| Stuck pending payments | BK-06, PAY-09, PEND-TECH-02/04/08 | Reconciliation worker, configurable deadline, terminal unresolved outcome (PENDING). |
| Clock skew | BK-02, SEC-06 | Server UTC only; NTP; DB/server timestamps. |
| Secret/PII leakage | SEC-07, SEC-08 | Env secrets, redacted logs, no NID/real docs, minimal passenger data. |
| Missing replica set transactions | SEC-02 | Require replica set; startup health check; do not run unsafe booking mode. |

---

## 13. Pending Decisions / Assumptions Affecting Architecture

### PENDING (must be resolved before affected implementation)

- `PEND-TECH-01`: timezone normalization, timestamp parsing/validation, missing/ambiguous `tran_date`, gateway timestamp reliability verification.
- `PEND-TECH-02/04/08`: reconciliation deadline value/default, terminal unresolved outcome, reconciliation cadence/failure handling.
- `PEND-TECH-03`: retry policy after fail/cancel within hold.
- `PEND-TECH-05`: admin manual reconciliation/override authority and audit.
- `PEND-TECH-06/07`: final state-machine names/transitions; idempotency key scope/conflict rules.
- `PEND-TECH-09`, `PEND-CF-03`: auto-assignment rule details (scope confirmed manual+auto).
- `PEND-TECH-10`: minimum confirmation/ticket data fields.
- `PEND-CF-01/02`: inventory model details/uniqueness keys; future reuse semantics.
- `PEND-CF-05/06`: Bangla-readiness depth; non-functional targets.
- `PEND-BIZ-01..07`: cancellation/refund/reschedule/no-show/identity/fare/validation policies (no invention).

### Assumptions (labeled)

- **A-ARCH-01 (Recommendation):** Separate Next.js + Express apps with modular monolith backend is sufficient for MVP.
- **A-ARCH-02 (Recommendation):** MongoDB replica set is available so transactions can be used for hold/confirm/reconcile flows.
- **A-ARCH-03 (Assumption):** SSLCommerz Sandbox validation/IPN fields needed (`tran_id`, `val_id`, `tran_date`, status, amount, currency) are available for server-side verification (`ASM-04`).
- **A-ARCH-04 (Assumption):** Booking reference is an internal unique ID (`ASM-02`).
- **A-ARCH-05 (Recommendation):** MVP uses trip-level seat exclusivity (active guard per seat/schedule) while storing segment endpoints; partial-route resale remains deferred (`BK-08`).
- **A-ARCH-06 (Assumption):** Basic audit records are stored in DB/logs; advanced audit UI is future (`ASM-05`).
- **A-ARCH-07 (Recommendation):** Better Auth session verification is performed server-side by Express using trusted session storage/verification; request bodies/headers are never treated as identity authority.

---

## 14. Review Gate

This document is a **proposal**. It does not authorize implementation. Next step after owner review: resolve/confirm PENDING technical decisions affecting state machine, reconciliation, and inventory constraints; then proceed to approved design/implementation planning.

