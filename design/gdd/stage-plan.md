# Build stages (from Kilo, 2026-12-15)

## Stage 1: the base (now)
A Control Panel (F1) with buttons and sliders to test everything quickly:
- **Sandbox page**: spawn any enemy type (1-12, in front or in a ring), defeat all
  (with effects) or remove all, enemies stand still, arena waves (auto on/off,
  next wave now, restart), god mode, endless mana and stamina, fill the Windstorm
  meter, back to start point, game speed and pause, lighting (Day, Golden hour,
  Dusk, Night, Overcast presets plus sun, ambient, sky and fog sliders).
- **Feel tab**: every number behind hit-stop, camera shake, flying bodies and
  the last-enemy finisher.
- All the earlier tuning tabs (Movement, Wind, Combat, Spells, Camera, Enemies, Hunts).

**Clearing enemies must feel satisfying, the last enemy of a wave most of all.**
Every hit: a split-second freeze and a small camera shake. Every kill: the body
flies away from the hit and breaks into pieces. Last enemy of a wave: a longer
freeze, slow motion that eases back, a camera zoom, a gold shockwave, a flash and
a "WAVE CLEAR" (or "ARENA CLEARED") banner.

## Stage 2: best possible version
Three priorities, in this order of trade-off when they clash: the game must be
**maximally fun**, with **top-tier visuals** and **deeper simulation**.
- Visuals: render pipeline upgrade (URP with post-processing), real characters
  (Kilo can upload reference videos for modelling and motion), VFX for wind,
  impacts and the finisher, lighting per district.
- Simulation: crowds and traffic in Myria City, Spirit Beast behaviour (packs,
  territory, elemental reactions), destructible props, day and night.
- Fun: enemy variety and combos, the Hunt Board loop, city activities.
- Outside tools: candidate GitHub repos and packages get scanned with The Forge's
  Repo Scanner and approved by Kilo before anything is installed.
