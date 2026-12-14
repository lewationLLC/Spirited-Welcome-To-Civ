# Story Bosses 1–3: The Sand Serpent, The Beast, The Colossus Celestial

> **Status**: In Design (draft for Kilo's review)
> **Author**: Kilo + Claude
> **Last Updated**: 2026-12-14
> **Implements Pillar**: 1 (Every fight feels heavy and earned), 4 (Black heroes at the centre)
> **Format**: Claude-Code-Game-Studios GDD skeleton (`/design-system`, commit `abc0de7`)

## Summary

The first three story bosses, all fought as Jaun. Each one teaches one more
piece of the combat: the Sand Serpent teaches **dodge then punish**, the Beast
teaches **counters and using the arena**, and the Colossus Celestial teaches
**fighting something huge, in the air and on its body**.

> **Quick reference** — Layer: `Feature` · Priority: `Vertical Slice` (Serpent is `MVP`-adjacent) · Key deps: `Combat (melee, spells, mana/stamina), Ultimate meter, Jaun movement kit, Boss health bar UI, Cutscenes`

## Overview

| # | Boss | Where | Stage | Teaches | Phases |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 1 | **The Sand Serpent** | Eye of the storm, over the Shifting Sands | Stage 1, end of Act 1 | Read the tell, dodge, punish the opening | 3 |
| 2 | **The Beast** | Dark Tournament cage, fight 3 of 3 | Stage 1, Act 2 | Counter prompts; turn the cage against it | 3 |
| 3 | **The Colossus Celestial** (an Alpha Celestial) | The Bridge into Myria City | Stage 2, Chapter 1 | Fight a giant: break its legs, fly, climb its body | 3 + finisher |

Jaun at this point is mostly martial arts (kicks, jumping and spinning
attacks) with weak wind spells: double jump, flight, wind dash and a short
gust. No boss here should need spells to win; spells make it easier.

## Player Fantasy

**Serpent**: "I'm small, but I'm faster than the desert." **Beast**: "Every
punch I take, I give back harder." **Colossus**: "Everyone on that bridge
ran. I went up."

## Detailed Design

### Core Rules (all three bosses)

1. **One boss health bar** across the top of the screen, split into phase segments. A phase ends when its segment empties; nothing carries over.
2. **Tells before every heavy attack**: a sound, a glow or a wind-up pose at least **0.6 s** before the hit (Serpent and Colossus: also a ground or shadow marker).
3. **Openings**: after certain attacks the boss is **stunned or stuck** for a few seconds. Hits in an opening do **1.5× damage** and charge the ultimate faster.
4. **Blocked hits don't charge the ultimate** (concept rule). Bosses block or armor up between openings, so hitting at the wrong time wastes stamina.
5. **Counters (Arkham-style)**: attacks marked with a blue flash over the attacker can be countered with the counter button for a big hit. The Serpent has none, the Beast introduces them, and the Colossus has a few.
6. **Checkpoints**: dying restarts the current phase, not the whole fight.
7. **Phase change**: a short camera beat (1–3 s, skippable after first viewing); the boss refills nothing.

### Boss 1: The Sand Serpent

**Setup.** The storm flight section ends with the boss health bar appearing
out of nowhere. Jaun drops into a round clearing in the eye of the storm. The
floor is the **Shifting Sands**; a few broken **rock pillars** stand in it.
The storm wall is the arena edge (touching it pushes Jaun back in).

**The creature.** A giant serpent of sand-colored scales with ridged armor
plates along its back. Only its head and the front of its body leave the sand
at first. Weak points: the **soft throat** under its jaw, then the **cracked
plates** on its back in phase 3.

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Hunter** | 100–65% | **Burrow and lunge**: a ripple line in the sand tracks Jaun, then the head bursts out under him. **Bite snap**: two quick bites at close range. **Sand spit**: a lobbed ball of sand that blinds (screen dusts over) for 2 s. | Dodge the lunge at the last moment. A missed lunge leaves the head **stuck in the sand for 3 s**: kick combo the throat. |
| **2. Sinking Sands** | 65–30% | The floor starts **sinking in rings** (quicksand slows Jaun and drains stamina). The Serpent circles under the sand and **tail-sweeps** across the arena (jump over it). **Rock pillar slam**: it coils round a pillar and crushes it. | Stay on the pillars and firm ground; double jump the tail. Lure it into slamming a pillar: it's **dazed for 4 s** among the rubble. Every pillar it breaks shrinks the safe ground, so the phase gets harder over time. |
| **3. Storm Rider** | 30–0% | The Serpent rises **fully out of the sand into the storm wall** and swims through the air around the clearing. **Dive bomb** from the storm wall (shadow marker on the ground). **Sand cyclone**: it spins, pulling Jaun in. | When it dives and misses, it slams into the ground and its **back plates crack**. Jaun **takes flight** (first time flight is needed in a boss), lands on its back and kicks the cracked plates. Three cracks broken = finisher. |

**Finisher (cutscene or QTE **[OPEN]**)**: Jaun drives a spinning kick into the
last plate; the Serpent collapses back into the Shifting Sands, and the storm
starts to clear. Hands off to Act 2 (Duneport).

**Sol**: **[OPEN]** Is Sol in the fight? Options: she's thrown clear and
watches; or she helps once per phase (a sun flash that stuns it); or she's
the reason Jaun can't leave (protect her). The draft assumes she watches.

### Boss 2: The Beast

**Setup.** Fight 3 of 3 in the Dark Tournament's **cage arena** under the
Breach. Fights 1 and 2 are ordinary fighters that teach the counter prompt.
The cage is round, about 20 m across, with chain-link walls and a crowd
pressed against them. There's no ring-out; it's a knockout fight.

**The creature.** A huge, beast-like fighter, not quite a man (see the
existing "beast-like silhouette" image for mood): hunched, long arms, claws,
twice Jaun's height. Heavy armor on its shoulders and back, bare chest.
**[OPEN]** Is it a man transformed, a beast-man race (like the Grimshire
wolf-men), or something else? Is it connected to anyone in the story?

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Brawler** | 100–60% | **Claw combo** (3 hits, the third has a counter flash). **Charge** across the cage. **Grab** (unblockable, red flash): if caught, mash to break free or take big damage. | **Counter** the third claw for a heavy hit. **Dodge the charge** so it smashes into the cage wall: it's **tangled in the chain-link for 3 s** (opening). |
| **2. Wall Crawler** | 60–25% | The Beast climbs the cage walls and **pounces from above** (shadow marker). **Cage shake**: it rattles the cage and Jaun staggers if he's touching a wall. The crowd starts throwing junk into the cage (small damage, random). | **Gust** it off the wall mid-climb (first required use of a spell; costs mana) or dodge the pounce: a missed pounce leaves it **face-down for 3 s**. |
| **3. Frenzy** | 25–0% | Faster, every claw combo has a counter flash, and it **roars** (a ring of force that knocks Jaun back unless he jumps it). Each counter it eats makes it angrier and faster. | A rhythm fight: counter, counter, counter. Three counters in a row = **stagger**, then a long combo. The crowd starts chanting for Jaun. |

**Finisher**: Jaun leaps off the cage wall and drives a flying kick into its
chest; the Beast goes through the cage door. Crowe's cutscene follows.

### Boss 3: The Colossus Celestial (an Alpha Celestial)

**Setup.** The Bridge into Myria City, the first chapter of Stage 2. A long
stone bridge over a deep river gorge, full of people and Academy students
running. The Colossus walks up the gorge and steps onto the bridge. The other
students flee; only the students on the bridge see what Jaun does.

**The creature.** Like every Celestial: **pale white, smooth marble-like**,
featureless, with faint light inside its cracks. The Colossus is enormous:
roughly **25–30× Jaun's height**, so its legs fill the bridge. When it's
defeated the marble **breaks apart and dissipates** into white dust and light.

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Footfall** (on the bridge) | 100–65% | **Stomp**: a huge foot comes down (shadow marker grows), shockwave ring after. **Sweep**: a hand drags along the bridge (jump or fly over). **Marble shards**: chips fall from its body as small homing projectiles. Civilians are on the bridge: **[OPEN]** fail state if they die, as in the Breach hostage fight, or just scenery? | Dodge a stomp: the foot is **planted for 4 s** and its **ankle cracks glow**. Kick the glowing cracks. Crack both ankles and it **drops to one knee**, smashing part of the bridge. |
| **2. Ascent** (on its body) | 65–25% | The bridge breaks; Jaun **flies** up to it. Like a Wukong giant fight, he lands on its body: **knee → hip → shoulder**. It tries to **swat** him (a big hand, red flash: fly clear) and **shakes** (hold on, stamina drains). **Shard storms** fill the air between platforms. | Break the **glowing crack** at each stop (knee, hip, shoulder) with combos. Running out of stamina while it shakes = thrown off; fly back on. |
| **3. Heart** (at its chest) | 25–0% | Jaun hovers at its chest while it tries to crush him with both hands (**clap**: dodge up or down) and fires a **beam of white light** from the chest crack. | Dodge the clap; while its hands are apart, hit the chest crack. The ultimate meter is **forced full** at 5% health. |
| **Finisher** | — | Jaun's **ultimate** (first time the game shows it at full power): a scripted punch or spear strike straight through the Colossus's chest (matching the existing "permafrost giant with a hole through its chest" composition). | The Colossus breaks apart into marble chunks that **dissipate into white dust** before they hit the river. |

**[OPEN]** Does Jaun have the Stormcaller Spear yet, or is the finisher bare-handed?

### States and Transitions

`Intro cutscene → Phase 1 → (segment empty) → Phase beat → Phase 2 → Phase beat → Phase 3 → Finisher → Outro cutscene`.
Death in any phase → restart that phase with full player health and mana, ultimate meter kept at its value from the phase start.

### Interactions with Other Systems

- **Combat**: landed hits charge the ultimate; blocked or armored hits don't.
- **Mana/stamina**: Serpent phase 2 quicksand and Colossus phase 2 shaking drain stamina; the Beast phase 2 needs mana for Gust.
- **Movement kit**: flight is required in Serpent phase 3 and Colossus phase 2.
- **Loot/progression**: each boss drops a guaranteed reward **[OPEN]** (e.g. a skill-tree point, spirit orbs, or a fixed item).
- **Telemetry** (already in the greybox): log phase reached, deaths per phase and time per phase for tuning.

## Formulas

- **Opening damage** = base hit damage × 1.5.
- **Ultimate charge per landed hit** = hit damage × charge rate (Jaun's rate is the slowest, since his ultimate is the strongest). Blocked hits add 0.
- **Phase health**: Serpent 35 / 35 / 30 %, Beast 40 / 35 / 25 %, Colossus 35 / 40 / 25 %.
- Starting numbers for tuning; real values come from the prototype.

## Edge Cases

- Jaun flies out of the Serpent clearing: the storm wall pushes him back and does small damage.
- Jaun stays in the air the whole Colossus phase 1: flight drains stamina, so he must land; the Colossus swats anything hovering for more than 6 s.
- Beast tangled in the cage at the moment it changes phase: the phase beat waits until it's free.
- Player has no mana in Beast phase 2: a wall pounce miss still opens it up, so Gust is helpful, not required.

## Dependencies

Combat system, ultimate meter, Jaun movement kit (exists), boss health bar UI,
cutscene system, checkpoint system, telemetry (exists).

## Tuning Knobs

Tell length (0.6 s minimum), opening lengths (3–4 s), opening damage multiplier,
phase health splits, Beast frenzy speed-up per counter, Colossus swat timer (6 s),
quicksand slow and stamina drain.

## Visual/Audio Requirements

- **Serpent**: sand-gold scales, darker armor plates that crack to show glowing cracks; sand ripple tracking line; orange-brown storm wall.
- **Beast**: dark fur, scarred hide, heavy shoulder armor; cage of chain-link and iron, torches, packed crowd.
- **Colossus**: pale white marble, smooth and featureless, glowing cracks; dissipates into white dust and light; stone bridge over a gorge with Myria City behind.
- Each boss gets its own music cue; the Colossus finisher gets a silence beat before the hit.

## Game Feel

Hits land hard (Arkham). Every opening should feel like a reward: a short
hit-stop on the first hit, a camera nudge, a bigger sound.

## UI Requirements

Boss name and segmented health bar at the top; counter flash (blue) and
unblockable flash (red) over the boss; ground markers for stomps and dives.

## Cross-References

- [game-concept.md](game-concept.md) — combat, ultimates, Celestials
- [stage-1-mission-flow.md](stage-1-mission-flow.md) — where each fight sits

## Acceptance Criteria

- A first-time player beats the Serpent in under 10 minutes without using spells.
- Every heavy attack has a tell a tester can name after one death.
- Blocked hits never move the ultimate meter (automated test).
- The Colossus finisher plays the full ultimate every time, even if the meter was already used in the fight.

## Open Questions

1. Sand Serpent finisher: cutscene or button prompt?
2. Sol in the Serpent fight: watches, helps, or needs protecting?
3. What is the Beast, and is it tied to anyone in the story?
4. Colossus fight: do civilians on the bridge cause a fail state?
5. Does Jaun have the Stormcaller Spear by The Bridge?
6. What does each boss drop?

---

## Reference images to generate (Higgsfield)

To match the existing Higgsfield images (Nov 18–27, `nano_banana_2`), every
prompt starts with the same style line those use:

> Vibrant modern TV anime key frame, clean line art, cel shading, cinematic lighting, no text, no watermark.

| # | Image | Prompt (after the style line) |
| ---- | ---- | ---- |
| 1 | Serpent model sheet | Creature model sheet on a plain light-gray background: a giant desert serpent with sand-gold scales and ridged dark armor plates along its back, soft pale throat under a wide jaw, front view, side view, head close-up. |
| 2 | Serpent rising | Warm orange-brown palette. Inside the calm eye of a huge sandstorm, a giant sand serpent bursts out of shifting sand dunes, sand pouring off it; a lone 16-year-old Black boy with long dark locs, gold hoop earrings, mid-air in the foreground, broken rock pillars around. |
| 3 | The Beast model sheet | Creature model sheet on a plain light-gray background: a huge hunched beast-like fighter, not quite a man, twice a teenager's height, long arms, claws, dark fur and scarred hide, heavy iron shoulder armor, bare chest; front, side, back views. |
| 4 | Cage fight | Dark torchlit palette. An underground chain-link cage arena packed with a shouting crowd; the hunched beast fighter clings to the cage wall above a 16-year-old Black boy with long dark locs who crouches ready to dodge. |
| 5 | Colossus model sheet | Creature model sheet on a plain light-gray background: a colossal humanoid made of pale white smooth marble, featureless face, faint white light glowing in thin cracks across its body; front and side views with a tiny human figure for scale. |
| 6 | The Bridge | Cold pale palette. A colossal pale-white marble giant steps onto a long stone bridge over a deep river gorge, people and teenagers in charcoal academy uniforms running; a futuristic-classical city behind; one 16-year-old Black boy with long dark locs flies up toward its knee. |
| 7 | Colossus defeat | A colossal white marble giant with a hole through its chest breaks apart into chunks that dissolve into white dust and light before hitting the river below; a lone boy hovers in front of it, fist extended. |

Reuse Jaun's existing model sheet (generation `dc2c75b2`) as the reference
image for #2, #4, #6 and #7 so he stays on-model.
