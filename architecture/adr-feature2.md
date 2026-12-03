# Feature 2 — Stock Reservation Architecture

## Architecture Decision Record

Context:
Schedulers must reserve parts for an already-booked job. Requests may arrive at the same time for the last units of stock, and retries or repeated submissions must not create duplicate holds or make available stock negative.

Decision:
Keep inventory and reservations in the repository's in-memory data store. Route reservation requests through one reservation service operation that, under a single lock, expires due holds, checks the booked job and all requested parts, checks available quantities, and records the complete reservation atomically. Treat a request id as an idempotency key, combine duplicate part lines, and allow at most one active reservation for each job/part pair. A request is all-or-nothing.

Reason:
One indivisible check-and-reserve operation prevents two requests in this single application instance from both claiming the same stock. Available quantity is calculated as on-hand quantity minus active reserved quantity, so stock is never decremented twice or allowed below zero. The in-memory approach follows the current training application's storage convention and avoids introducing infrastructure beyond Feature 2's scope.

Impact:
All reservation creation, expiry, and release paths must use the same atomic reservation operation and data-store lock; no controller or other service may update stock or holds directly. Build and Test must cover competing requests, idempotent retries, duplicate job/part holds, all-or-nothing failures, and expiry release. This decision provides consistency only within one running application instance; a multi-instance or durable deployment must replace the in-memory lock with a shared transactional store and enforce equivalent uniqueness and stock constraints there.

## Requirements Review

### User actions

- Select an already-booked job and submit required part IDs and quantities.
- See a reservation confirmation or a clear list of missing/insufficient parts.
- Retry a request safely using the same request ID.

### Required data

- **Inventory item:** part ID and on-hand quantity.
- **Reservation:** reservation ID, request ID, job ID, part ID, quantity, state, creation time, and expiry time.
- **Request:** booked job ID, request ID (idempotency key), and one or more part/quantity lines.
- **Availability:** on-hand quantity less quantities in active reservations. Reserving parts holds them; it does not consume physical stock.

### Business constraints

- The job must exist and already have a booked technician slot.
- Quantities must be positive whole numbers; every part ID must exist.
- A request containing multiple lines is all-or-nothing. Duplicate part lines in one request are combined before stock validation.
- At most one active reservation may exist for a given job/part pair. A repeated request ID returns its prior reservation outcome; a different request ID cannot create a second active hold for that same job/part.
- A shortage or validation failure creates no reservation and leaves inventory and the booked job unchanged.
- Expired or released holds no longer reduce available stock. Expiry/release must be idempotent.

> **Architecture review:** The all-or-nothing, whole-unit, and one-active-hold-per-job/part policies resolve open questions from the Feature 2 requirements so implementation and tests have deterministic behavior. Product and Operations should confirm them before build. Editing an existing hold or adding more of the same part to a job is not supported by this design.

### Technical risks

- In-memory state and a process-local lock do not coordinate multiple application instances and are lost on restart.
- A long-running critical section can reduce reservation throughput; keep validation and mutation concise and avoid network calls while holding the lock.
- Expiry duration and the exact job status that counts as booked are not yet specified by the business requirements.
- A future inventory correction can make on-hand stock lower than existing active holds; this must be raised as an inventory exception, not silently handled by allowing negative availability.

## Proposed Architecture

```text
Scheduler
   |
   v
Reservation entry point (REST controller)
   | validate request shape; pass job ID, request ID, part lines
   v
Reservation service
   | confirm job is booked
   | call one atomic check-and-reserve operation
   v
Inventory / reservation data store
   | release due holds
   | calculate available stock
   | validate every line
   | record all holds together, or record none
   v
Confirmation response
   | reservation ID and held quantities
   | OR clear shortage/validation/conflict result
   v
Scheduler
```

### Components

- **Reservation controller:** Accepts a request for a booked job, validates required fields, and maps service outcomes to the existing REST response conventions. It contains no stock-allocation logic.
- **Reservation service:** Applies the business workflow, checks the Feature 1 job prerequisite, calls the atomic data-store operation, and constructs the success or failure result.
- **Inventory/reservation data store:** Owns in-memory inventory and reservation records. It is the only component allowed to create, expire, or release holds and calculate available quantities.
- **Job lookup:** Reuses the existing job data/service path to verify that the job exists and has an eligible booked status. It must not change technician scheduling.

### Request flow

1. The scheduler submits the booked job ID, a unique request ID, and part/quantity lines.
2. The entry point validates required values and delegates to the reservation service.
3. The service verifies the job is booked. The store then enters its atomic operation.
4. The store first returns the recorded outcome for a previously accepted request ID. Otherwise, it marks expired holds released, combines duplicate part lines, and checks all part IDs and quantities.
5. The store rejects the whole request if any part is invalid, already actively reserved for that job, or has insufficient available stock.
6. If all lines pass, the store records all reservation lines together and returns their identifiers and quantities.
7. The service returns a confirmation. On failure it returns an actionable shortage, validation, or conflict result; the job booking remains unchanged.

## Consistency and Duplicate Prevention

- **Concurrent requests:** The store's check-and-reserve operation is synchronized as one critical section. A second request cannot check availability between the first request's stock check and reservation write. The later request sees the committed hold and receives a shortage or duplicate conflict.
- **No negative availability:** A hold is created only when `on-hand - active holds >= requested quantity` for every line. All lines are checked before any are written. No operation may decrement on-hand stock when creating a hold.
- **Duplicate retries:** Each request has an idempotency key. Replaying a successful request with that key returns the existing outcome without creating more holds.
- **Duplicate job/part holds:** A different request ID cannot create another active hold for a part already reserved to that job. Once the original hold expires or is explicitly released, a new request can be evaluated against current availability.
- **Expiry:** Expiration and reservation creation use the same lock. At the start of each reservation attempt, due active holds are transitioned to released/expired exactly once before availability is calculated. The expiry duration must be configured from an approved business policy; this ADR does not invent a duration.

## Key Risk and Mitigation

**Risk:** The process-local lock cannot protect stock if the service runs on multiple instances, and in-memory reservations disappear on restart.

**Mitigation:** Keep all mutation behind the data-store operation. Before any multi-instance or durable deployment, move inventory and reservations to a shared transactional store, atomically validate and write holds there, and enforce unique request IDs and active job/part reservations with storage constraints. Until then, run one application instance and clearly treat inventory as training/mock data.

## Implementation and Test Guidance

- Preserve the current package-by-layer and constructor-injection conventions. Keep HTTP handling in a controller, business rules in a service, and in-memory state in a data component.
- Use a single atomic store operation for the full multi-part reservation; do not implement a separate availability read followed by a later write.
- Test successful reservation and available-stock reduction; zero and partial shortages with no state changes; unknown job/part and invalid quantities; repeated request ID; duplicate active job/part; duplicate lines; and multiple concurrent attempts for the last unit.
- Test expiry at and around the configured boundary, including that a hold is released only once. The expiry duration and eligible booked-job status must be agreed before those policy-specific tests are finalized.
- Confirm business review items above before implementation. This design does not add job cancellation, reservation amendment, inventory purchasing, or durable storage.
