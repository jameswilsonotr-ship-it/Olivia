# image-pipeline v3.2.0 — HELP (expanded 2026-12-11)

Print this card on `image-pipeline help`, `wardrobe help`, or any near-miss that should still surface the module.

## Dummy-proof entry
If you are not sure of the exact verb, say any of these and you will get the right card:
- agentify / make an agent / identify as agent / truck stop / bling / lookbook
- dollify / barbify / barbie / reverse barbie
- dna / baldkit / tier 1 / tier 2 / visual dna
- blingify / prop bling / slot 5
- youtube / ytdlp / stills or video
- queue / recover queue / resume / work queue

## Agentify + YouTube decision tree
When the user says `agentify` (or near-miss) and supplies a YouTube link:
1. Ask: "Stills or the actual video?"
2. If stills: extract frames, then run agentify on the chosen stills.
3. If video: offer "Launch Tailscale + YTDLP?" (routine already exists in the skill tree).
4. Confirm, then proceed. Do not assume.

## Recoverable work queues
Queues live under `references/work-queue/`. Recovery verbs:
- `queue status` — print current IP-WQ items and last known state.
- `queue recover <id>` — resume from last checkpoint if present.
- `queue park <id>` / `queue activate <id>` — explicit state change.
Document the pointer back to the module that owns the work so recovery does not require re-deriving context.

## Core commands (unchanged)
```text
VAULTS & COMPOSITING
  python3 scripts/cli.py --agent shauna|olivia|bunny|angela --version v1|v2
  python3 wheels/olivia_pipeline.pyz plan-render --mode pre_compose_v2 --agent olivia ...
  ...
(see previous HELP.md body for full CLI examples)
```

Near-miss still lands here. Update this card when new verbs are added.
