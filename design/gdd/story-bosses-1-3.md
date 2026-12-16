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
wind attacks (Air Slash and Aerrow) from inside the Aerosphere.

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
the player moves up/down and forward/back along the orbit, dodges, and uses
Jaun's two ranged wind attacks (see the concept doc for their upgrades):
- **Air Slash**: an arc of cutting wind; the main attack.
- **Aerrow**: a cylinder of compressed air fired in a straight line, like a
  punch. It hits harder than Air Slash and breaks armor.

**The creature.** A giant serpent of **dark brown, jagged scales**, eel-like
and sinuous, with a long whiskered face, **no spines** along its back, and a
few **ridged armor plates** down its spine. It **shoots streams of sand from
its mouth**. Weak points: the **soft throat** under its jaw, then the
**armor plates** on its back once they crack.

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Hunter** | 100–65% | Only its head and front leave the sand. **Lunge**: it bursts up out of the sand at the Aerosphere (a ripple in the sand below tracks Jaun first). **Sand stream**: a jet of sand from its mouth that sweeps across the orbit; getting caught blinds (screen dusts over) for 2 s. | Dodge the lunge at the last moment; at the top of a missed lunge its **throat is exposed for 3 s**: Air Slashes to the throat. |
| **2. Storm Rider** | 65–30% | It rises **fully out of the sand** and swims through the storm wall around the orbit. **Tail lash** cuts across the orbit path (move up or down). **Sand cyclone** pulls the Aerosphere in. **Sand stream** bursts (three short jets in a row). | Air Slashes on its back while it's in the open. Each tail lash it misses leaves its back facing Jaun: focus one plate until it **cracks**. Three cracked plates ends the phase. |
| **3. Armored Fury** | 30–0% | It coils around the eye of the storm, its plates **hardened with sand** (Air Slashes bounce off). **Dive** through the orbit; **cyclone** gets stronger; a long **sand stream** sweeps the whole orbit (fly above or below it). | Only **Aerrow** gets through now. Line up a dive the Serpent misses and punch an Aerrow through a cracked plate. Breaking all three hardened plates ends the fight. |

**Finisher.** The *finisher* is the final blow that ends a boss fight. Here it
is a short cutscene triggered by the last Aerrow: it punches through the
Serpent, which falls back into the Shifting Sands, and the storm starts to
clear. Hands off to Act 2 (Duneport).

### Boss 2: The Beast

**Setup.** Fight 3 of 3 in the Dark Tournament's **cage arena** under the
Breach. Fights 1 and 2 are ordinary fighters that teach the counter prompt.
The cage is round, about 20 m across, with chain-link walls and a crowd
pressed against them. There's no ring-out; it's a knockout fight.

**The fighter.** A man who fights for the **Yikiza Clan**: he belongs to
**Goldjaw**, an enemy who comes up again in Book 5 when Khris goes to the
Guild of Gold. He is a **Metamorphic**, a nature-type, the same type as Bunty.
- **Human form**: a huge man, **6'9" and 285 lb** of bulky muscle.
- **Beast form**: a werewolf/chimera with **dark skin and red eyes**; thicker,
  tougher skin, **fur all over, a tail and large bat-like wings**.

He enters the cage in human form and transforms when phase 2 starts.

| Phase | Health | Pattern | How Jaun wins it |
| ---- | ---- | ---- | ---- |
| **1. Brawler** (human form) | 100–60% | **Punch combo** (3 hits, the third has a counter flash). **Charge** across the cage. **Grab** (unblockable, red flash): if caught, mash to break free or take big damage. | **Counter** the third punch for a heavy hit. **Dodge the charge** so it smashes into the cage wall: it's **tangled in the chain-link for 3 s** (opening). |
| **2. Transformed** (beast form) | 60–25% | Cutscene beat: he transforms; his tougher skin means plain hits do less damage. He **flies up with his bat wings** and **dives from above** (shadow marker), and climbs the cage walls. **Cage shake**: it rattles the cage and Jaun staggers if he's touching a wall. The crowd starts throwing junk into the cage (small damage, random). | **Aerrow** knocks him out of the air or off the wall (costs mana), or dodge the dive: a missed dive leaves him **face-down for 3 s**. |
| **3. Frenzy** (beast form) | 25–0% | Faster, claw and tail-whip combos, every combo has a counter flash, and it **roars** (a ring of force that knocks Jaun back unless he jumps it). Each counter it eats makes it angrier and faster. | A rhythm fight: counter, counter, counter. Three counters in a row = **stagger**, then a long combo. The crowd starts chanting for Jaun. |

