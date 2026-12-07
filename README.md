# swrl-ar-mill1000

Pre-baked per-colour AR files (USDZ) for the Mill 1000 in-ground trash can —
the direct-link set, served via GitHub Pages.

Naming: `trash-can-mill1000-<colour>.usdz`

- Colours: the 17 chart colours (12 standards + 5 stone finishes).
- Matte treatment (Dec 6, 2026): standards + sandstone at roughness 0.90
  with fine-sand / sandstone normal maps; millstone, greenstone, bluestone,
  greystone at roughness 0.52 with speckle textures. New chart hexes:
  dark-green #2e4744, sandstone #a48a70.
- Split: Lid z 46–68.2", Can z 0–46" (collar in the Lid, per Dean Dec 6).
  Full unit incl. below-ground tank, 25" dia x 68.2" tall.
- Every entry inside each .usdz is STORED (uncompressed) — iOS Quick Look
  refuses compressed entries.

The live product page AR uses the on-demand service instead
(https://swrl-usdz-service.onrender.com); this repo is the pre-baked
direct-link set. Build scripts live in the main workspace under
`colour-switcher/trash-can/mill-1000/` (build_all_usdz_1000_matte.sh).

Published via GitHub Pages at https://swrl-drop.github.io/swrl-ar-mill1000/
