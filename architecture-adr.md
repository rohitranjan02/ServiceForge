# Feature 2: Parts Reservation Architecture Decision

## Context

Reserve parts for an existing scheduled job without overselling inventory. Two users competing for the last P-100 unit must produce exactly one successful reservation. Plan availability, reservation, release, job notes, and confirmation without changing technician scheduling or its 45-minute travel buffer. No calendar rebuild, low-stock alerts, database, or external service is included.

This delivery plan complements the separate [Feature 2 specification](pipeline/features/feature-2-part-reservations-requirements.md) and [earlier ADR](architecture/adr-feature2.md); it does not merge feature specifications. Its new critic and notes controls require human approval and reconciliation with those documents before build.

## Decision

- **Angular:** Add a parts area for the selected booked job: availability, positive requested quantities, Reserve, Release, job notes, and clear confirmation/error messages. HTTP calls go through an Angular service. Reuse a Request ID for retries of one action.
- **Spring Boot:** Use a controller for request validation and a constructor-injected reservation service for the workflow. Validate the existing job, part IDs, quantities, and actor. Keep scheduling unchanged. Expose availability, reserve, release, and job-note actions; never treat an availability preview as an allocation guarantee.
- **MockDataStore:** Store inventory, reservations, request outcomes, audit events, and notes in memory. Reservation data includes reservation ID, **job, part, quantity, user, request ID, server time, and status** (`ACTIVE` or `RELEASED`), plus the critic result. Available stock is on-hand minus active holds; reservation does not consume physical on-hand stock.
- **Protected operation:** Under one store-owned lock, check request identity, validate the booked job and all part lines, calculate current availability, and stage the full change. A local deterministic, read-only **reservation critic** then checks the exact staged candidate against the same locked state: eligible job, valid quantities, sufficient stock, no duplicate active job/part hold, and valid request identity. Only an explicit pass permits atomic publication of holds, request outcome, and audit event. Critic rejection, error, or unavailability creates no finalized reservation or stock change and returns a clear error. No network/AI service runs inside the lock.
- **Duplicates, release, and failure:** Bind each Request ID to actor, action, job, and normalized part quantities (or reservation ID for release). Identical retries return the existing identity/current status; changed-content reuse is a conflict. Reject a second active job/part hold even under a new ID. Release changes `ACTIVE` to `RELEASED` under the same lock; repeated release has no further effect. Validate and stage before publishing one consistent reservation-state snapshot, so failure cannot expose partial lines or mismatched request/audit records. Do not increment on-hand stock on release; removing the hold restores availability once.
- **Job notes:** Save notes through a separate action. Treat them as untrusted text, not instructions or policy inputs. They cannot change stock rules, critic results, or scheduling; reject attempts to supply a client-authored critic approval.

## Reason

A single protected operation prevents the separate-check-then-save race and fits the existing in-memory application. Compared with queue-based processing, it avoids new infrastructure and pending workflows while supporting immediate confirmation. Staged publication adds failure safety that locking alone does not provide. The local critic provides an explicit finalization gate without allowing notes or an unavailable external service to authorize stock allocation.

## Impact

**Risk:** A process-local lock cannot coordinate multiple instances, and restart clears reservations, request history, notes, and audit. **Handling:** Limit this plan to one running mock instance, make reset behavior visible, and route all stock-affecting actions through the shared lock. Audit attempts with part, user, request, time, status/outcome, and reason; confirm only committed reservations. A shortage returns **"Part unavailable"** with no new reservation; release and technical failures have distinct messages.

**Assumptions for approval:** One inventory pool, whole-unit quantities, all-or-nothing multi-part requests, duplicate-line aggregation, and one active hold per job/part. Notes are optional and have no allocation effect.

**Open decisions before build:** Eligible users/job statuses; notes ownership/limits; critic acceptance of the local deterministic approach and exact checklist; expiry duration and release permissions; Request ID retention/failure replay policy. No 15-minute expiry is assumed. The earlier specification expects expiry: stakeholders must choose its policy or explicitly defer it there before implementation. Any approved expiry must use the same release-once boundary.
