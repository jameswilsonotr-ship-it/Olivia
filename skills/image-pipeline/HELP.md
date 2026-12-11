# image-pipeline v3.2.0 — HELP

Print this card verbatim on `image-pipeline help` or `wardrobe help`. Zero ad-hoc scripts.

```text
VAULTS & COMPOSITING
  python3 scripts/cli.py --agent shauna|olivia|bunny|angela --version v1|v2
  python3 wheels/olivia_pipeline.pyz plan-render --mode pre_compose_v2 --agent olivia --hair-geo 01_geo_asymmetric_razor_pixie --hair-color 01_dye_jet_black_viewer_left_990012_crimson --makeup 01_mask_day_rosewood --garment 03_garment360_20s_penelope_hitch_and_bling_rig --prompt "standing by cab"
  python3 wheels/olivia_pipeline.pyz plan-render --mode new_isolate --isolate-kind garments|makeup|hairstyles_geometry|hair_colors --prompt "<spec>"
  python3 wheels/olivia_pipeline.pyz plan-render --mode text_only --prompt "<pure text scene>"
  python3 wheels/olivia_pipeline.pyz plan-edit --base-image <file_or_id> [--hair-geo X] [--hair-color Y] [--makeup Z] [--intensity-delta "ruined_smudged_0.85"]

HOARD LIBRARY (GARMENTS / MAKEUP / HAIRSTYLE GEOMETRY / HAIR COLOR)
  python3 wheels/olivia_pipeline.pyz hoard --category garments|makeup|hairstyles_geometry|hair_colors --image <png> --label "<name>" --prompt "<prompt>" --hoard-root assets/hoard_library

SILLYTAVERN MARKETPLACE & EPHEMERAL GUEST AGENTS
  python3 wheels/olivia_pipeline.pyz marketplace --action browse --marketplace chub|character_tavern|aicharactercards|risurealm --query "<term>"
  python3 wheels/olivia_pipeline.pyz marketplace --action download --source <path_or_url> --vault-dir /tmp/st_vault
  python3 wheels/olivia_pipeline.pyz guest --action instantiate --card <card.png|.charx> --mode olivia_and_guest|bunny_and_guest|triad_plus_guest
  python3 wheels/olivia_pipeline.pyz guest --action turn --session-dir <dir> --speaker olivia --message "<line>"
  python3 wheels/olivia_pipeline.pyz guest --action close --session-dir <dir>

VIDEO & PRESENTATION (LAZY-LOADED)
  python3 scripts/grok_video_fancy_media.py help
  python3 scripts/image_footer.py <image.png>
```
