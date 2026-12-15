# Systems Index: Spirited — Book 1

> **Status**: Draft
> **Created**: 2026-12-15
> **Last Updated**: 2026-12-15
> **Source Concept**: design/gdd/game-concept.md

---

## Overview

Spirited is an over-the-shoulder action looter: tight movement and Arkham-style
combat at the core, wrapped in an open city and valley full of repeatable
activities, hunts and bosses that pay out XP, spirit orbs and coins. Kilo's
build order is **functionality first**: movement and combat feel, then the
world's structure (zones, spawns, hunts, activities), then art and polish. Every
tuning number is exposed on the in-game **Tuning Panel** so feel can be adjusted
without code.

---

## Systems Enumeration

| # | System Name | Category | Priority | Status | Design Doc | Depends On |
|---|-------------|----------|----------|--------|------------|------------|
| 1 | Player Controller (movement, jump, flight, dash) | Core | MVP | Implemented | — | Input |
| 2 | Input | Core | MVP | Implemented | — | — |
| 3 | Third-Person Camera | Core | MVP | Implemented | — | Player Controller |
| 4 | Scene Loading / Zone Streaming (inferred) | Core | Alpha | In Design | world-activities-hunts.md | — |
| 5 | Control Panel (F1): Sandbox page (spawn/clear enemies, waves, god mode, game speed, lighting) + tuning sliders and presets | Meta | MVP | Implemented | — | Player Controller, Combat |
| 5b | Kill feel: hit-stop, flying defeated bodies, last-enemy slow-motion finisher (all tunable on the Feel tab) | Core | MVP | Implemented | — | Combat |
| 6 | Combat: strikes, counters, spells | Gameplay | MVP | Implemented | game-concept.md | Player Controller |
| 7 | Health / Damage / Blocking | Gameplay | MVP | Implemented | — | Combat |
| 8 | Mana and Stamina | Gameplay | MVP | Implemented | game-concept.md | Combat |
| 9 | Ultimates | Gameplay | MVP | Implemented (Jaun) | game-concept.md | Combat |
| 10 | Enemy AI (tiers, attack tokens, telegraphs) | Gameplay | MVP | Implemented | — | Combat |
| 11 | Boss Framework (phases, finishers) | Gameplay | Vertical Slice | In Design | story-bosses-1-3.md | Enemy AI |
| 12 | Spawning (weighted tables, respawn timers) | Gameplay | Alpha | Implemented (core) | world-activities-hunts.md | Enemy AI |
| 13 | Hunts (session flow, tracks, Greater Beast) | Gameplay | Alpha | Implemented (core) | world-activities-hunts.md | Spawning, Spirit Beasts |
| 14 | Spirit Beasts (species data, expressions, elements) | Gameplay | Alpha | Not Started | world-activities-hunts.md | Enemy AI |
| 15 | Celestial Ranks and rare spawns | Gameplay | Alpha | Implemented (core) | world-activities-hunts.md | Spawning |
| 16 | City Activities (puzzles, trials, challenges) | Gameplay | Alpha | In Design | world-activities-hunts.md | Player Controller |
| 17 | Hero Switching (Khris, Bunty, Shauna) | Gameplay | Vertical Slice | Not Started | game-concept.md | Player Controller, Combat |
| 17b | Status Effects (burning, freezing, drenched) | Gameplay | Vertical Slice | Built (Godot graybox, Dec 2026) | game-concept.md | Combat |
| 18 | XP and Spirit Orbs | Progression | MVP | Implemented | — | Save |
| 19 | Skill Trees (three branches) | Progression | Vertical Slice | Not Started | — | XP and Spirit Orbs |
| 20 | Refinement (study desk) | Progression | Alpha | Not Started | game-concept.md | XP and Spirit Orbs |
| 21 | Coins / Wallet | Economy | MVP | Implemented | — | Save |
| 22 | Drop Tables | Economy | MVP | Implemented | — | Spawning |
| 23 | Cosmetics (character, dorm) | Economy | Alpha | Implemented (greybox) | — | Wallet |
| 24 | Kiku's Forge (weapon/armor upgrades) | Economy | Alpha | Not Started | — | Drop Tables |
| 25 | Save / Load | Persistence | MVP | Implemented | — | — |
| 26 | Combat HUD | UI | MVP | Implemented (greybox) | — | Combat |
| 27 | Hunt Board UI | UI | Alpha | Not Started | — | Hunts |
| 28 | Map and Waypoints (inferred) | UI | Alpha | Not Started | — | Zone Streaming |
| 29 | Cutscenes | Narrative | Vertical Slice | Not Started | — | — |
| 30 | Telemetry | Meta | MVP | Implemented | — | — |

---

## Dependency Map

### Foundation Layer
1. Input, Save / Load, Telemetry: everything else reads or writes through them.
2. Player Controller and Camera: the game is how moving feels.

### Core Layer
1. Combat, Health/Damage, Mana/Stamina, Ultimates: depend on the controller.
2. Tuning Panel: depends on the systems it tunes.

### Feature Layer
1. Enemy AI → Boss Framework, Spirit Beasts.
2. Spawning → Hunts, Celestial rare spawns, respawnable bosses.
3. City Activities, Hero Switching, XP/Orbs → Skill Trees, Refinement, Forge.

### Presentation Layer
1. HUD, Hunt Board UI, Map, Cutscenes.

### Polish Layer
1. Art reskin, audio, VFX, accessibility.

---

## Recommended Build Order (functionality first)

1. **Movement feel** with the Tuning Panel (now).
2. **Combat feel**: the arena test (now).
3. **Spawning and Hunts** core (now), then one greybox hunt scene.
4. **Spirit Beast species** data and one Greater Beast.
5. **Myria City greybox**: districts, one of each activity type.
6. **Hero switching** (Khris next).
7. **Progression spending**: skill trees, Refinement, Forge.
8. Art and audio reskin.
