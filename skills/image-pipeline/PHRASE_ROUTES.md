# Phrase Routes Pointer -- `image-pipeline` v3.2 (full verb table 2026-12-11)

Near-miss and exact phrases route here. Help is always one step away.

| Phrase Pattern (exact or near-miss) | Target Module | Script / Notes |
|---|---|---|
| `agentify`, `make an agent`, `identify as agent`, `B AGENT`, `swappy poo`, `truck stop`, `bling`, `lookbook`, `penelope`, `blingify`, `prop bling`, `slot 5` | `agentify` | `scripts/agentify_v3_compat.py` + bling_wear / lookbook / penelope extensions |
| `dollify`, `barbify`, `barbie doll`, `reverse barbie`, `barbies!!`, `plastic tier` | `barbify` | `scripts/barbify_engine.py` (4 modes) |
| `baldkit`, `dna tier 1`, `dna tier 2`, `dna tier 3`, `visual dna`, `rollback render`, `decade outfit` | `dna-router-3tier` | `scripts/dna_tier_router.py` (Tier 1 Baldkit priority) |
| `merge generate`, `scene composite`, `triad merge` | `image-merge-generate` | `scripts/merge_generate_v3.py` |
| `overlay merge`, `outfit transfer`, `hair makeup transfer`, `twister` | `image-overlay-merge` | `scripts/overlay_merge_v3.py` |
| `render video`, `image to video`, `reference video`, `extend video`, `voice clone`, `tts tags`, `youtube`, `ytdlp`, `stills or video` | `video-fancy-media` + agentify path | Decision tree in HELP.md; Tailscale + YTDLP routine |
| `render doctor`, `why didn't my image show`, `dump`, `carousel` | `screen-render-doctor` | `scripts/screen_render_doctor.py` |
| `smokeshow canary`, `compare candidate`, `flip image-pipeline` | `smokeshow-canary` | `scripts/smokeshow_canary_bridge.py` |
| `queue status`, `queue recover`, `resume queue`, `work queue`, `queue park`, `queue activate`, `recover IP-WQ` | work-queue recovery | See `QUEUE_RECOVERY.md` |
| `plan-render`, `hoard`, `marketplace`, `guest`, `wardrobe` | core CLI | `wheels/olivia_pipeline.pyz` |

Canonical global SSOT remains `skill-orchestrator/references/phrase_routes.md`. This is the local expansion.
