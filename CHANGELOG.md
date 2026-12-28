# Changelog

## 2026-12-28 v0.0.3

### Highlights

- Fluids are counted correctly when they move between this mod and other mods. Before, amounts could be off by a factor of 81. ([#7](https://github.com/MarrowMC/modernindustrialization/pull/7))
- Fluid pipes and energy cables connect to machines and tanks of other mods. ([#7](https://github.com/MarrowMC/modernindustrialization/pull/7))
- Trash Cans accept energy from other mods, and Creative Storage Units show theirs. ([#7](https://github.com/MarrowMC/modernindustrialization/pull/7))

**Full Changelog**: https://github.com/MarrowMC/modernindustrialization/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- **Full anvil protection in Creative and Survival:** Powered drills and the Diesel Chainsaw now block enchanting and combining in both Survival and Creative modes, including modded enchantments, while still allowing rename-only when the second anvil slot is empty.
- **Industrialist Hero of the Village gifts:** Adult Industrialist villagers now throw gifts from the bundled `industrialist_gift` loot table (Steel Upgrade, Piston, Robot Arm, Basic Machine Hull, Bronze Drill, or Steel Drill) instead of the default unemployed gift table.

### Tools and Villagers

#### Improvements

- Added server-side `.AnvilEval` veto/clear handling for `steam_mining_drill`, `diesel_mining_drill`, and `diesel_chainsaw` whenever either anvil input holds a dynamic tool and the other slot is non-empty (closes `MarrowMC/marrow#901` via `MarrowMC/marrow#917`).
- Wired `MVPR` v2 `set_villager_hero_gift` on `modern_industrialization:industrialist` to `modern_industrialization:gameplay/hero_of_the_village/industrialist_gift` (closes `MarrowMC/marrow#902` via `MarrowMC/marrow#909`).

## 2026-12-26 v0.0.1

### Highlights

- **Full Modern Industrialization 2.5.14 port for Minecraft 26.4.1:** Progress from the Steam Age through Electric, Nuclear, and Quantum tiers on standalone Marrow with 234 blocks, 829 items, 72 fluids, 108 machines, 21 multiblocks, 44 pipes and cables, 72 advancements, 20 Overworld ore features, and 14 languages.
- **Exact 3-in-1 pipe hitboxes and 3D fluid tank icons:** Fit up to three distinct pipes or cables in one block with snug per-pipe hitboxes, sub-pipe pick-block, and camouflage. Carried tanks display live 3D fluid levels in the hotbar, inventory, and hand, with gases floating from the top.
- **Live recipe conversions and Industrialist villager:** Cutting Machines run vanilla and modded stonecutter recipes with lubricant, Centrifuges turn compostables into Plant Oil, Furnaces match live smelting recipes, Boilers burn any valid fuel, and the Industrialist villager trades across all 5 levels at a Forge Hammer.

### Machines, Multiblocks, and Recipes

#### Improvements

- Added 27 single-block crafting machines, 27 special machines (boilers, water pumps, turbines, diesel generators, storage units, transformers, configurable chest/tank, replicator), 33 hatches, and all 21 multiblocks with exact overclocking, upgrades, hull swaps, in-place Steel Upgrades, slot locking, and auto-extract.
- Added the zero-allocation 2D Nuclear Reactor simulation (4 sizes, 15 fuel rods, 3 absorbables, 2 heat exchangers, 4 coolants, and `Itm`/`Tmp`/`Flx` GUI views).
- Added translucent textured block holograms for missing multiblock blocks and red/green highlights for wrong blocks and valid hatch slots when holding a wrench or hatch.
- Added 872 vanilla recipes, 2,074 compiled machine recipes, 181 Forge Hammer recipes, and live conversions for smelting, stonecutting, compostables, and furnace fuels (including crafting remainders).

### Logistics, Storage, and World

#### Improvements

- Added 44 item pipes, fluid pipes, and EU cables (LV 32, MV 128, HV 1024, EV 8192, Superconductor 128M EU/t) with priorities, 21-slot whitelist/blacklist filters, motor upgrades, Config Card copy/paste and camouflage, and cross-mod `PortBus` item, fluid, and FE/EU transfer.
- Added 8 tanks and 8 barrels with keep-contents data, sneak-right-click wrench dismantling, inline barrel item-icon tooltips, and Creative-mode survival-speed mining on barrels.
- Added the Industrialist villager job site (`forge_hammer`), custom textures, and 23 trades across 5 levels.
- Added 20 Overworld ore-generation features (10 stone, 10 deepslate) and fail-closed `MISV` v2 world persistence with fault-safe drop retry and slot-write rollback.

### Tools, Armor, and UI

#### Improvements

- Added the Steam Mining Drill (3x3 mining, slowest-block speed clamping, zero speed when empty), Diesel Mining Drill, and Diesel Chainsaw (fuel-scaled speed, `Silk Touch` / `Fortune III` toggle, shovel/axe block transforms, no mining-progress reset on fuel updates, and Survival anvil renaming with enchanting blocked).
- Added Wax with full `minecraft:honeycomb` block-transformer support and `Wax On` advancement tracking.
- Added the Diesel Jetpack (vertical and elytra boost with smooth client-side velocity prediction and HUD), GraviChestPlate, Portable Storage Unit, Rubber armor, Quantum armor, and Quantum Sword.
- Added the in-game configuration screen (18 options), `V` / `Y` keybinds, and `/mi` commands.

### Known Minor Follow-Ups

- Creative-mode anvil enchanting bypasses vanilla `canEnchant` until `.AnvilEval` supports cancelling vanilla output (`MarrowMC/marrow#901`). Survival enchanting is blocked and renaming works.
- Industrialist Hero of the Village gifts currently use the default unemployed gift table until custom profession gift tables are hooked (`MarrowMC/marrow#902`).

### Credits

- Unofficial clean-room port of [AztechMC/Modern-Industrialization](https://github.com/AztechMC/Modern-Industrialization) `2.5.14` (`MIT AND CC0-1.0`). Thanks to Azercoco, Technici4n, GregoriusT, Falkory, Spool, VirtualLilith, and upstream translators.