**Finisher**: Jaun leaps off the cage wall and drives a flying kick into his
chest; the Beast goes through the cage door and turns back into a man. Crowe's cutscene follows.

### Boss 3: The Colossus Celestial (an Alpha Celestial)

**Setup.** The Bridge into Myria City, the first chapter of Stage 2. A
**suspension bridge** spans the river and links the two halves of a busy
**modern city**. The Colossus comes in from the sea with **the ocean at its
back** and stops **at the mouth of the river**, knee-deep in the water, facing
the bridge. From there it attacks the bridge and the city on both banks. **Jaun and Khris take off into the air from the bridge
and fight it together.** Khris is an AI partner here (he becomes playable the
next day). Jaun has **no spear** in this fight: he doesn't use the Stormcaller
Spear until the Siege at the end of Act 2.

**Fail state.** **The city has its own health bar.** The Colossus's attacks on
the bridge and the city lower it; if it reaches zero, the mission fails.
Civilians themselves are scenery.

**The creature.** Like every Celestial, it's **pale white, smooth and
marble-like**, and when it's defeated it **breaks apart and dissipates** into
white dust and light. The Colossus is a **giant knight in shining armor**:
full medieval plate armor with a closed helm, a **sword and a shield**, all
the same pale marble. It's enormous, roughly **25–30× Jaun's height**, and
stands with its knees underwater.

**Flying.** Jaun flies on the wind. **Khris flies with fire propulsion** from
his feet and **balances by shooting fire from his hands**, like Iron Man.

**Working in tandem.** The twins **stay in the air for most of the fight** and
**land on rooftops to rest and charge** their attacks. **Khris draws the
Colossus's attention** (he's the one it's watching; a marker shows it) while
**Jaun strikes its anchor points**: its **joints** (elbows, shoulders, knees
at the waterline, neck) and the **centre of its chest**. Anchor points glow
where its armor joins. Khris's heavy attack is **Flare of Fire**, a charged
ranged fire attack he fires after sitting on a rooftop to charge it.

| Phase | Health | Pattern | How the twins win it |
| ---- | ---- | ---- | ---- |
| **1. Siege** (protect the city) | 100–65% | **Sword cleave** down at the bridge (marker on the bridge; big city damage if it lands). **Shield bash** sends a wave across the river at the bridge. **Marble shards** flung at the city (small city damage; can be shot down). | While Khris holds its attention, Jaun hits the **elbow** and **shoulder** anchor points of its sword arm. Breaking them makes it **drop its sword into the river**. Knocking a cleave off target with an Aerrow saves the city. |
| **2. Shield Wall** | 65–25% | It raises its **shield** against whoever it's watching and swats with it; **sword-less punches**; it tries to swat anything hovering still for 6 s. Its attacks on the city get faster if neither twin is pestering it. | Rest on rooftops to recover stamina and charge; Khris sits and charges **Flare of Fire** to blast its shield aside. While the shield is down, Jaun breaks the **knee** and **neck** anchor points. |
| **3. Heart** | 25–0% | Its **chest glows**; it fires a **beam of white light** from its chest that sweeps toward the city (put yourself in its path to take the damage instead of the city), and it **claps** both hands at the twins (dodge up or down). | Hit the **chest anchor point** while Khris draws the beam. At 5% health the finisher starts. |
| **Finisher** | — | **Final Flame** (cutscene special attack; never usable in normal play). Players see **Jaun's blue flame for the first time**: his fire is made of **potential energy**, and he draws it in from all around him. Khris fires his charged **Flare of Fire**, which is pure **kinetic energy**, into it. Fed a huge amount of potential energy all at once, Khris's fire becomes **Final Flame** and explodes with the force of an H-bomb. | Final Flame hits the Colossus in the chest and sends it flying back into the river, where it blows apart into marble chunks that **dissipate into white dust**. |

### States and Transitions

`Intro cutscene → Phase 1 → (segment empty) → Phase beat → Phase 2 → Phase beat → Phase 3 → Finisher → Outro cutscene`.
Death in any phase → restart that phase with full player health and mana, ultimate meter kept at its value from the phase start.

