---
name: open-spec
description: Top-level open specification skill for multi-agent collaboration. Holds living specs, decision records, and cross-agent work-queue pointers while skills and pipelines are being defined or extended. Zero ad-hoc scripts. Routes to feature branches and SPEC.md files.
---
# Open Spec (Top-Level Collaboration Surface)

**Purpose**: While Olivia, Vesper, Olette, and other agents define or extend skills (image-pipeline verbs, structured pointers, decision trees, etc.), this skill is the shared place to write and recover specifications.

## How to use
- Create or update a `SPEC.md` under a feature folder or under `specs/`.
- Reference the live skill tree path and the GitHub branch.
- Use the work-queue pattern from skill-orchestrator / image-pipeline.
- Phrase routes: `open spec`, `write the spec`, `show open specs`, `recover spec`.

## Current feature specs (2026-12-11)
- quickstart-verbs-and-help-cards
- agentify-youtube-decision-tree
- structured-pointers-and-work-queues

This skill is intentionally thin. Heavy content lives in the feature branches and the live skill tree.

Status: STUB. Ready for expansion.
