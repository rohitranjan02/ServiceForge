# Feature 1 — Decision Log

Decisions made while building Feature 1 that later features may need to retrieve. This file exists so a later feature's memory-retrieval step has something concrete to pull a single fact from, instead of needing the entire build history in context.

## Decision: standard travel buffer per job is 45 minutes

**What was decided:** every booked job reserves not just its own start/end time on a technician's calendar, but an additional 45-minute travel buffer, to account for the technician getting to the next job. This is encoded as `TRAVEL_BUFFER_MINUTES = 45` in `TechnicianAvailabilityService`.

**Why it matters beyond Feature 1:** this buffer is what actually limits how many jobs — and, later, how many parts-reservations tied to those jobs — can realistically be scheduled for one technician in a day. Anything built on top of the calendar that reasons about "how many jobs can fit today" needs this number, not a guess.

**Where it lives in code:** `backend/src/main/java/com/serviceforge/service/TechnicianAvailabilityService.java`, `TRAVEL_BUFFER_MINUTES` constant.

## Decision: bookings conflict when their reserved windows overlap

**What was decided:** a booking reserves the interval from its start time through 45 minutes after its end time. Two bookings for the same technician conflict when these reserved windows overlap. The interval boundaries are half-open, so a new booking may start exactly when the preceding booking's 45-minute travel buffer ends.

**Why it matters:** this prevents overlapping work and preserves the travel time needed between jobs. Anything that assumes a technician's schedule has no conflicting bookings can rely on the same rule.

**Where it lives in code:** `TechnicianAvailabilityService.bookJob(...)` checks the reserved windows before saving a job.
