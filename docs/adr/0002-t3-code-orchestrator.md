# ADR 0002: Use T3 Code as the orchestrator

- Status: accepted
- Date: 2026-12-28
- Decision: the owner moved to T3 Code, which replaces Orca as the main orchestrator for delegation; the controller keeps architecture, acceptance, task state, and review. This supersedes the Orca dispatch and lifecycle delivery/acknowledgement part of [ADR 0001](0001-workflow-authority.md); the rest of 0001 stands.
- Lessons: T3 Code has no Orca-style dispatch identities, `worker_done` messages, inbox ACK, or `worker-release`; guidance must not claim equivalents.
- Consequences: a delegate finishing is not acceptance; T3 Code tools must be verified in each session; `scripts/workflow.py wait` remains unchanged as a legacy, Orca-only command.
