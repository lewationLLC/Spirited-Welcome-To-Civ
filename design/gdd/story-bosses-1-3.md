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
gust. The Serpent is the exception: it's fought entirely in the air with
wind spells (Wind Slices and Aerrow) from inside the Aerosphere.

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
out of nowhere. Jaun flies into a round clearing in the eye of the storm,
above the **Shifting Sands**. **Sol rides on Jaun's back the whole fight and
watches**; she doesn't fight and can't be hurt. The whole fight is in the air:
Jaun **orbits the Serpent inside his Aerosphere** (his sphere of wind).

**Controls in this fight.** The Aerosphere orbits the Serpent automatically;
the player moves up/down and forward/back along the orbit, dodges, and fires:
- **Wind Slices**: quick blades of wind; cheap on mana; the main attack.
- **Aerrow**: an extremely high-PSI, concentrated streak of wind that can tear
  through city blocks. It needs a long charge; it's the big hit that breaks
  armor and ends the fight.

**The creature.** A giant serpent of sand-colored scales with ridged dark
armor plates along its back. Weak points: the **soft throat** under its jaw,
then the **back plates** once they crack.

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Hunter** | 100–65% | Only its head and front leave the sand. **Lunge**: it bursts up out of the sand at the Aerosphere (a ripple in the sand below tracks Jaun first). **Sand spit**: a lobbed ball of sand that blinds (screen dusts over) for 2 s. | Dodge the lunge at the last moment; at the top of a missed lunge its **throat is exposed for 3 s**: Wind Slices to the throat. |
| **2. Storm Rider** | 65–30% | It rises **fully out of the sand** and swims through the storm wall around the orbit. **Tail lash** cuts across the orbit path (move up or down). **Sand cyclone** pulls the Aerosphere in. **Spit volleys** (three in a row). | Wind Slices on its back while it's in the open. Each tail lash it misses leaves its back facing Jaun: focus one plate until it **cracks**. Three cracked plates ends the phase. |
| **3. Armored Fury** | 30–0% | It coils around the eye of the storm, its plates **hardened with sand** (Wind Slices bounce off). **Dive** through the orbit; **cyclone** gets stronger. | Wind Slices only charge **Aerrow** now. When it's full, line up a dive the Serpent misses and fire **Aerrow** through a cracked plate. Two Aerrow hits end the fight. |

**Finisher.** The *finisher* is the final blow that ends a boss fight. Here it
is a short cutscene triggered by the last Aerrow: the wind streak tears
through the Serpent, which falls back into the Shifting Sands, and the storm
starts to clear. Hands off to Act 2 (Duneport).

**[OPEN]** Is Aerrow Jaun's ultimate (charged by landed hits like every
ultimate), or a separate spell he learns here?

### Boss 2: The Beast

**Setup.** Fight 3 of 3 in the Dark Tournament's **cage arena** under the
Breach. Fights 1 and 2 are ordinary fighters that teach the counter prompt.
The cage is round, about 20 m across, with chain-link walls and a crowd
pressed against them. There's no ring-out; it's a knockout fight.

**The creature.** A huge, beast-like fighter, not quite a man (see the
existing "beast-like silhouette" image for mood): hunched, long arms, claws,
twice Jaun's height. Heavy armor on its shoulders and back, bare chest.
It fights for the **Yikiza Clan**: it belongs to **Goldjaw**, an enemy who
comes up again in Book 5 when Khris goes to the Guild of Gold. **[OPEN]** Is
the Beast a man transformed, a beast-man, or a creature Goldjaw keeps?

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Brawler** | 100–60% | **Claw combo** (3 hits, the third has a counter flash). **Charge** across the cage. **Grab** (unblockable, red flash): if caught, mash to break free or take big damage. | **Counter** the third claw for a heavy hit. **Dodge the charge** so it smashes into the cage wall: it's **tangled in the chain-link for 3 s** (opening). |
| **2. Wall Crawler** | 60–25% | The Beast climbs the cage walls and **pounces from above** (shadow marker). **Cage shake**: it rattles the cage and Jaun staggers if he's touching a wall. The crowd starts throwing junk into the cage (small damage, random). | **Gust** it off the wall mid-climb (first required use of a spell; costs mana) or dodge the pounce: a missed pounce leaves it **face-down for 3 s**. |
| **3. Frenzy** | 25–0% | Faster, every claw combo has a counter flash, and it **roars** (a ring of force that knocks Jaun back unless he jumps it). Each counter it eats makes it angrier and faster. | A rhythm fight: counter, counter, counter. Three counters in a row = **stagger**, then a long combo. The crowd starts chanting for Jaun. |

