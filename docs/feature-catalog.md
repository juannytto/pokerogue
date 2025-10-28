<!--
SPDX-FileCopyrightText: 2024-2025 Pagefault Games

SPDX-License-Identifier: CC-BY-NC-SA-4.0
-->

# PokéRogue Feature & System Catalog

This document summarizes the major gameplay, data, engine, and tooling features implemented across the PokéRogue codebase. Use the linked source files as starting points when diving deeper into individual systems.

## Game Overview
- **Genre & platform**: Browser-based Pokémon roguelite built on Phaser 3 (`src/main.ts`, `package.json`).
- **Core loop**: Procedural wave-based battles with stacked modifiers, shops, and boss milestones (`src/battle-scene.ts`, `src/battle.ts`).
- **Content footprint**: Complete Pokédex data, abilities, moves, items, arenas, encounters, and scripted events maintained under `src/data/`, `src/field/`, `src/mystery-encounters/`.
- **Licensing**: Source code under AGPL-3.0-only, docs under CC-BY-NC-SA-4.0, assets individually licensed (`LICENSES/`, `REUSE.toml`).

## Engine & Architecture
- **Scene bootstrap**: Polyfills, plugin registration, i18n, and Phaser scene loading handled in `src/main.ts` and `src/loading-scene.ts`.
- **Battle Scene**: Central orchestrator for gameplay state, UI, audio, pipelines, RNG, and persistence (`src/battle-scene.ts`).
- **Phase-driven flow**: Turn resolution composed of segregated phases managed by `src/phase-manager.ts`, `src/phase-tree.ts`, and individual phase classes in `src/phases/`.
- **Global systems**: Event bus (`src/global-event-manager.ts`), timed events (`src/timed-event-manager.ts`), dynamic queues (`src/dynamic-queue-manager.ts`), and scene-wide globals (`src/global-scene.ts`).
- **Configuration layers**: Constants exposed through `src/constants.ts`, `src/constants/` modules, and environment toggles in `src/overrides.ts` for deterministic testing.

## Game Modes & Run Structure
- **Mode definitions**: `src/game-mode.ts` enumerates Classic, Endless, Spliced Endless, Daily, and Challenge modes including trainer cadence, boss schedules, and encounter allowances.
- **Challenge modifiers**: Full challenge catalog in `#data/challenge` with runtime toggles through `GameMode.setChallengeValue` and challenge application helpers in `src/utils/challenge-utils.ts`.
- **Daily runs**: Seeded boss rotations and biome selection from `src/data/daily-run.ts`, with leaderboard-ready seeding in `GameMode`.
- **Fixed battles**: Deterministic trainer encounters tied to waves via `#trainers/fixed-battle-configs` and challenge overrides.
- **Mystery encounters**: Wave eligibility constants (`src/constants.ts`) and mode-dependent ranges computed by `GameMode.getMysteryEncounterLegalWaves`.
- **Run initialization**: Starter setup logic (`src/starting-wave.ts`), seed overrides, and start-of-run modifiers in `src/overrides.ts`.

## Player Progression & Economy
- **Game data persistence**: Session and profile data stored through `src/system/game-data.ts`, `src/system/pokemon-data.ts`, and save slots managed in `src/battle-scene.ts`.
- **Currency flow**: Money handling, loot distribution, and multipliers implemented in `src/battle.ts`, `src/modifiers/modifier.ts`, and `src/system/voucher.ts`.
- **Modifiers (items)**: Persistent and consumable buffs defined via `src/modifiers/` with tier pools (`src/modifiers/modifier-type.ts`) and unlock requirements (`src/enums/unlockables.ts`).
- **Shops & rerolls**: Shop availability per mode (`GameMode.getShopStatus`) and shop UI/logic in `src/ui/shop/` and `src/battle-scene.ts`.
- **Achievements & progression flags**: Achievement registry (`src/system/achv.ts`), unlock hooks, and repeating unlock override for QA in `src/overrides.ts`.
- **Starters & eggs**: Starter evolution, friendship, and palette data (`#balance/starters`, `src/global-vars/starter-colors.ts`), with egg tiers and hatching flows in `src/enums/egg-type.ts` and `src/eggs/`.

