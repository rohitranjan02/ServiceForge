# Feature 2: Agent Blueprint

| Agent | Assigned work | Input needed | Output produced | Handoff to |
|---|---|---|---|---|
| Requirements | Resolve only Feature 2 policies and maintain its separate specification; do not implement. | Existing Feature 2 requirements; this package; human answers on expiry, actor/job eligibility, release, notes, critic, and retries | Testable Feature 2 requirements with approved decisions and labelled remaining questions | Design |
| Design | Reconcile the ADR, review findings, and plan; define atomic boundaries and the local critic contract. Do not build. | Approved requirements, existing ADR, MockDataStore constraints | Consistent design package and explicit request for **human design approval** | Human approver, then Build only after approval |
| Build | Implement approved data, backend controls, local critic, and Angular workflow in task order; no scope expansion. | Approved design/specification; build-code and migration-safety skills; standing rules | Scoped implementation and handoff listing changes and limitations; no automatic commit | Test |
| Test | Verify the approved behavior, concurrency, retries, release, notes isolation, critic failure, atomic failure, and unchanged scheduling. | Approved acceptance criteria and Build output | Evidence report with pass/fail/unrun results and clear reproduction details | Human reviewer for **test-result approval**; failed checks return to Build |

**Execution order:** Requirements -> Design -> human design approval -> Build -> Test -> human test-result approval -> delivery. This is a blueprint only: no agents or tests are being run. Human approvals are delivery gates; they never replace the **runtime reservation critic**, whose explicit pass is required before each new reservation is finalized.

**Stop and escalation:** Requirements owns missing business information and asks the human product owner; Design owns inconsistent architecture decisions and stops before build approval. Build stops when the approved scope is ambiguous or conflicts with repository rules rather than inventing a policy. Test returns failed checks to Build without weakening criteria; missing tools, repeated failures, or design/specification conflicts go to the human reviewer and block delivery. No agent may treat an unavailable critic, missing approval, or an unrun test as success.

## Journal

This planning role shifts the work from writing code to defining small responsibilities, handoffs, and observable outcomes for future agents. I accepted the earlier AI review's staged-publication suggestion because a lock alone cannot prevent partial changes after an exception. I rejected relying only on a disabled Reserve button because retries and concurrent clients still reach the backend. The local critic is a proposed runtime rule checker, not a substitute for human design or test approval. Expiry policy, eligible actors/jobs, notes limits, and critic acceptance still need human clarification before build.
