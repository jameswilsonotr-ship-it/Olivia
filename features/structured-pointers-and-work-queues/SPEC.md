# Feature: Structured Pointers + Recoverable Work Queues

## Goal
Industry-standard work-queue recovery and bidirectional pointers so small modes (blingify / bling_wear, lookbook, penelope 61-LEGS, etc.) are not buried in scripts. Other agents can pick up a queue item and know exactly which files and Drive IDs are in play.

## Deliverables
- Pointer index (JSON or MD) that maps every module, script, Drive ID, and keep-triple pattern.
- Work-queue schema that supports status, owner, recovery notes, and next action.
- Recovery verb: `queue recover` or equivalent that rehydrates state from the last keep triple or Drive flush.
- Integration with skill-orchestrator WQ-015 events.

## Acceptance
- A new agent can read the queue and the pointer index and continue a bling or barbify job without re-discovering the tree.
- Coalmine / smokeshow historical context is noted but the live tree remains the SSoT.

Status: PROPOSED. Ready for other agents.