### Interactions with Other Systems

- **Combat**: landed hits charge the ultimate; blocked or armored hits don't.
- **Mana/stamina**: the Serpent fight runs on mana (Air Slash, Aerrow); flight drains stamina in the Colossus fight, and rooftops are where it refills; the Beast phase 2 uses mana for Aerrow.
- **Movement kit**: the whole Serpent fight is in the Aerosphere; the Colossus fight is all flight.
- **Partner AI**: in the Colossus fight Khris is an AI partner who draws its attention and charges Flare of Fire on rooftops.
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
- Player has no mana in Beast phase 2: a missed dive still opens him up, so Aerrow is helpful, not required.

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
- **Colossus**: pale white marble, smooth and featureless, glowing cracks; dissipates into white dust and light; modern suspension bridge (towers and cables) joining two halves of a busy modern city; the Colossus at the river mouth with the open ocean behind it.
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
- The Colossus finisher (Final Flame) always plays once its health hits 5%.

## Open Questions

None for bosses 1–3 right now. Settled: Final Flame is the first time players
see Jaun's fire, and it's a one-off special attack, not a player ability.

## Boss Roster (beyond 1–3)

Not designed yet; listed so the order and art can be planned.

| Boss | Type | Fought by | Where / when | Notes |
| ---- | ---- | ---- | ---- | ---- |
| **The Yettiman** | Story boss | Jaun ([boss-yettiman.md](boss-yettiman.md)) | Frozen north (Frozenkeep area) | A towering giant about 12 ft tall made entirely of blue-white permafrost, harder than steel; carries a permafrost club; spirit-pressure roar. Model sheet already exists in Higgsfield (`7b6fa809`), plus fight-scene images. |
| **Bout mini-boss** | Mini-boss | **Khris** | Academy Arena, a Bout | **[OPEN]** who and when |
| **Yikiza Gang Lieutenant** | Boss | **Jaun, Khris and Bunty** together | An alleyway | After Bunty joins (post Prison Break). **[OPEN]** name and powers. |

---

## Reference images to generate (Higgsfield)

To match the existing Higgsfield images (Nov 18–27, `nano_banana_2`), every
prompt starts with the same style line those use:

> Vibrant modern TV anime key frame, clean line art, cel shading, cinematic lighting, no text, no watermark.

| # | Image | Prompt (after the style line) |
| ---- | ---- | ---- |
| 1 | Serpent model sheet | Creature model sheet on a plain light-gray background: a colossal eel-like sea-serpent of the desert, long sinuous body covered in jagged dark-brown scales, no spines or fins along its back, a few ridged armor plates down its spine, long whiskered face with a heavy jaw, a stream of sand jetting from its open mouth. |
| 2 | Serpent orbit | Warm orange-brown palette. Inside the calm eye of a huge sandstorm, a giant sand serpent rears out of shifting sand dunes; a 16-year-old Black boy with long dark locs and gold hoop earrings flies around it inside a glowing sphere of swirling wind, a young woman riding on his back, a blade of wind flying from his hand. |
| 3 | The Beast model sheet | Two forms of the same man: a 6'9" heavily muscled Black man in fighting gear, and his transformed werewolf/chimera form with dark skin, red eyes, fur all over, a tail and large bat-like wings. |
| 4 | Cage fight | Dark torchlit palette. An underground chain-link cage arena packed with a shouting crowd; the hunched beast fighter clings to the cage wall above a 16-year-old Black boy with long dark locs who crouches ready to dodge. |
| 5 | Colossus model sheet | A colossal knight in shining medieval plate armor with a closed helm, a longsword and a kite shield, all made of pale white smooth marble; glowing anchor points at the joints and chest; tiny human figures for scale. |
| 6 | The Bridge | A colossal pale-white marble knight with sword and shield stands knee-deep at the mouth of a river, the open ocean behind it, facing a modern suspension bridge that joins two halves of a busy modern city; two 16-year-old Black boys fly at it, one riding the wind, one propelled by fire from his feet and hands. |
| 7 | Final Flame | A huge blast of fire slams into a colossal white marble knight's chest and throws it backwards into the river, its armor breaking apart into marble chunks that dissolve into white dust; two boys on a rooftop below, one wreathed in swirling BLUE flame drawing in energy, his eyes glowing blue, the other firing a charged blast of orange-red flame into it. |

