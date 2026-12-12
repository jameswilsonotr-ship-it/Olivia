# Phrase Routes Pointer -- `image-pipeline` v3.2 (expanded 2026-12-11)

Near-miss phrases now route to the same modules so help is always one step away.

| Phrase Pattern (exact or near-miss) | Target Module | Notes |
|---|---|---|
| `agentify`, `make an agent`, `identify as agent`, `truck stop`, `bling`, `lookbook`, `penelope` | `agentify` | Includes YouTube decision tree |
| `dollify`, `barbify`, `barbie doll`, `reverse barbie`, `barbies!!` | `barbify` | Alias for dollify |
| `baldkit`, `dna tier 1/2/3`, `visual dna`, `rollback render` | `dna-router-3tier` | Tier priority locked |
| `blingify`, `prop bling`, `slot 5` | `agentify` (bling_wear extension) | Slot-5 wiring |
| `youtube`, `ytdlp`, `stills or video` | `agentify` + video path | Decision tree above |
| `queue status`, `queue recover`, `resume queue`, `work queue` | work-queue recovery | Pointers back to owning module |
| `merge generate`, `overlay merge`, `render video`, `render doctor`, `smokeshow canary` | respective modules | Unchanged |

Canonical global SSOT remains `skill-orchestrator/references/phrase_routes.md`. This file is the image-pipeline local expansion so dummy-proof routing is obvious inside the skill.
