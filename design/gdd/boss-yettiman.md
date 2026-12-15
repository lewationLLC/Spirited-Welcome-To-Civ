# Story Boss: The Yettiman

> **Status**: In Design (draft for Kilo's review)
> **Author**: Kilo + Claude
> **Last Updated**: 2026-12-15
> **Implements Pillar**: 1 (Every fight feels heavy and earned), 4 (Black heroes at the centre)
> **Format**: Claude-Code-Game-Studios GDD skeleton (`/design-system`, commit `abc0de7`)

## Summary

A twelve-foot giant of living permafrost that wrecks Lord Jax Frost's army on
a frozen battlefield. Jaun steps in alone. The fight teaches **elemental
resistance** (fire just turns to steam on it) and **power clashes**, and it
ends with Jaun freeing the ancient warrior spirit trapped inside the ice.

> **Quick reference** — Layer: `Feature` · Priority: `Alpha` · Key deps: `Combat, Ultimate meter, Jaun kit (Air Slash, Aerrow, Windstorm), Stormcaller Spear, Boss health bar UI, Ally soldiers AI, Cutscenes`

## Overview

| | |
| ---- | ---- |
| **Where** | A frozen battlefield on the tundra near the Frozenkeep |
| **When** | **[OPEN]** Built from the existing Higgsfield scenes: Lord Jax Frost's army marches north with Crowe and three teens on wolfdogs. Is this battle **the Siege** where Jaun first uses the Stormcaller Spear? The images show him fighting with it here. |
| **Played as** | Jaun (Khris is nearby as an AI ally, see Phase 1) |
| **Drops** | A lot of XP and 2–3 spirit orbs (every story boss) |
| **Existing art** | Model sheet `7b6fa809`; fight scenes `50ec3d5f` (slam), `3b90318a` (draws club), `96364e56` (spirit-pressure roar), `583ebea8` (fire turns to steam), `686c150f` (spear vs club), `0567378f` (fist clash), `275fdb09` (hole through the chest, spirit rising) |

## Origin (Kilo, December 2026)

The Yettiman is the spirit of an **old warrior from a land far to the north**. After his village was
burned, he sailed south looking for new conquest, but he died alone in the **blizzard that sweeps the
north every year** and froze solid on the glass (the frozen surface of the Icebox country).

He had an **Indomitable Spirit**, a rare ability that only a few people in the series have. It makes them
**immune to mind control** and **incredibly resilient to adversity**. His spirit endured long after his
body died, then froze over, and he became the Yettiman.

Ties to the rest of the design:
- The ancient warrior face inside the ice and the scraps of fur (below) are this man.
- Jaun freeing the spirit at the end of the fight is the warrior finally released.
- **[OPEN]** Indomitable Spirit as a mechanic: the Yettiman ignores staggers and status effects
  (freeze, drench, burn) during set phases, and possibly a rare trait other characters can have.

## Player Fantasy

"The lord of the north just got thrown across the field. Everyone's on the
ground. I'm the one still standing."

## Detailed Design

### The creature

A giant about **12 ft tall** made entirely of **blue-white permafrost, harder
than steel**. Cracked crystalline ice skin with darker frozen depths, glowing
pale-blue eyes, frost vapor rising off him. The faint face of a **bearded human
warrior** is preserved inside the ice of his head, and scraps of ancient fur
and bronze armor are frozen into his shoulders and waist. He carries a
**massive club of solid permafrost** on his back.

**Weaknesses and resistances**
- **Fire does almost nothing**: it splashes off his chest and turns to steam (Khris learns this in the intro).
- **Lightning and wind** crack the ice: Aerrow and charged spear strikes are the damage dealers.
- **Cracks**: hits build up visible cracks on one body part at a time; a fully cracked part takes double damage until he refreezes it.

### Intro (cutscene)

The Yettiman slams down into the battlefield, leaving a crater and a ring of
blown snow. Lord Jax Frost charges in polar-bear form and is thrown through the
air, turning back into a man as he falls. Khris's fire washes over the giant
and turns to steam. The snow settles on Jaun, standing alone between the giant
and the fallen lord, with a small smirk.

### Phases

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Crater** (fists) | 100–70% | **Hammer fists**: two-handed slam, crater plus a shockwave ring (jump it). **Backhand** (counter flash). **Frost breath**: a cone that slows. Frost Army soldiers fight beside Jaun; Khris throws fire to pull its attention (it does no damage). | **Counter** the backhand, then combo while it's off balance. Air Slash and Aerrow build **cracks** on its arms. Crack both arms and it drops to one knee. |
| **2. The Club** | 70–35% | Cutscene beat: it pulls the **permafrost club** off its back and roars. **Club sweep** (wide, jump or dodge), **overhead smash** (the club sticks in the ice for 3 s), **ice spikes** that burst up along a line from the club. | Dodge the overhead smash so the club **sticks in the ice**: that's the opening. **Clash**: when the club and Jaun's spear meet (a prompt), win the button-mash to stagger it. Cracks now build on its chest. |
| **3. Spirit Pressure** | 35–0% | A pale-blue **spirit aura** flares. Every 20 s it **roars a ring of spirit pressure** that knocks out the allied soldiers (they stay down for the rest of the fight) and staggers Jaun unless he's in the air or guarding. It **refreezes** cracked parts. | Get airborne or guard when the ring comes. Break the chest cracks before it refreezes. At 10% health: the **fist clash** (Jaun's fist against its fist, shockwave rings; a timed prompt). Winning it opens the finisher. |
| **Finisher** | — | Cutscene: a single massive bolt of royal-blue lightning charges Jaun's spear; he drives it **through the Yettiman's chest**. | The giant shatters into falling ice crystals. The **ghost of the bearded warrior** rises from them; Jaun plants his spear in the snow and **bows**. |