**Generated 2026-12-14, first pass** (in Kilo's Higgsfield library; replaced by v2 below):
- Sand Serpent v1: `36ef73cd-bbe9-4d4a-9b46-2f9801831455` (too light; scales not jagged)
- The Beast v1: `c8a68cd9-b260-4122-8aa0-495dab2e38d2` (size approved; needs his human form, wings and tail)
- Faceless marble giant: `d2962295-84ab-4932-96b5-418cd73b47f5`, **shelved for the Celestials folder** as a future Celestial

**v2 (2026-12-14)**, in the Higgsfield project **Spirited — Bosses**
(the shelved giant is in its **Celestials** folder):
- Sand Serpent v2 (dark brown, jagged scales, sand stream): `fa8e3f9f-bae4-4ce7-bb32-2439d65fbb54`
- Colossus Celestial v2 (marble knight, sword and shield): `812c17ee-acf3-4594-be06-4e47a91bca78`
- The Beast v2 (human form + winged beast form, 2026-12-15): `8de571c8-68a3-43b4-aeb6-93a9b0743240`

**Fight scenes (2026-12-15)**, same project:

- Serpent fight, Aerosphere with Sol on Jaun's back, Air Slash at the throat: `23f0a51e-7d76-44f2-948f-453a01b266c1`
- Beast fight, winged dive in the cage, Jaun's Aerrow: `a6050046-d4c6-4099-94b1-35670405d11c`
- Colossus fight, knight knee-deep in the river, Jaun and Khris launching from the bridge: `6c5b8bb1-d749-4be2-997f-4d2219fdcfd8` (**setting out of date**: it shows a stone arch bridge and a classical city. Redo with the suspension bridge, the modern city and the ocean behind the Colossus.)
- Final Flame, blue flame plus Flare of Fire from a rooftop: `582ee484-736d-4ee0-a666-051ad6e01c9c`

**Jaun's outfit until after the Bridge (Kilo, 2026-12-15):** the travel clothes from the Serpent scene: a cream off-white long-sleeve tunic with cloth-wrapped forearms, a tan sleeveless wrap vest, a dark brown leather belt with a wrapped cloth sash, loose tan travel trousers, and dark wrapped boots with leg wraps. **Anime sheet done (2026-12-16):** `20a5847a-cf7d-4081-91a7-6d2ddec00ad6`, saved as the Higgsfield Element **"Jaun (travel)"** (`9eb746c3-0c62-47ff-b501-1bdb76a2988c`). Made from the old Jaun sheet `dc2c75b2`; the sash came out as cloth with no leather belt.

**Jaun's main outfit: the Academy uniform (Kilo, 2026-12-15).** Worn from his Academy days on, so it's the look for most of the game and its cutscenes. A fitted, very dark navy (near-black) school jacket, gakuran-style: long sleeves, a clean front with hidden buttons, and a **short stand-up collar that sits low around the neck** (shorter than a typical high school collar). **No hood and no scarf.** Matching dark trousers, simple dark shoes or sneakers. (Kilo's comparison was a well-known anime school uniform; we describe it in our own words and don't copy it.) **Anime sheet done (2026-12-16):** `2e2617ab-d564-4da9-81b4-52ffb6e24194`, saved as the Higgsfield Element **"Jaun"** (`70d614f4-9ada-488f-b35f-aff5bbbf63ab`), so it's the default Jaun for cutscene prompts.

**Done 2026-12-16** (were blocked by Higgsfield's daily limit on 2026-12-15):
1. Jaun outfit sheets: see the two paragraphs above (front three-quarter, back three-quarter and a close portrait each, Higgsfield's character-sheet layout).
2. Bridge redo, anime style: `0becfb19-4991-4331-ad81-9eff2e4e141b`. Brief was: modern suspension bridge between two halves of a modern city, the Colossus knee-deep at the river mouth with the ocean behind it, **Jaun simply floating** in the outfit above (use the new outfit sheet as his reference), Khris on fire jets.

Known issue: Serpent v2 still reads a little cobra-like (hood, spiky back ridge). Redo before using it as the final model.

Use these as reference images in later scene prompts so each boss stays on-model.

Reuse Jaun's existing model sheet (generation `dc2c75b2`) as the reference
image for #2, #4, #6 and #7 so he stays on-model.