**Finisher**: Jaun leaps off the cage wall and drives a flying kick into its
chest; the Beast goes through the cage door. Crowe's cutscene follows.

### Boss 3: The Colossus Celestial (an Alpha Celestial)

**Setup.** The Bridge into Myria City, the first chapter of Stage 2. A long
stone bridge over a wide river, with Myria City behind it. The Colossus stands
**in the river overlooking the bridge, its knees underwater**, and attacks the
bridge and the city. **Jaun and Khris take off into the air from the bridge
and fight it together.** Khris is an AI partner here (he becomes playable the
next day). Jaun has **no spear** in this fight: he doesn't use the Stormcaller
Spear until the Siege at the end of Act 2.

**Fail state.** **The city has its own health bar.** The Colossus's attacks on
the bridge and the city lower it; if it reaches zero, the mission fails.
Civilians themselves are scenery.

**The creature.** Like every Celestial: **pale white, smooth marble-like**,
featureless, with faint light inside its cracks. The Colossus is enormous:
roughly **25–30× Jaun's height**, waist-deep in the river. When it's defeated
the marble **breaks apart and dissipates** into white dust and light.

**Working in tandem.** The Colossus focuses one twin at a time (its head turns
toward its target, and a marker shows who). The twin it isn't watching gets the
openings. The player can call Khris to **draw its attention** (a cooldown
command), or follow Khris's lead when he does it on his own.

