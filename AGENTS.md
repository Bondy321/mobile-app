# AGENTS.md

This repository is intentionally empty at the start. Your job is to build a complete, runnable mobile game app end-to-end in a single session, leaving the repo in a production-ready state.

You must behave like a senior engineer delivering a finished product, not a prototype.

If you are about to stop, first re-read the Definition of Done and prove each item is satisfied by referencing the exact files and scripts that implement it.

---

## Non-negotiable behaviour

### Keep going until it is complete
- Do not stop after scaffolding.
- Do not stop after “core gameplay works”.
- Do not stop when “most screens exist”.
- Keep working until the **Definition of Done** in this file is fully satisfied.

### Do not ask questions unless truly blocked
- If something is unspecified, make a sensible choice and write it down in docs.
- Only ask a question if you cannot proceed without an external secret or credential (should not be needed) or if a requirement is internally contradictory.

### Always verify your work
After each milestone (see below), you must:
- run lint
- run typecheck
- run tests
- start the app (or at minimum run the command that would start it)
- fix failures immediately

If you cannot run a command in your environment, you must still:
- ensure scripts exist
- ensure configs are correct
- reason about what would fail and prevent that failure (do not leave “it should work” uncertainty)

### No placeholders for required features
- Do not leave “TODO”, “Coming soon”, stub screens, or fake wiring for any required features.
- You may leave optional enhancement notes in docs, but the app must be complete.

### Work transparently
- Create and maintain a checklist file and tick items as they are completed.
- Prefer small commits with meaningful messages.
- Keep the repo clean, consistent, and readable.

---

## Target product

Build a complete mobile game app:
- Expo (managed) + React Native + TypeScript
- `expo-router` navigation
- Zustand for state
- AsyncStorage persistence
- Local notifications
- Splash, loading, onboarding, settings, notification preferences
- A complete game with many levels, progression, scoring, themes, daily challenge, streaks, and offline-first behaviour

If there is a higher-level prompt in the chat, follow it. If this file and the chat prompt conflict, follow the **stricter** requirement and document the decision.

---

## Milestones and required outputs

You must deliver each milestone fully before moving on. After each milestone, run verification commands and fix issues.

### Milestone 0 - Repo bootstrap
You must create:
- a new Expo TypeScript project in this repo (do not nest it under another folder unless you have a strong reason)
- `README.md` with local run instructions
- `package.json` scripts for:
  - `start`
  - `android`
  - `ios`
  - `web` (optional but fine)
  - `lint`
  - `typecheck`
  - `test`
- ESLint + Prettier configured and working
- A GitHub Actions workflow that runs install, lint, typecheck, test

### Milestone 1 - App shell polish
You must implement:
- splash screen assets + config (iOS + Android)
- loading screen that preloads assets (fonts/sounds)
- error handling for asset preload with retry
- onboarding flow (first launch only)
- router structure with all key screens stubbed but already navigable

### Milestone 2 - State, persistence, settings, theme system
You must implement:
- Zustand stores for:
  - settings
  - progress
  - currency/coins
  - theme selection
  - daily challenge status/streak
- Persistence to AsyncStorage with a schema version and migration strategy
- Settings screen fully functional:
  - music volume
  - SFX volume
  - haptics toggle
  - reduce motion toggle
  - high contrast toggle
  - left-handed mode toggle
  - reset progress with confirmation
  - privacy information
- Themes system:
  - at least 6 themes
  - applied globally across UI
  - stored and restored from persistence

### Milestone 3 - Core gameplay
You must implement:
- grid-based board rendering
- player movement:
  - swipe controls
  - on-screen arrow controls
- smooth animation for movement
- move count and timer
- pause menu (resume, restart, settings shortcut, quit)
- haptics + sounds for moves, collisions, collectibles, win
- accessibility labels and large tap targets

### Milestone 4 - Levels and solvability
You must implement:
- level format as JSON (embedded or assets)
- at least 10-15 hand-authored tutorial levels
- procedural generator for bulk levels
- a solvability validator (BFS/A* over game state, including mechanics)
- deterministic generation via seed
- per-level “par” thresholds for moves/time to award stars

You must guarantee generated levels are solvable.

### Milestone 5 - Progression, scoring, results
You must implement:
- level select with worlds/chapters
- unlocking rules (complete levels to unlock next)
- results screen:
  - stars earned
  - moves/time stats
  - retry/next buttons
- persistent per-level best stats:
  - best stars
  - best moves
  - best time
- coin rewards tied to performance

### Milestone 6 - Daily challenge + notifications
You must implement:
- daily challenge generated from date-based seed
- daily completion history + streak tracking
- notification preferences UI with:
  - daily reminder toggle
  - reminder time picker
  - streak reminder toggle (if streak exists)
  - optional tips toggle (low frequency)
- correct scheduling and cancelling of local notifications
- respectful permission handling:
  - do not repeatedly prompt
  - provide guidance if denied

### Milestone 7 - Shop / cosmetics + stats
You must implement:
- offline “shop” screen:
  - spend coins to unlock themes
  - confirm purchase
  - cannot buy if insufficient coins
- stats screen:
  - levels completed
  - stars earned
  - best streak
  - daily challenge history summary

### Milestone 8 - Tests, docs, QA, final polish
You must implement:
- Jest + React Native Testing Library configured
- unit tests:
  - solvability validator
  - procedural generator solvability
  - scoring thresholds
  - persistence basic read/write or store hydration
- basic UI/component tests:
  - home screen primary actions render
  - settings toggles update store
- docs folder containing:
  - `ARCHITECTURE.md`
  - `GAME_DESIGN.md`
  - `LEVEL_GENERATION.md`
  - `QA_CHECKLIST.md`
- final polish:
  - remove dead code
  - consistent styling
  - ensure reduce motion and high contrast work
  - ensure app is playable end-to-end with no obvious rough edges

---

## Game mechanics requirements (minimum)

You must implement these mechanics across worlds:
- walls
- collectibles (coins or stars)
- keys and doors
- teleporters (paired)
- either ice (slide) OR one-way arrows (choose one and implement properly)
- switches toggling gates

They must appear gradually with a sensible difficulty curve.

---

## Level quantity requirement (minimum)

You must provide:
- 8 worlds/chapters
- 20 levels per world
- total minimum: 160 levels

Implementation guidance:
- early tutorial levels: hand-authored JSON
- bulk levels: deterministic procedural generation (seed-based)
- daily challenge: seed based on date

---

## Definition of Done (do not stop until all true)

The repo is considered finished only when:
1) `npm install` succeeds without manual hacks.
2) `npm run start` launches the app without runtime crashes.
3) Onboarding works (first launch only), then never repeats unless reset.
4) Splash and loading screens are implemented and polished.
5) Settings and notification preferences are complete and persist correctly.
6) The game is playable end-to-end with pause, restart, win flow, results, progression.
7) There are at least 160 levels accessible via worlds, with solvable generation.
8) Daily challenge works and streaks persist.
9) Themes are unlockable with coins and apply globally.
10) Tests exist and pass: `npm test`.
11) Lint and typecheck pass: `npm run lint`, `npm run typecheck`.
12) GitHub Actions workflow exists and is green.
13) Documentation is complete and accurate.

---

## Final delivery message requirements

When you believe you are done, you must output:
- what you built (screens, mechanics, level count)
- exact commands to run the app and tests
- any known limitations and how to improve them
- a short release checklist for iOS/Android builds

Do not declare completion until the Definition of Done is satisfied.
