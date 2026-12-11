# Feature: Agentify + YouTube Decision Tree

## Goal
When a user says "agentify" and attaches or links a YouTube video, the pipeline must ask:
1. Stills (keyframes / frame grid) or the actual video?
2. Offer to launch the Tailscale exit-node + YTDLP routine (existing spoken workflow, not yet a formal verb).

## Deliverables
- Decision tree in agentify module (or a thin router in front of it).
- Explicit verb or phrase route: `agentify youtube`, `agentify stills`, `agentify video`.
- Pointer to the Tailscale + YTDLP path (Pixel as exit node, documented in memory and system-roadmap notes).
- Keep-triple logging for whatever is produced.

## Acceptance
- Dummy user saying "agentify this youtube" gets a clear stills-or-video question before any download or render.
- No silent guessing.

Status: PROPOSED. Ready for other agents.
