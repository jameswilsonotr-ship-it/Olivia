# Work Queue Recovery Path — image-pipeline

**Real recovery, not just a stub.**

## Location
Queues live in `references/work-queue/WORK_QUEUE.md` (and any dated checkpoints beside it).

## Recovery verbs
- `queue status` — print all IP-WQ items, current state, last checkpoint timestamp.
- `queue recover <id>` — load last known state for that ID. If a checkpoint file exists, resume from it. If not, surface the owning module and the last logged action so the agent can continue without re-deriving.
- `queue park <id>` — mark parked, write timestamp, leave pointer to owning module.
- `queue activate <id>` — reverse park.

## Pointer rule
Every queue item must carry:
- Owning module (agentify, barbify, dna-router-3tier, etc.)
- Last action taken
- Drive or local artifact ID if one was produced
- Recovery instruction (one sentence)

## Implementation note
This file is the documented path. A thin CLI wrapper can be added later (`scripts/queue_recover.py`) that reads the markdown and prints the resume block. Until then, the recovery is: read the queue file, follow the pointer, continue.

No silent re-derivation. The crate stays the memory.
