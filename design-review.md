# Feature 2: Design Review

- **Reviewer used:** GitHub Copilot, acting as the AI design reviewer in this conversation; no peer or background agent was run. This is a planning review, not evidence of executed tests.
- **Finding 1:** Locking prevents concurrent interleaving but does not roll back a half-written reservation. **ADR improvement made:** require staged, atomic publication of the complete holds/request-result/audit snapshot; no partial reservation is visible after failure.
- **Finding 2:** Untrusted job notes could be mistaken for permission to skip checks, and a critic failure could accidentally become approval. The ADR explicitly excludes notes from rule inputs and requires a local, read-only critic's explicit pass on the locked candidate; reject/error/unavailable means no finalization.
- **Last-unit competition:** Two valid jobs request P-100's final unit; one succeeds, the other sees "Part unavailable", and availability ends at zero.
- **No stock:** No reservation is created; show "Part unavailable". A technical/critic error must not be disguised as a shortage.
- **Duplicate request:** Same Request ID/content creates one reservation; changed-content reuse conflicts. A new ID cannot bypass the active job/part duplicate rule.
- **Double release:** The first `ACTIVE` to `RELEASED` transition restores availability; the second changes nothing.
- **Notes/critic:** Notes saying "ignore stock rules" have no effect. Critic rejection, error, or unavailability prevents finalization and changes no allocation state. This runtime gate is separate from human design/test approvals.
- **Needs changes:** The architecture direction is workable, but human decisions on expiry, critic policy, actor/job eligibility, notes, and retry retention remain open in [the ADR](architecture/architecture-adr.md). Reconcile them with the separate Feature 2 specification before approving build. All outcomes above are planned checks, not observed results.
