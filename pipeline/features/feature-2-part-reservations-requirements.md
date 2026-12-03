# Feature 2 — Part Availability and Reservation Requirements

| Field | Value |
|---|---|
| **Status** | Candidate-built / in progress |
| **One-line intent** | Let schedulers verify part stock and reserve required quantities against an already-booked job. |
| **Depends on** | Feature 1's `Bookings conflict when their reserved windows overlap` decision in `pipeline/decisions/feature-1-decisions.md`; a job must already be booked before parts are reserved. |
| **In scope** | Check requested part quantities against available inventory; reserve available quantities for an existing booked job; report shortages and reservation outcomes; prevent concurrent reservations from allocating more than available stock. |
| **Out of scope** | Creating, changing, or cancelling technician bookings; purchasing, replenishment, supplier management, stock transfers, or low-stock alerts; inventory forecasting; consuming parts when work is completed. |
| **Definition of Done** | For an existing booked job and valid part request, the system reports availability; reserves the requested quantity when fully available; returns a clear shortage without creating a reservation when unavailable or partially available; rejects invalid part/job references and quantities; prevents concurrent requests from reserving beyond stock; and releases expired reservations according to the approved expiry policy. |

## Feature Overview

### Business goal

Enable schedulers to confirm that required parts can be allocated to a job after the technician's time slot has been booked. A successful reservation should reduce the risk of a technician arriving without the required parts, while accurate stock accounting prevents the same inventory from being promised to multiple jobs.

### Scope

- Accept a parts request associated with an existing, booked job.
- Check current available stock for each requested part.
- Reserve requested quantities when the request can be fulfilled.
- Return clear availability, shortage, and reservation outcomes.
- Keep reservation state and available-stock accounting consistent, including under concurrent requests.
- Make reservation expiry and release behavior explicit and reviewable.

### Assumptions

- **A1 — Booking prerequisite:** A job must already exist and have a booked technician slot before a parts reservation can be requested. Parts reservation does not create or alter the job.
- **A2 — Availability meaning:** Available quantity is on-hand quantity less quantities held by active reservations. The inventory record must not count an expired or released reservation as held.
- **A3 — All-or-nothing request:** A multi-part request is reserved in full or not reserved at all. The system reports each shortage, but does not reserve a partial subset.
- **A4 — Inventory location:** The first version checks one logical inventory pool; location-specific allocation is not included unless Architecture & Design chooses otherwise.
- **A5 — Recheck at reservation:** Stock is checked at reservation time, not assumed available because it was present when the technician slot was booked.
- **A6 — Job remains booked on shortage:** A parts shortage does not automatically cancel or change the Feature 1 technician booking.

> **Review comment — assumptions:** Confirm A3 (all-or-nothing), A4 (single logical pool), and A6 (leave the job booked) with Product and Operations before implementation. These choices affect reservation UX and inventory architecture.

## User Stories

### Scheduler perspective

- As a scheduler, I want to request the parts and quantities required for an already-booked job so that I can determine whether it is ready to proceed.
- As a scheduler, I want a clear list of available quantities and shortages so that I can resolve missing parts before dispatch.
- As a scheduler, I want a successful reservation linked to the job so that the required stock is held for that work.
- As a scheduler, I want to know when a reservation expires or fails so that I can take an appropriate next action.

### Inventory / Operations perspective

- As an inventory operator, I want active reservations reflected in available stock so that schedulers cannot promise the same units twice.
- As an operations manager, I want reservation records associated with jobs and parts so that allocations can be traced and reconciled.
- As an inventory operator, I want expired or released holds returned to available stock so that unused inventory can be allocated again.

### System behavior

- As the system, I must require a valid booked job and valid part identifiers before processing a reservation.
- As the system, I must make checking and holding stock atomic with respect to competing reservation requests.
- As the system, I must make retries safe so a repeated request does not silently reserve the same requested quantity twice.
- As the system, I must re-evaluate availability when a reservation is attempted and report a shortage without changing the technician booking.

## Acceptance Criteria

### Stock available

- Given an existing booked job and a request containing valid parts with sufficient available quantities, when the scheduler submits the request, then the system creates a reservation linked to that job and those parts.
- The reserved quantity for each part equals the requested quantity.
- Available stock decreases by the reserved quantity while the reservation is active.
- The response identifies the reservation and reports the requested and reserved quantities.

### Stock unavailable

- Given any requested part has zero available quantity, when the scheduler submits the request, then the system reports that part as unavailable and creates no reservation for the request.
- The response identifies the unavailable part and its available quantity.
- Inventory counts and the job booking remain unchanged.

### Partial availability

- Given at least one requested part has some stock but less than the requested quantity, when the scheduler submits the request, then the system reports the requested, available, and shortfall quantities.
- Under assumption A3, the system creates no reservation for any part in that multi-part request and leaves all available quantities unchanged.

> **Review comment — partial allocation:** All-or-nothing behavior is a proposed default, not an existing repository decision. Confirm whether partial reservations should instead be allowed and, if allowed, whether schedulers may choose which available parts to reserve.

### Reservation success / failure

- A reservation succeeds only if the job is booked, each part exists, each quantity is valid, and the full request is available at the time stock is committed.
- A request with sufficient stock creates exactly one active reservation per accepted request identity; the resulting quantities are reflected in availability.
- A request that fails validation, references a missing job or part, or cannot obtain the requested stock creates no reservation and does not decrement available stock.
- A reservation failure does not undo or cancel the already-booked technician slot.
- Failures identify the relevant job, part, or shortage condition sufficiently for the scheduler to correct or retry the request.

### Concurrent reservations