### States and Transitions

`Intro → Phase 1 → (club drawn) → Phase 2 → (aura) → Phase 3 → Fist clash → Finisher → Outro`.
Dying restarts the current phase. Allied soldiers knocked out in phase 3 stay down after a restart.

### Interactions with Other Systems

- **Elemental resistance**: first boss that resists an element (fire). Damage numbers show "Resisted".
- **Ultimate**: Windstorm is strong here (wind cracks ice); the ultimate is still charged by landed hits only.
- **Clash prompts**: new mechanic, reused later for weapon-vs-weapon moments.
- **Ally AI**: Frost Army soldiers and Khris fight alongside, and the spirit-pressure ring knocks soldiers out.

## Formulas

- Crack meter per body part: fills from landed hits; full = 2× damage on that part for 8 s, then it refreezes.
- Fire damage to the Yettiman: × 0.1. Wind and lightning: × 1.25.
- Phase health split: 30 / 35 / 35 %.

## Edge Cases

- Jaun in the air when the spirit-pressure ring hits: no stagger.
- Club stuck in the ice during the phase change: the club frees itself in the cutscene beat.
- Player loses the fist clash: Jaun is knocked back and the Yettiman regains 5% health; the clash comes again at 10%.

## Tuning Knobs

Crack fill rate, refreeze timer (8 s), spirit-pressure interval (20 s), clash difficulty (presses needed), fire/wind multipliers.

## Visual/Audio Requirements

Pale-blue glow inside cracks, frost vapor, steam where fire hits, spirit aura and pressure ring, shattering ice crystals, the ghostly bearded warrior. Deep, slow footfalls; ice cracking under strain; a choir swell for the spirit's release.

## UI Requirements

Boss name and segmented health bar; crack meter shown on the boss's body as glowing cracks (no extra HUD); clash prompt; "Resisted" label on fire hits.

## Acceptance Criteria

- A tester can say why fire doesn't work after the intro, without being told.
- The spirit-pressure ring is avoidable every time by jumping or guarding.
- Losing the fist clash never ends the fight.

## Open Questions

1. Is this battle the Siege (Jaun's first fight with the Stormcaller Spear)?
2. Who was the warrior frozen inside the Yettiman, and does he matter later?
3. Is Khris playable here, or an AI ally as drafted?