## Pokémon Data & Content Pipeline
- **Species database**: Canonical species stats, forms, and learnsets under `src/data/pokemon-species.ts`, `src/data/pokemon-forms.ts`, `src/data/pokemon-learnsets/`.
- **Moves & abilities**: Attribute-driven move system (`src/data/moves/`, `src/data/moves/move.ts`) and ability implementations (`src/abilities/`).
- **Type chart & enums**: Comprehensive enumerations in `src/enums/` for types, weather, statuses, battle styles, etc.
- **Fusions & variants**: Fusion mechanics handled via `src/modifiers/fusion/` and `src/sprites/variant.ts`, including experimental sprite toggles in `src/battle-scene.ts`.
- **Trainer rosters**: Trainer metadata, party setups, and AI types in `src/trainers/` with variants enumerated in `src/enums/trainer-variant.ts`.
- **Dialogue & localization keys**: Base English dialogue maintained in `src/data/dialogue.ts`, with i18n keys aligned to the `locales/` submodule.

## Combat Engine & AI
- **Turn engine**: `Battle` class (`src/battle.ts`) governs turn sequencing, level scaling, double battle support, loot, escape odds, and battle-specific RNG.
- **Phase logic**: Individual battle phases (command selection, turn start/end, resolution) implemented under `src/phases/`, wired through `PhaseManager` and `PhaseTree`.
- **Status & weather**: Dedicated modules for statuses (`src/status-effects/`), terrain, weather, and battler tags (`src/enums/battler-tag-type.ts`).
- **Damage & calculations**: Helpers for modifiers, IVs/EVs, critical overrides, and stat stage handling across `src/utils/`, `src/modifiers/`, and move attribute classes.
- **Enemy AI**: Detailed decision making documented in `docs/enemy-ai.md`, with implementation in `src/field/pokemon.ts` (`EnemyPokemon.getNextMove`, matchup scoring).
- **Queue & randomness**: Deterministic RNG helpers (`src/utils/common.ts`) with seed offsets per wave, move queues, and priority handling via `src/dynamic-queue-manager.ts`.
- **Boss structure**: Biome-dependent bosses, paradox encounters, and endless milestones encoded via `GameMode` checks and trainer configs.

## Encounters, Events & World Simulation
- **Mystery encounters**: Modular encounter definitions under `src/mystery-encounters/`, spawn weighting constants in `src/battle-scene.ts`, and save tracking through `MysteryEncounterSaveData`.
- **Timed/global events**: Time-based triggers orchestrated via `src/timed-event-manager.ts` and published through `timedEventManager` mass events.
- **Arena & biome system**: Arena backgrounds, transitions, and biome metadata sourced from `src/field/arena/`, `src/data/biomes/`, and `src/enums/biome-id.ts`.
- **Boss & trainer scheduling**: Offset gym logic and fixed battle injection in `src/battle-scene.ts`, `src/game-mode.ts`, and `src/trainers/fixed-battle-configs.ts`.

## UI, Controls & Accessibility
- **Phaser UI framework**: Custom UI layer classes in `src/ui/` including `UI`, `PokeballTray`, `ArenaFlyout`, `PokemonInfoContainer`, and overlays.
- **Input management**: Keyboard, gamepad, and touch handling centralized in `src/inputs-controller.ts`, with keybinding schemas under `src/inputs/`.
- **Touch controls**: On-screen buttons and move radial menus defined in `src/touch-controls.ts` and routed through `MoveTouchControlsHandler`.
- **Settings & preferences**: User-configurable toggles for audio, UI, battle hints, and animation speed stored via `src/system/settings.ts` and applied in `BattleScene`.
- **Tutorial & onboarding**: Tutorial flow management (`src/tutorial.ts`) and skip overrides for QA in `src/overrides.ts`.
- **Localization plumbing**: i18next setup (`src/plugins/i18n.ts`), translation keys usage guidance (`docs/localization.md`), and JSON resources via `locales/` submodule.
- **Accessibility toggles**: Type hints, vibration, touch enablement, IV visibility, and candy notifications toggled through `BattleScene` properties and settings menus.

