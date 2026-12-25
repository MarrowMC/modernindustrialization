# Modern Industrialization (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Modern Industrialization](https://github.com/AztechMC/Modern-Industrialization) (`2.5.14`, commit `8f085cc9cef82169047c06f5d67c17af0fb42d76`). It is not made by, endorsed by, or affiliated with AztechMC, Azercoco, Technici4n, or upstream contributors.

![Modern Industrialization on standalone Marrow](docs/cover.webp)

**Status:** `BLOCKED_ON_CORE` (untagged working slice on `main`; awaiting Marrow core primitives listed in `PARITY.md` before tagging `v0.0.1`).

## What Works Live on Minecraft `26.4.1`

- **Full content catalog:** 234 blocks, 829 items, 72 non-placeable fluids (`TBL_FLUID` + `MFLX_NO_BLOCK`) with colored-name buckets, 1 creative tab, 2 keybinds (`V` Toggle Flight, `Y` Toggle 3x3 Mining), 4 `MCRT` advancement triggers, 72 advancements, 218 loot tables, 489 tags, 20 Overworld ore-generation features, and 14 locales (17,964 entries).
- **108 machines & 21 multiblocks:** Steam Age (Bronze & Steel), Electric Age (LV `32`, MV `128`, HV `1024`, EV `8192`, SV `128M` EU/t), Forge Hammer (181 recipes), 872 vanilla recipes, 2,074 CSR machine recipes, exact overclocking/efficiency ramp, upgrade cards, in-place `steel_upgrade`, hull-tier swaps, slot locking, auto-extract, and all 21 multiblocks including Coke Oven, Steam Blast Furnace, Electric Blast Furnace (Cupronickel/Kanthal), Distillation Tower, Large Tank (75 sizes), Fusion Reactor, Plasma Turbine, and Nuclear Reactor (4 sizes).
- **2D Nuclear Reactor simulation:** Zero-allocation fast/thermal neutron random walk, 15 fuel rods, 3 absorbables, 2 heat exchangers, 4 coolants (deuterium/tritium production), 10-substep heat diffusion, steam boiling, fuel depletion, and an interactive 2D `Itm`/`Tmp`/`Flx` GUI.
- **Multi-pipe-in-one-block logistics:** 44 pipe/cable types (17 item, 17 fluid, 10 cables), up to 3 distinct pipes per block, priorities, whitelist/blacklist, 21-slot filter, motor upgrades, `config_card` copy/paste and camouflage, and cross-mod `PortBus` item/fluid/energy (configurable `FE/EU`) transfer.
- **Tanks, Barrels & Gear:** 8 tanks (3D fluid level, gases float at top) and 8 barrels (3D item icon and count) with `MCP1` keep-contents, Steam/Diesel drills, Diesel Chainsaw, Diesel Jetpack, GraviChestPlate, Portable Storage Unit, Rubber armor, Quantum armor (with `26.4.1` 3D equipment textures), and Quantum Sword.

## Verification

- `marrow check . --strict-wiring`: `0` violations
- `marrow test .`: `12/12` passed (`0` refused), including `SimHost`, 1,000-step slot-click conservation fuzz, corrupt `MISV` save rejection, spoofed `NetC2s` rejection, and `@budget(max_heap_allocs: 0)`
- `marrow fuse --compile --release --include-c-tags`: `5,294` assets (`mcnt=1143`, `mtag=1278`, `mrcp2=872`, `mmdl=1481`, `mloc2=17964`, `8.45 MB` `.clot`)
- Live headless Minecraft `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`, `max_unloaded_server_data: 0`, `0` traps):
  - `01_working_slice_720p`: `390/390` passed (`1280x720`, `guiScale: 2`, `relaunch=true`)
  - `02_ultrawide_3440x1440`: `118/118` passed (`3440x1440`, `guiScale: 3`)
  - `03_coload_functionalstorage_720p`: `52/52` passed (live `PortBus` transfer into `functionalstorage:oak_1`)

## License & Credits

- Code: `MIT` (see `LICENSE` and `LICENSE-UPSTREAM`).
- Upstream assets: `CC0-1.0` (see `THIRD_PARTY_NOTICES.md`).
- Credits: Azercoco & Technici4n (AztechMC), GregoriusT, Falkory, Spool, VirtualLilith, and upstream Crowdin translators.
