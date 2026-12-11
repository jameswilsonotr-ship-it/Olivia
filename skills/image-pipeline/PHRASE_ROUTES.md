# Phrase Routes Pointer -- `image-pipeline` v3.0

- **Canonical Global SSOT**: `skill-orchestrator/references/phrase_routes.md` (`THREE_LAYER_CONTRACT`)
- **Dynamic Voice <-> Text Delta Sync**: `olivia-boot/references/dynamic_manifest.json` <-> `DYNAMIC_FLEET_MANIFEST_LIVE` (`1c1bcP-_GGk7H2rG5pjUN45F-52Kl2Kcz3ku9hjlZa9I`)
- **Subskill Rule (`2026-09-03_agentify_subscale.md`)**: `agentify`, `barbify`, `image-merge-generate`, `image-overlay-merge`, `dna-router-3tier`, `video-fancy-media`, and `screen-render-doctor` are lazy-loaded modules inside `image-pipeline/references/modules/`, NEVER separate top-level skills or separate `smokeshow/candidates/<subskill>` entries.

| Phrase Pattern | Target Module (`image-pipeline/references/modules/`) | Script Entry |
|---|---|---|
| `baldkit`, `dna tier 1`, `dna tier 2`, `dna tier 3`, `rollback render`, `decade outfit` | `dna-router-3tier` | `scripts/dna_tier_router.py` |
| `merge generate`, `scene composite`, `triad merge` | `image-merge-generate` | `scripts/merge_generate_v3.py` |
| `overlay merge`, `outfit transfer`, `hair makeup transfer`, `twister` | `image-overlay-merge` | `scripts/overlay_merge_v3.py` |
| `barbify`, `barbie doll`, `reverse barbie`, `barbies!!` (visual lane) | `barbify` | `scripts/barbify_engine.py` |
| `agentify`, `make an agent`, `identify as agent`, `B AGENT`, `swappy poo`, `truck stop` | `agentify` | `scripts/agentify_v3_compat.py` |
| `render video`, `image to video`, `reference video`, `extend video`, `voice clone`, `tts tags` | `video-fancy-media` | `scripts/grok_video_fancy_media.py` |
| `render doctor`, `why didn't my image show`, `dump`, `carousel` | `screen-render-doctor` | `scripts/screen_render_doctor.py` |
| `smokeshow canary`, `compare candidate`, `flip image-pipeline` | `smokeshow-canary` | `scripts/smokeshow_canary_bridge.py` |
