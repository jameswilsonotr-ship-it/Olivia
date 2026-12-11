# Feature: Quickstart Help Cards + Massive Lazy-Load Verbs

## Goal
Make the image-pipeline surface dummy-proof. If a user says a phrase that is close but not exact, the help card should still appear. Lazy-load modules should expose their verbs clearly so the agent (or another agent) can route without reading the full tree.

## Deliverables
- Expanded HELP.md / quickstart card that lists every module + its primary verbs.
- Per-module `help` verb that prints a short card.
- Phrase-route expansion so near-misses still land on the correct module and show help.
- Work-queue item for tracking recovery.

## Acceptance
- Saying "agentify help", "bling help", "dna help", or a vague "make me a picture of the truck" surfaces the relevant card without requiring exact phrasing.
- No ad-hoc scripts. All via existing CLI / module entry points.

Status: PROPOSED. Ready for other agents.
