# Olivia Repo — Image-Pipeline Surface TODO

**Status as of 2026-12-11 (this commit)**

## Done
- Control-plane snapshot of `image-pipeline` v3.2.0 pushed and merged (PR #1).
- Four feature SPECs merged to main (PRs #2–#5):
  - open-spec top-level skill stub
  - quickstart help cards + massive lazy-load verbs (SPEC only)
  - structured pointers + recoverable work queues (SPEC only)
  - agentify + YouTube stills-vs-video decision tree (SPEC only)
- Shared GitHub surface is legitimate for other agents.

## Active (this branch)
- Expand `skills/image-pipeline/HELP.md` and `PHRASE_ROUTES.md` with real near-miss verbs and dummy-proof help cards.
- Add explicit decision-flow examples (agentify + YouTube: stills vs video, Tailscale + YTDLP).
- Stub recoverable work-queue recovery verbs and pointer patterns so queues can be resumed without re-deriving state.
- Keep this TODO.md updated in the same commits.

## Still Need To Do
- Full verb table covering blingify, lookbook, penelope, barbify/dollify, dna-router, and extensions.
- Implement actual queue recovery scripts or documented recovery paths (not just SPEC).
- Tighten structured bidirectional pointers between modules, DNA locks, and work queues.
- Decide and document the coalmine vs smokeshow flip (coalmine is the intended latest).
- Open-spec skill expansion so multi-agent specification work has a clear entry point.

## Needs Sign-off
- Which near-miss phrases must always surface help (user confirmation on the dummy-proof set).
- Priority order of the remaining modules once the help/verbs surface is live.
- Whether queue recovery lives inside the skill or as a separate top-level tool.

## Blocker
- None at the moment. Composio GitHub connector is active. Local skill tree and Drive remain the full source; this repo is the shared control-plane surface.

## Parked
- Full binary/plate archive push (control-plane only for now).
- Live coalmine activation until the help/verbs and queue recovery are stable.
- Any Grok Bot wake-ups (explicit hard rule unless named).

## Priorities
1. Dummy-proof quickstart + verb table (this branch).
2. Recoverable work-queue verbs and pointers (same pass).
3. Open-spec skill expansion for shared agent work.
4. Coalmine flip decision.
5. Full module coverage and DNA 3-tier tightening.

---
*Update this file on every meaningful commit. Other agents: read this first.*
