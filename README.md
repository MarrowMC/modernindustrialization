# Modern Industrialization (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Modern Industrialization](https://github.com/AztechMC/Modern-Industrialization) (`2.5.14`, commit `8f085cc9cef82169047c06f5d67c17af0fb42d76`). It is not made by, endorsed by, or affiliated with AztechMC, Azercoco, Technici4n, or upstream contributors.

![Modern Industrialization on standalone Marrow](docs/cover.webp)

**Status:** `v0.0.3` (pre-release, `32/32` applicable subsystems in `PARITY.md` complete on standalone Minecraft `26.4.1`, `marrow ^0.3.10`).

## Features

- **Full content catalog:** 234 blocks, 829 items, 72 non-placeable fluids (`TBL_FLUID` + `MFLX_NO_BLOCK`) with colored-name buckets, 1 creative tab, 2 keybinds (`V` Toggle Flight, `Y` Toggle 3x3 Mining), 4 `MCRT` advancement triggers, 72 advancements, 218 loot tables, 495 tags (`include_c_tags: true`, `320 c:*` tags), 20 Overworld ore-generation features, and 14 locales (17,964 entries).
- **108 machines & 21 multiblocks:** Steam Age (Bronze & Steel), Electric Age (LV `32`, MV `128`, HV `1024`, EV `8192`, SV `128M` EU/t), Forge Hammer (181 recipes), 872 vanilla recipes, 2,074 CSR machine recipes, plus live `RecipeConversions` for smelting, stonecutting (`Cutting Machine` + lubricant), compostables (`Centrifuge` -> `Plant Oil`), and live `COOKING_FUEL` burn times with crafting remainders. Includes exact overclocking, upgrade cards, in-place `steel_upgrade`, hull-tier swaps, slot locking, auto-extract, and translucent textured `BlockState` multiblock holograms.
- **2D Nuclear Reactor simulation:** Zero-allocation fast/thermal neutron random walk, 15 fuel rods, 3 absorbables, 2 heat exchangers, 4 coolants (deuterium/tritium production), 10-substep heat diffusion, steam boiling, fuel depletion, and an interactive 2D `Itm`/`Tmp`/`Flx` GUI.
- **Multi-pipe-in-one-block logistics:** 44 pipe/cable types (17 item, 17 fluid, 10 cables), up to 3 distinct pipes per block with exact per-position multi-AABB `VoxelShape` hitboxes (centers, arms, and endpoint collars), sub-pipe pick-block, priorities, whitelist/blacklist, 21-slot filter, motor upgrades, `config_card` copy/paste and camouflage shape imitation, and cross-mod `PortBus` item/fluid/energy (configurable `FE/EU`) transfer.
- **Tanks, Barrels & Industrialist Villager:** 8 tanks with 3D fluid levels both in-world and inside inventory/held item icons (`marrow:fluid_tank`, gases float from the top), 8 barrels with 3D item/count rendering, inline item-icon tooltips, Creative survival-speed mining, and sneak-RMB wrench dismantling. Includes the `Industrialist` villager (`forge_hammer` job site, custom outfit, all 5 trade levels / 23 trades, and Hero of the Village `industrialist_gift` drops).
- **Tools, Armor & Flight:** Steam Mining Drill (3x3 mining, slowest-block speed clamping, `0.0` speed when empty, `4x` in 1x1), Diesel Mining Drill and Diesel Chainsaw (fuel-scaled `1 + EU/8` speed, `Silk Touch` / `Fortune III` toggle, shovel/axe block transforms, no break-progress reset on fuel updates, Survival and Creative anvil rename-only with combining and enchanting blocked), Wax (`minecraft:honeycomb` block transformer), Diesel Jetpack (anti-fly-kick + client-predicted vertical and elytra boost), GraviChestPlate, Portable Storage Unit, Rubber armor, Quantum armor, and Quantum Sword.

## Verification

- `marrow check . --strict-wiring`: `0` violations (`1` package, `13` edges)
- `marrow test .`: `15/15` passed (`0` refused), including `SimHost`, `MPOI`/`MVPR`, `MBLX_DYNAMIC_SHAPE`, `MITX_FLAG_NO_BREAK_RESET`, 27-box pipe shape & raycast, `DynRecipe` + `MISV` v2 `pending_drops`, 1,000-step slot-click conservation fuzz, and `@budget(max_heap_allocs: 0)`
- `marrow fuse --compile --release`: `0` warnings, `5,334` assets (`320 c:*` tags, `mcnt=1143`, `mtag=1290`, `mrcp2=872`, `mmdl=1481`, `mloc2=17964`, `8.55 MB` `.clot`)
- `marrow fuzz` (conservation & fault injection): `0` violations, `0` traps (`0x6D6172726F77` @ `0.05` and `0x4D4932353134` @ `0.25`, `200 x 100 = 20,000` steps each)
- Live headless Minecraft `26.4.1` E2E (`989/989` across scenarios, `--strict-input --strict-logs --require-runtime`, `max_unloaded_server_data: 0`, `0` traps):
  - `01_working_slice_720p`: `390/390` (`1280x720`, `guiScale: 2`, `relaunch=true`)
  - `02_ultrawide_3440x1440`: `118/118` (`3440x1440`, `guiScale: 3`)
  - `03_coload_functionalstorage_720p`: `52/52` (live `PortBus` transfer into `functionalstorage:oak_1`)
  - `04_parity_gaps_720p`: `316/316` (3D tank icons, barrel tooltip, Industrialist trades, wax, live stonecutting/compostable/fuel, Item Pipe GUI, Survival anvil, empty Steam Drill speed, Diesel Drill Fortune III, fueled Diesel Jetpack flight)
  - `05_coload_storagedrawers_720p`: `52/52` (live `PortBus` transfer into `storagedrawers:oak_full_drawers_1`)
  - `06_v002_anvil_villager_720p`: `61/61` (Creative-mode anvil rename-only + `.AnvilEval` enchant veto + `MVPR` v2 `industrialist_gift` on `v0.0.2`)

## License & Credits

- Code: `MIT` (see `LICENSE` and `LICENSE-UPSTREAM`).
- Upstream assets: `CC0-1.0` (see `THIRD_PARTY_NOTICES.md`).
- Credits: Azercoco & Technici4n (AztechMC), GregoriusT, Falkory, Spool, VirtualLilith, and upstream Crowdin translators.
