# Third-Party Notices

`modernindustrialization` is an **unofficial Marrow port** of
[Modern Industrialization](https://github.com/AztechMC/Modern-Industrialization).
It is not made by, endorsed by, or affiliated with AztechMC, Azercoco,
Technici4n, or upstream contributors.

## Upstream Source and Provenance

- **Repository:** `https://github.com/AztechMC/Modern-Industrialization`
- **Pinned release tag:** `2.5.14` (published 2026-11-28, Minecraft 1.21.1)
- **Pinned commit SHA:** `8f085cc9cef82169047c06f5d67c17af0fb42d76`
- **Upstream `LICENSE` blob SHA:** `a5f1ae2062e96a353509feabf5bbc52c4674dd31` (copied verbatim to `LICENSE-UPSTREAM`)
- **Upstream `README.md` blob SHA:** `a7514ee7f000250026e9a9742dbad882bd3cffaa`
- **Code license:** `MIT` (`Copyright (c) 2020 Azercoco & Technici4n`)
- **Asset license:** `CC0-1.0` (declared in upstream `README.md`, "The assets are all under CC0.")
- **Combined SPDX identifier:** `MIT AND CC0-1.0`

## Upstream Credits

- **Azercoco & Technici4n** (AztechMC): original Modern Industrialization authors and maintainers.
- **GregoriusT**: original GregTech textures adjusted by upstream.
- **Falkory**: redoing many upstream textures.
- **Spool**: crafting component textures.
- **VirtualLilith**: rotary blade texture.
- **Crowdin translation contributors**: 13 non-`en_us` localization files under `assets/modern_industrialization/lang/`.

## Clean-Room Implementation and Exclusions

- All `.blood` source code in this repository is written from scratch for standalone Marrow on Minecraft `26.4.1`.
- Zero upstream Java code, zero `thirdparty/fabricrendering` (Apache-2.0) code, zero `thirdparty/fabrictransfer` code, and zero NeoForge/Fabric/Mixin/ASM code is copied or bundled.
- Upstream GUI container background sheets (`textures/gui/container/*.png`, `textures/gui/pipe/*.png`, `textures/gui/jei/*`, `textures/gui/rei/*`) are excluded; all screens are drawn with Marrow's native Minecraft-style 9-slice bevels.
- Optional third-party mod compatibility content is excluded (`n/a` in `PARITY.md`):
  - 18 AE2-only items (`me_wire`, 16 dyed `*_me_wire`, `energy_p2p_tunnel`), their `me*.png` textures, and `me_wires` / `p2p_attunements` tags.
  - 232 conditional recipes gated on `ae_compat_loaded` (170), `ae2` (14), `create` (44), and `mekanism` (4), plus conditional third-party quarry outputs (`create`, `mekanism`, `powah`).
  - GuideME guidebook markdown bundle (`mi_guidebook/`), KubeJS, FTB Quests/Teams, Argonauts, Almost Unified, Jade, REI, and EMI plugin layers.
- Upstream `U+2014` em dashes in copied localization files were normalized to ASCII `-` to satisfy repository style rules.
- Upstream `minecraft:chain` references in 2 recipes were migrated to Minecraft `26.4.1`'s `minecraft:iron_chain`.
- `data/minecraft/tags/point_of_interest_type/acquirable_job_site.json` is held back until Marrow adds custom `PoiType` / `VillagerProfession` registration (`GAP-AA-03`).
