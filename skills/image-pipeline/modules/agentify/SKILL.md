---
name: agentify
parent: image-pipeline
layer: 2
script: scripts/agentify_v3_compat.py
---
# Module: `agentify` v3.0 (100% Vesper-Compatible Inbound & Roster Bridge)

Locked subscale inside `image-pipeline` (`2026-09-03_agentify_subscale.md`: NEVER stage as a standalone top-level skill).

## Vesper <-> Olivia Cross-Platform Compatibility Contract
1. **Inbound Law (`RG-SEP`)**: Inbound user photos/frames = `0_SOURCE` ONLY (`NEVER Plate A`!). Multi-frame sets = 1 candidate; default output = `0 A B C D` (`0` source, `A` photoreal `#808080` lock, `B` heat/glamour, `C` stylized/cel, `D` 4-view `#808080` rig/mannequin).
2. **16-Agent Mannequin & 6-Slot Schema Parity**: Maps Olivia ordinals (`A, B, K, G, V, F, O, P, R...`) 1:1 onto Vesper rigs (`M00-M14B` + `Slot 15 Angela`) and Slots `0-5` (`Slot 0` Shader/Optics, `Slot 1` Foundation, `Slot 2` Core Outfit, `Slot 3` Outerwear, `Slot 4` Footwear, `Slot 5` Identity Bling/Props, GSM `40/120/280/600`).
3. **Locked Extensions Preserved**: `lookbook.py` (`swappy poo`), `bling_wear.py` (`truck stop` 94-plate Love's catalog), `penelope_cli.py` (`61-LEGS` & Look 19 `WRAP ADD`), and `liaison_bridge.py` (`+barbiosa-liaison` / `+olivia.inbox` `[PHONE-QA]`).