## Audio & Visual Pipeline
- **Rendering pipelines**: Custom pipelines for sprite inversion and field effects in `src/pipelines/` (e.g., `InvertPostFX`, `FieldSpritePipeline`).
- **Animation data**: Battle animation initialization and asset loading orchestrated in `src/data/battle-anims.ts` with support for move-specific atlases.
- **Sprite handling**: Variant/experimental sprite loading logic in `BattleScene.loadPokemonAtlas`, sparkle effects (`src/field/pokemon-sprite-sparkle-handler.ts`).
- **Sound management**: BGM/SE channels, volume sliders, and fade transitions controlled by `BattleScene` using `phaser3-rex` plugins.
- **UI theming**: Theme overrides via `src/ui/ui-theme.ts`, candy bar visuals, and type-based coloring (`src/data/type.ts`).

## Accounts, Persistence & Backend Integration
- **Account lifecycle**: Guest and authenticated user flows in `src/account.ts`, backed by API calls through `src/api/pokerogue-api.ts`.
- **Session IDs & saves**: Client session key generation (`randomString`), slot migration, and localStorage namespacing in `src/account.ts`.
- **Cloud sync**: Hooks for server-side save sync and login bypass via `bypassLogin` flag (`src/constants/app-constants.ts`).
- **Overrides for QA**: Comprehensive override matrix in `src/overrides.ts` enabling deterministic battle setups, seeds, XP multipliers, and encounter forcing.

## Content Authoring, Tooling & Automation
- **Docs & guidelines**: Developer guides in `docs/` (commenting standards, localization process, enemy AI walkthrough, asset workflows).
- **Testing**: Vitest-powered suites covering battles, modes, AI, items, systems, and utilities under `test/` with domain-specific helper fixtures in `test/test-utils/`.
- **Build tooling**: Vite (`vite.config.ts`), TypeScript (`tsconfig.json`), linting via Biome (`biome.jsonc`), and formatting tasks defined in `package.json`.
- **Scripts & utilities**: Asset management, syncing, scraping, and codegen scripts under `scripts/` (e.g., `scripts/decrypt-save.js`, `scripts/sync-dist-assets.js`).
- **Docker & CI**: Containerized dev environment (`Dockerfile`), lefthook git hooks (`lefthook.yml`), GitHub Actions badges in `README.md`, and test workflow in `.github/workflows/tests.yml` (in repo but not listed in top-level tree snippet).
- **Monorepo structure**: pnpm workspace (`pnpm-workspace.yaml`), lockfile (`pnpm-lock.yaml`), and typedoc generation config (`typedoc.config.js`, `tsdoc.json`).

## Asset & Localization Pipelines
- **Asset repositories**: Art assets sourced via `assets/` with tooling to manage sprites (`scripts/asset-tooling/`, batch scripts for resizing/updates).
- **Localization submodule**: `locales/` git submodule referencing `pokerogue-locales` with workflow documented in `docs/localization.md`.
- **Manifest & caching**: Runtime `manifest.json` fetch in `src/main.ts` enabling asset versioning and offline handling.

## Testing & Quality Assurance Aids
- **Unit & integration tests**: Scenario coverage across battle logic, AI, modes, and utilities (`test/*.test.ts`, `test/battle/`, `test/ai/`).
- **Create-test scaffolding**: `scripts/create-test/` provides boilerplates and helpers for authoring new test suites.
- **Debug toggles**: RNG logging, trainer spawn suppression, and deterministic seeds toggled in `src/battle-scene.ts` (`DEBUG_RNG`) and `src/overrides.ts`.
- **Commenting standards**: Enforcement guidance in `docs/comments.md` to maintain TSDoc coverage and readability.

## Additional References
- **README**: High-level project summary, contribution guidelines, and legal notices (`README.md`, `CONTRIBUTING.md`).
- **Credits & licensing**: Contributor acknowledgements (`CREDITS.md`) and SPDX-compliant licensing per file.
- **Typedoc**: Auto-generated API documentation configured by `typedoc.config.js`, fed by TSDoc annotations in source.

Use this catalog as a map for exploring subsystems; each referenced module contains more granular documentation, TSDoc comments, and, in many cases, accompanying tests that illustrate expected behavior.
