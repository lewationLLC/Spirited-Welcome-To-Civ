# Foundation Research: tools and techniques for building Spirited

> Gathered 2026-12-15 for the functionality-first phase. Everything here is
> reference. Nothing was installed.

## From Kilo's Learned Skills library

| Need | Source | How we use it |
| --- | --- | --- |
| Planning systems | **Game Studios** (chosen workflow): `map-systems` → `design-system` | Produced `systems-index.md`; next GDDs follow `design-system` per system |
| Quick experiments | Game Studios `prototype` | One question per greybox test, with a PROCEED / PIVOT / KILL verdict |
| Dev tools | Game Studios `tools-programmer` agent | In-game debug tools: tuning panel, cheats, teleports |
| Balance | Game Studios `balance-check`, `economy-designer` | Drop rates, XP curves, rank weights |
| Testing | mattpocock `tdd`; Game Studios `test-setup` | Rules in plain C# with tests that run without Unity |
| 3D later | blender-skills (needs Blender + BlenderMCP on Kilo's PC); Poly Haven (CC0) | Art reskin phase |
| Sound later | Pixabay SFX, BeepBox, OpenGameArt | Placeholder audio |

## Outside research

### Tuning panels
- The proven pattern: a runtime panel that draws sliders over gameplay values
  (also in builds), and saves named presets as JSON. Unity's own Presets
  are editor-only, so they can't be used in a running game.
  ([Code Tuning](https://hsandt.github.io/portfolio/code-tuning),
  [Runtime Presets](https://github.com/unitycoder/unity-runtime-preset),
  [Unity Presets manual](https://docs.unity3d.com/Manual/SupportingPresets.html))
- **What we built:** an in-game panel (F1) with sliders for movement, wind,
  combat and enemy values, plus save/load presets as JSON. No packages needed.

### Open-world streaming
- Standard Unity approach: split the world into scenes and load them
  additively and asynchronously around the player, distance-based, with fog
  hiding the edges. Keep persistent logic outside the streamed scenes. The hard
  part is unloading cleanly.
  ([Unity forum: load/unload open world](https://discussions.unity.com/t/how-to-load-and-unload-a-openworld-area/828791),
  [Unity blog: scene workflow with ScriptableObjects](https://unity.com/blog/engine-platform/achieve-better-scene-workflow-with-scriptableobjects),
  [80.lv: smooth scene streaming](https://80.lv/articles/smooth-scene-streaming-with-unity3d),
  [Unity docs: occlusion with multiple scenes](https://docs.unity.com/en-us/engine/6000.3/manual/cameras/occlusion-culling/scene-loading))
- Our `GameServices` already survives scene changes, so it's the home for
  persistent state.

### Spawn tables and rare spawns
- Weighted tables (each option has a weight; roll to pick) are the standard
  drop and spawn tool. Bosses often roll a guaranteed table and a separate
  weighted rare table.
  ([Game Developer: loot tables in ARPGs](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design))
- **Bad-luck protection** raises the odds after each miss, or guarantees the
  item after N tries, to cap the worst dry streak.
  ([GameDev.net: build a pity system](https://gamedev.net/news/3360-stop-bad-rng-build-a-pity-system/),
  [OSRS: bad luck mitigation](https://oldschool.runescape.wiki/w/Bad_luck_mitigation?oldid=14802515))
- Check odds by simulation (we do this in the tests).

### Hunt loops
- Monster Hunter's loop: find tracks to fill a bar, which reveals the target;
  other monsters distract along the way; a time limit applies; finished
  hunts can be saved and replayed as "investigations".
  ([Gamepressure: tracking a monster](https://www.gamepressure.com/monster-hunter-world/tracking-a-monster/z5a776),
  [Game8: investigations](https://game8.co/games/Monster-Hunter-World/archives/306272),
  [GamerGuides: Wilds field surveys](https://www.gamerguides.com/monster-hunter-wilds/guide/getting-started/gameplay/field-surveys-and-investigations))
- **Our version:** Spirit Beast packs fill the Tracks bar; a full bar reveals
  the Greater Beast. A rare Celestial roll adds a surprise.

## Gaps to research later
- Respawn timer conventions for world bosses (MMO postmortems).
- Enemy density vs. player time per zone.
- Third-person combat camera framing for big bosses.