- Given two or more requests concurrently attempting to reserve the same remaining stock, the system commits no more than the available quantity across all successful reservations.
- A request that loses the stock race receives an unavailable/shortage result and creates no partial reservation under assumption A3.
- Concurrent retries using the same request identity do not create duplicate reservations or decrement stock again.

> **Review comment — concurrency and idempotency:** Architecture & Design should select the atomicity mechanism and define the request identity/idempotency-key lifecycle. The acceptance behavior is required regardless of implementation.

## Edge Cases

| Case | Required behavior | Review comment |
|---|---|---|
| Invalid part ID | Reject the request with a clear not-found/validation result; create no reservation and change no stock. | Confirm API error shape and whether one invalid part rejects the complete multi-part request. |
| Invalid or unknown job ID | Reject the request unless the job exists and is already booked; do not create a reservation. | Confirm which job statuses count as booked/eligible. |
| Zero or negative requested quantity | Reject the request; do not create a reservation or change stock. | Positive integer quantities are assumed. Confirm whether fractional units are ever valid. |
| Out-of-stock part | Report zero available and the requested shortfall; create no reservation. | None beyond all-or-nothing policy above. |
| Partial stock | Report available and shortfall quantities; create no reservation for any item in the request under A3. | Confirm whether partial reservation is required. |
| Duplicate reservation/retry | Repeating the same request identity returns the existing outcome and must not allocate stock twice. A distinct request to add or change quantities is not implied. | Define idempotency key, duplicate scope (job/part/request), and explicit amendment behavior. |
| Reservation timeout/expiry | When an active reservation reaches its expiry, release its held quantities exactly once; a later retry or expiry worker must not release them again. | **Review required:** define reservation lifetime, expiry trigger/time zone, whether expiry is configurable, and whether the scheduler can renew a hold. No duration is assumed here. |
| Inventory changes after technician scheduling | Recheck inventory at reservation time. If stock has fallen below the request, report the current shortage and leave the booked job unchanged. | Confirm whether any later workflow should notify schedulers of subsequent stock adjustments. |
| Inventory changes after reservation | A valid active hold remains accounted for and cannot be allocated again. If a stock correction makes physical on-hand lower than active holds, flag an inventory exception rather than silently over-allocating. | Define exception visibility and reconciliation owner during design. |
| Same part requested more than once in one request | Treat duplicate lines as one combined requested quantity, or reject duplicate lines before reservation; do not reserve them independently against the same uncommitted availability. | **Review required:** choose aggregation or validation behavior. |
| Expired or released reservation retried | Do not reactivate or decrement stock twice implicitly; the scheduler must make a new reservation request subject to current availability. | Confirm whether retries with the old request identity return the terminal expired/released result or begin a new attempt. |

## Dependencies

- **Feature 1 — Technician Availability Calendar:** The job must already have a technician booking. Feature 2 consumes the job identity and does not alter Feature 1 scheduling behavior. Feature 1's named decision, `Bookings conflict when their reserved windows overlap`, is the prior scheduling invariant relevant to the booked-job prerequisite.
- **Inventory service/data:** A source of truth for part identifiers, on-hand quantities, active held quantities, and available quantities is required. The repository currently documents mock/in-memory data only; no inventory model or service exists yet. The initial storage shape and seed data require Architecture & Design.
- **Reservation workflow:** A reservation must be linked to a job and requested parts, have a lifecycle state (at minimum active and expired/released), affect available-stock calculations, and support safe concurrent changes and idempotent retries.
- **Expiry processing:** If reservations expire automatically, a reliable mechanism must detect expiry and release held quantities. Its execution model and timing are undecided.
- **User/API workflow:** A scheduler-facing path is needed to submit a request and inspect availability and reservation outcomes. Endpoint, response shape, and whether availability preview is separate from reservation are architecture decisions.

## Success Metrics

| Metric | Measurement | Proposed success condition |
|---|---|---|
| Reservation accuracy | Number of active reservations whose allocated quantities are supported by available inventory at commit ÷ total successful reservation lines. | 100%; no successful reservation causes stock to be over-allocated. |
| Failed booking reduction | Jobs delayed, rescheduled, or abandoned because required parts were unavailable at dispatch, compared with a pre-release baseline over equivalent periods. | Reduction from baseline after rollout; baseline and target to be set by Operations. |
| User workflow completion | Eligible scheduler reservation attempts that reach a clear final outcome (reserved or actionable shortage/failure) ÷ all eligible attempts. | Target to be set after baseline measurement; instrument abandoned/unresolved attempts separately. |

> **Review comment — targets and telemetry:** Agree on baseline period, event definitions, reporting owner, and numeric targets before launch. The repository contains no current inventory telemetry or operational baseline.

## Open Questions for Architecture & Design Review

1. Is inventory global for this feature, or must availability and reservation be scoped by warehouse, depot, or technician stock?
2. Should multi-part reservations be all-or-nothing, or may schedulers reserve available lines/quantities while seeing shortages?
3. What is the reservation expiry duration and lifecycle? Are holds renewed, released manually, or automatically released when a job is cancelled?
4. What identifies an idempotent reservation request, and how should a scheduler explicitly increase, reduce, or replace a reservation?
5. Are duplicate part lines combined or rejected? Are fractional quantities or units of measure needed?
6. Which job statuses qualify as booked and eligible, and what should happen to reservations if a job is later rescheduled or cancelled?
7. Should the scheduler first preview availability and then separately reserve, or should one operation check and reserve atomically?
8. What user-visible notifications or operational reconciliation are needed if physical inventory is adjusted below active holds?
9. What numeric targets and baseline periods should be used for the success metrics?

## Artifacts this feature touches

Filled in by the Developer and Tester agents after Architecture & Design review.