| Phase | Health | Pattern | How the twins win it |
| ---- | ---- | ---- | ---- |
| **1. Siege** (protect the city) | 100–65% | **Hammer fist** on the bridge (marker on the bridge; big city damage if it lands). **Wave**: it sweeps an arm through the river, sending a wave at the bridge. **Marble shards** fired at the city (small city damage, can be shot down). | **Intercept**: hit its fist or arm while it's winding up to knock the attack off target (no city damage). When it's focused on Khris, hit the **glowing cracks in its forearms**. Crack both arms and it **staggers back** from the bridge. |
| **2. Ascent** (on its body) | 65–25% | The twins fly up to it and land on its body: **shoulder → collarbone → head**. It **swats** (red flash: fly clear), **shakes** (hold on, stamina drains), and keeps hammering the city if both twins are on one side. | Split up: one twin draws it, the other breaks the **glowing crack** at each stop. Leaving the city alone too long costs city health, so this phase is a race. |
| **3. Heart** | 25–0% | It rises out of the river to its thighs, chest cracks blazing. **Clap** with both hands (dodge up or down). **Light beam** from its chest that sweeps toward the city (block it with your body: takes your health instead of the city's). | While its hands are apart after a clap, hit the chest crack. At 5% health the ultimate meter is **forced full**. |
| **Finisher** | — | A **twin combination attack**: Jaun's wind and Khris's fire together (first time the game shows Jaun's ultimate at full power), bare-handed, straight through its chest. | The Colossus breaks apart into marble chunks that **dissipate into white dust** before they hit the river. |

**[OPEN]** How does Khris fly (fire propulsion?), and does his part of the finisher preview his own ultimate?

### States and Transitions

`Intro cutscene → Phase 1 → (segment empty) → Phase beat → Phase 2 → Phase beat → Phase 3 → Finisher → Outro cutscene`.
Death in any phase → restart that phase with full player health and mana, ultimate meter kept at its value from the phase start.

### Interactions with Other Systems

- **Combat**: landed hits charge the ultimate; blocked or armored hits don't.
- **Mana/stamina**: the Serpent fight runs on mana (Wind Slices, Aerrow); Colossus phase 2 shaking drains stamina; the Beast phase 2 uses mana for Gust.
- **Movement kit**: the whole Serpent fight is in the Aerosphere; the Colossus fight is all flight.
- **Partner AI**: the Colossus fight needs Khris as an AI partner with a "draw attention" command.
- **Loot/progression**: every story boss drops **a lot of XP and 2–3 spirit orbs**.
- **Telemetry** (already in the greybox): log phase reached, deaths per phase and time per phase for tuning.

## Formulas

- **Opening damage** = base hit damage × 1.5.
- **Ultimate charge per landed hit** = hit damage × charge rate (Jaun's rate is the slowest, since his ultimate is the strongest). Blocked hits add 0.
- **Phase health**: Serpent 35 / 35 / 30 %, Beast 40 / 35 / 25 %, Colossus 35 / 40 / 25 %.
- Starting numbers for tuning; real values come from the prototype.

## Edge Cases

- Jaun steers the Aerosphere into the storm wall: it pushes him back and does small damage.
- Both twins hover in one spot too long in the Colossus fight: it swats anything still for more than 6 s.
- City health hits zero during a phase beat or the finisher: the finisher wins; the city can't fail after the last hit lands.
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

- A first-time player beats the Serpent in under 10 minutes.
- The city health bar in the Colossus fight can't fail after the final hit lands.
- Every heavy attack has a tell a tester can name after one death.
- Blocked hits never move the ultimate meter (automated test).
- The Colossus finisher plays the full ultimate every time, even if the meter was already used in the fight.

## Open Questions

1. Is Aerrow Jaun's ultimate, or a separate spell?
2. What exactly is the Beast (transformed man, beast-man, or Goldjaw's creature)?
3. How does Khris fly in the Colossus fight?

## Boss Roster (beyond 1–3)

Not designed yet; listed so the order and art can be planned.

| Boss | Type | Fought by | Where / when | Notes |
| ---- | ---- | ---- | ---- | ---- |
| **The Yettiman** | Story boss | **[OPEN]** | Frozen north (Frozenkeep area) | A towering giant about 12 ft tall made entirely of blue-white permafrost, harder than steel; carries a permafrost club; spirit-pressure roar. Model sheet already exists in Higgsfield (`7b6fa809`), plus fight-scene images. |
| **Bout mini-boss** | Mini-boss | **Khris** | Academy Arena, a Bout | **[OPEN]** who and when |
| **Yikiza Gang Lieutenant** | Boss | **Jaun, Khris and Bunty** together | An alleyway | After Bunty joins (post Prison Break). **[OPEN]** name and powers. |

---

## Reference images to generate (Higgsfield)

To match the existing Higgsfield images (Nov 18–27, `nano_banana_2`), every
prompt starts with the same style line those use:

> Vibrant modern TV anime key frame, clean line art, cel shading, cinematic lighting, no text, no watermark.

| # | Image | Prompt (after the style line) |
| ---- | ---- | ---- |
| 1 | Serpent model sheet | Creature model sheet on a plain light-gray background: a giant desert serpent with sand-gold scales and ridged dark armor plates along its back, soft pale throat under a wide jaw, front view, side view, head close-up. |
| 2 | Serpent orbit | Warm orange-brown palette. Inside the calm eye of a huge sandstorm, a giant sand serpent rears out of shifting sand dunes; a 16-year-old Black boy with long dark locs and gold hoop earrings flies around it inside a glowing sphere of swirling wind, a young woman riding on his back, a blade of wind flying from his hand. |
| 3 | The Beast model sheet | Creature model sheet on a plain light-gray background: a huge hunched beast-like fighter, not quite a man, twice a teenager's height, long arms, claws, dark fur and scarred hide, heavy iron shoulder armor, bare chest; front, side, back views. |
| 4 | Cage fight | Dark torchlit palette. An underground chain-link cage arena packed with a shouting crowd; the hunched beast fighter clings to the cage wall above a 16-year-old Black boy with long dark locs who crouches ready to dodge. |
| 5 | Colossus model sheet | Creature model sheet on a plain light-gray background: a colossal humanoid made of pale white smooth marble, featureless face, faint white light glowing in thin cracks across its body; front and side views with a tiny human figure for scale. |
| 6 | The Bridge | Cold pale palette. A colossal pale-white marble giant stands in a wide river with its knees underwater, towering over a long stone bridge and a futuristic-classical city; two 16-year-old Black boys launch into the air from the bridge toward it, one trailing wind, one trailing fire. |
| 7 | Colossus defeat | A colossal white marble giant with a hole through its chest breaks apart into chunks that dissolve into white dust and light before hitting the river below; two boys hover in front of it, one wreathed in wind, one in fire, fists extended. |

**Generated 2026-12-14** (in Kilo's Higgsfield library):
- #1 Sand Serpent model sheet: `36ef73cd-bbe9-4d4a-9b46-2f9801831455`
- #3 The Beast model sheet: `c8a68cd9-b260-4122-8aa0-495dab2e38d2`
- #5 Colossus Celestial model sheet: `d2962295-84ab-4932-96b5-418cd73b47f5`

Use these as reference images in later scene prompts so each boss stays on-model.

Reuse Jaun's existing model sheet (generation `dc2c75b2`) as the reference
image for #2, #4, #6 and #7 so he stays on-model.
