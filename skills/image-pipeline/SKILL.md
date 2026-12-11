---
name: image-pipeline
description: Deterministic Visual, Wardrobe, Bald-Kit v2, SillyTavern & Media Engine (v3.2.0). Zero ad-hoc script writing. Hosts Dual-Version 4-Agent Shelves (V1 Dressed + V2 360° Mannequins, D1 Bare Skulls, D2a Clay Hairstyles separate from D2b Hair Color, D3 #808080 Makeup, D6 Wrap-Around Garments), pre/post-gen edit_image swaps, SillyTavern marketplace browser + ephemeral guest instantiator, isolate hoard library, and lazy-loaded video/presentation modules.
---
# Image Pipeline v3.2.0 (Zero-Ad-Hoc-Script Deterministic Edition)

**Prime Directive**: NEVER write Python scripts on the fly. Execute `scripts/cli.py` or `wheels/olivia_pipeline.pyz` (backed by pre-bundled `py3-none-any` wheels `olivia_tavern_magic-1.0.0`, `olivia_image_pipeline_rt-3.2.0`, and `tavern_card-0.1.1`).

## Core Capabilities
1. **Dual-System 4-Agent Vaults (`200` Plates / `600` Keep Triples Live on Drive)**:
   - **Version 1 (`dressed`)**: `12` Makeup + `12` Hair + `12` Per-Decade Outfits (`1970s–2020s`) for Shauna V7, Olivia V2, Bunny Earless (`bunny_baseline_earless_lock: true`), and Angela (`Slot 15`).
   - **Version 2 (`baldkit_mannequin_system_v2`)**: `01` 4-View `#808080` Mannequin (`D4`), `02` Bare Skull (`D1`), `03` Uncolored `#808080` Clay Hairstyle Geometry (`D2a` — strictly separate step from color!), `04` Colored Dye Wigs (`D2b`), `05` `#808080` Makeup Masks (`D3`), and `06` 360° Wrap-Around Mannequin Garments (`D6`, incl. Bunny `RG-SEP` cab daily wear, Penelope tractor/hitch/trailer, and Slot-5 truck-stop bling).
2. **Pre-Gen Composite vs. Post-Gen `edit_image` + Pure Text-to-Image**:
   - Decide hair geometry, hair color, or makeup **ahead of time** (`plan-render --mode pre_compose_v2`), draw **new `#808080` isolates** (`--mode new_isolate`), run **pure text-based generation** (`--mode text_only`), OR change hair cut, hair color, or makeup intensity **after** creating an image (`plan-edit --base-image <id>`).
3. **Hoard Library (Garments, Makeup, Hairstyle Geometry, Hair Color)**:
   - `hoard --category garments|makeup|hairstyles_geometry|hair_colors` saves every newly isolated asset as an `ipq-078-keep/v2` Keep Triple into `assets/hoard_library/` and queues/pushes to Google Drive.
4. **SillyTavern Marketplace Browser + Ephemeral Guest Instantiator + Drive Turn Logging**:
   - Browse/download cards (`marketplace --action browse|download`) under `adult==True` & `CBR-WQ-010` quarantine (zero permanent roster mint).
   - Instantiate guests temporarily (`guest --action instantiate|turn|close`) to interact with Olivia or live Bunny (`NO_PUPPETING_BUNNY_HARD_RULE`) and log every turn to Google Drive.
5. **Voice-Session Keep-Triple Outbox & Lazy Subskills**:
   - Always writes `.keep.json` + `.prompt.md`; queues during active voice sessions and flushes on voice entry/exit. Load `references/modules/video/SKILL.md` only on video verbs and `references/modules/presentation/SKILL.md` on footer/card verbs.
