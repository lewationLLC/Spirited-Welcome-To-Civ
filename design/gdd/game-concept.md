# Game Concept: Spirited — Book 1

*Created: 2026-12-14 · Updated: 2026-12-14 with Kilo's answers*
*Status: Draft (for Kilo's review)*
*Format: Claude-Code-Game-Studios `game-concept.md` template (commit `abc0de7`).*

Built from the design briefs in this repo (`design/arrowhead`, `death-valley`,
`great-gate`, `academy-arena`, `world`), the Unity greybox in
`lewationLLC/Spirited`, the older elemental prototype in
`Spirited-Frozen-Fortress`, the Spirited Visual Library lore, and Kilo's
answers on 2026-12-14. Anything still marked **[OPEN]** needs Kilo's decision.

---

## Elevator Pitch

> It's an over-the-shoulder action looter with hard-hitting, Arkham-style
> combat. You start as Jaun, a wind-born Prime candidate who has barely met
> other people, fight along a story path to Crowe's Academy, unlock his twin
> Khris and their friends, then hunt bosses and rare Celestials across Myria
> Valley and the Frozenkeep to become full Primes.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | Third-person (over-the-shoulder) action RPG: hack'n'slash combat, loot, open-world exploration |
| **Platform** | PC (Windows, Steam). **[OPEN]** consoles later? |
| **Target Audience** | See Target Player Profile |
| **Player Count** | Single-player |
| **Session Length** | 30 to 120 minutes |
| **Monetization** | One-time purchase. The design leaves room for free or paid cosmetic drops later, to bring players back to grind. No cosmetics for sale at launch. |
| **Estimated Scope** | Large (9+ months) for Book 1 |
| **Comparable Titles** | *The Legend of Zelda: Breath of the Wild*, *Black Myth: Wukong*, the *Batman: Arkham* series (feel references; sales not researched) |

---

## Core Fantasy

You are a Prime candidate: a young fighter with an ancient elemental spirit
inside you. You start on a dangerous road out of the Wildlands, reach the
Academy, and then head out into the wilds to hunt monsters, bosses and the
rare Celestials, coming back stronger each time with better weapons, sharper
spells and a dorm room that shows off what you've earned.

## Unique Hook

It's like *Black Myth: Wukong*'s weighty boss combat in a *Breath of the
Wild*-style open valley, **and also** every hero fights two ways: elemental
**spells** that spend mana, and plain weapon fighting that spends stamina when
the mana runs out. And between hunts you go back to your Academy dorm and
**study at your desk** to grow your skills and refine your spells.

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Challenge** | 1 | Tiered enemies, 7–9 story bosses, open-world mid-bosses, rare Celestials, the Bouts |
| **Fantasy** | 2 | Being a Prime candidate; four elemental heroes with their own spells |
| **Discovery** | 3 | Myria Valley and the Frozenkeep open worlds; rare spawns; lore |
| **Sensation** | 4 | Weighty hits, elemental effects, huge landmarks |
| **Expression** | 5 | Three-branch skill trees, weapon enchantments, character and dorm cosmetics |
| **Narrative** | 6 | Book 1 story along the first two stages |
| **Submission** | 7 | Decorating the dorm, studying, breaking jars for coin |
| **Fellowship** | N/A | Single-player |

### Key Dynamics

- Players manage mana and stamina in a fight, switching between spells and basic attacks.
- Players farm the wilds for XP, spirit orbs and gear, and chase the rare Celestial spawn.
- Players plan their builds: which branch of the skill tree, which enchantments.
- Players come back to the dorm to study, spend and decorate, then head out again.

### Core Mechanics

1. **Over-the-shoulder combat**: hard-hitting and flowing, like the *Batman: Arkham* games. Heroes start with mostly martial arts (no powers) and a few weak elemental spells, and grow into their element. Spells use mana; basic fighting uses stamina once mana is empty. Both bars can be upgraded.
1a. **Ultimates**: each hero has an ultimate charged by **landed** hits. Hits an enemy blocks don't charge it. Stronger ultimates take longer to charge. Strongest to weakest: Jaun, Khris, Shauna, Bunty.
2. **Enemies and bosses**: enemies in tiers with health bars; 7–9 story bosses (so far: the Sand Serpent, the Beast, the Colossus Celestial); mid-tier bosses in the open-world wilds; rare Celestials that are much stronger than mini-bosses and more likely to drop rare upgrades. **Celestials** are pale white, made of a smooth marble-like material that breaks apart and fades when they're defeated.
3. **Loot and gear upgrades**: drops give coins, gear and upgrade materials. **Kiku's Forge** upgrades weapons and armor. **Swordstone Village** raises weapon stats and adds enchantments.
4. **Character growth**: XP raises your level; **spirit orbs** upgrade abilities a step at a time; each character has a **three-branch skill tree**. **Studying at the dorm desk** adds **Refinement** to spells: new attributes and behaviors such as heat-seeking, wider area, longer range or more power. Refinement costs XP and spirit orbs, which are farmed in the world or won in Bouts.
5. **Traversal**: each Prime moves differently (Jaun's wind kit already exists: double jump, flight, wind dash, gust).
6. **The Bouts**: fights in the Academy Arena (the Academy's southern wing) on the octagonal platform over the moat. Win by knocking the opponent off the platform or draining their health; at zero health a fighter kneels in surrender. The player can enter Bouts any time for XP and spirit orbs. Each Bout gives a random opponent with Fire, Water or Earth powers, drawn from a bank of 4 movesets per element. *(Built in the Godot graybox, Dec 2026: all 12 students, e.g. Flicker's rapid bolts, Undertow's water whip, Wave Breaker's ring-out waves, Quake's ground stamp, Stone Skin's front guard. A red ring on the ground warns where a trap will erupt.)*
7. **Coins and cosmetics**: coins buy cosmetics for your character and for your **home base, your dorm room** at the Academy.

---

## Playable Characters (Book 1)

| Character | Power | Fighting style | Ultimate rank |
| ---- | ---- | ---- | ---- |
| **Jaun** | Wind (secondary: Fire) | Mostly kicks: lots of jumping and spinning attacks. Movement kit exists in the greybox (double jump, flight, wind dash, gust). Ranged attacks and ultimate below. | 1 (strongest, slowest charge) |
| **Khris** | Fire | Balanced hands and feet, like kickboxing, plus slashing attacks. Flies with fire propulsion from his feet, balancing with fire from his hands (like Iron Man). Charged heavy ranged attack: **Flare of Fire**. | 2 |
| **Shauna** | Ice | Sword plus ice spells (see below). | 3 |
| **Bunty** | Staff (extends and grows) | Summons a staff and swings it wildly at first; faces weaker, slower enemies early since he starts weak and slow. After special training with Jaun he gets swift, solid slashes and pokes. The staff is "magical": it **extends and grows in size**. His **final weapon upgrades** let him cast **minor spells with elemental effects** (see Status effects below). | 4 (weakest, fastest charge) |

**Jaun's wind attacks and their upgrade paths:**
- **Air Slash** (first ranged attack): an arc of cutting wind → wider arc → more damage → passes through more enemies.
- **Aerrow** (second ranged attack): a cylinder of compressed air fired in a straight line, like a punch (look, from Kilo's reference video: a **spell circle** opens in front of Jaun, a **concentrated cylindrical blast** of air fires out of it with particles, and the **air around Jaun kicks back** from the force. In the Godot build.) → more damage → wider radius → two Aerrows → three Aerrows; can also gain knockback.
- **Secondary element: Fire (blue flame).** Jaun's fire is **blue** and made of **potential energy**, not heat for fighting: it's never used defensively. It lets him see and unlock the potential in the world around him: his eyes show possible outcomes, and what someone or something looks like with its full potential realized. Players first see it in the Colossus finisher (Final Flame).
- **Ultimate: Windstorm.** A burst of spinning wind that sends Air Slashes in every direction around him and pushes everything back, for about **7 seconds**. Jaun also gets a speed boost, and anyone he runs into takes slashing damage and knockback.

**Khris's fire moves (from Kilo's reference images, December 2026):**
- **Fire-jet flight**: propulsion from his feet, balancing with his hands (already in his row above).
- **Ground pound**: fists into the ground set off fire explosions around him, then a blast upward.
- **Twin beams**: fire beams from one hand and one foot at once, ending in a big explosion. A candidate for his ultimate or for **Flare of Fire**.
- **Ring punch**: a punch through a ring of fire launches a fire spear.
- **Portal stream**: a fire stream fired through a line of rings, which focus and speed it up.

**Bunty's staff and spells:**
- The staff **extends** (longer reach on pokes and sweeps) and **grows in size** (bigger, heavier hits). Upgrades follow The Stick → the Staff of Zulu.
- The **final upgrades** add **minor spells** that put an elemental status effect on enemies:
  - **Burning**: burn damage over a few seconds.
  - **Freezing**: each hit slows the target more and more and fills a **freeze meter above its head**. When the meter is full, the target **freezes solid for a few seconds**.
  - **Drenched**: slows movement.

**Status effects (shared system):** Burning, Freezing and Drenched are one system that any attack can apply:
Bunty's staff spells, and likely Khris's fire (burn) and Shauna's ice (slow/freeze) too. Each has a
duration, and refreshes rather than stacks unless a Refinement says otherwise. **[OPEN]** Whether
elements combine (for example, drenched enemies freeze faster, and fire removes drenched).
Built in the Godot graybox (December 2026): burning ticks damage for 4 s; four freezing hits fill the meter
(slowing up to 60% on the way) and freeze the target solid for 2.5 s, after which there is a 2 s break before
the meter can fill again so nothing is frozen forever; drenched is 35% slower for 5 s. Frozen and drenched
stack their slows. Academy Fire Students' bolts burn and Water Students' bolts drench. All numbers are
sliders on the Control Panel's Status tab.

**Shauna's ice spells and their upgrade paths:**
- Freezing cone.
- Snowball → icicle → ice spike.
- Lobbed ice block with splash damage → adds a slow on the main target → slows every target in the area.

**How heroes unlock**: Jaun is the only playable hero until set story moments,
where the player starts a level as the new character. Khris is first, the
day after The Bridge, then Bunty after the Prison Break (his staff starts as
"The Stick" and becomes the Staff of Zulu as it's upgraded to extend), then
Shauna in the Swordstone Village chapter. Details in
[stage-1-mission-flow.md](stage-1-mission-flow.md). **[OPEN]** Whether the
player can switch freely once heroes are unlocked.

---

## World Structure

| Stage | Type | Contents |
| ---- | ---- | ---- |
| **Stage 1, Act 1** | Story lane | The Edge (the Arrowhead) → the storm → the Hotel in the Middle of Nowhere → Boss 1, the Sand Serpent |
| **Stage 1, Act 2** | Story lane | Duneport → the Valley of Death (flight run) → the Great Gate → the Breach → the Dark Tournament (Boss 2, the Beast) → Crowe |
| **Stage 2** | Open world | All of **Myria Valley**, plus the smaller **Frozenkeep** and **Swordstone Village** area |
| **Home base** | Hub | Crowe's Academy: your dorm room (study desk, cosmetics), **Kiku's Forge** (a classroom), the **Academy Arena** (southern wing) |

Full mission list: [stage-1-mission-flow.md](stage-1-mission-flow.md).
Stage 2 opens with **The Bridge** (Boss 3), right after the Dark Tournament,
when Crowe takes Jaun to Myria City to meet Khris.

---

## Player Motivation Profile

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Autonomy** | Open valley, build choices, which hunts to take on | Core |
| **Competence** | Beating bosses, tougher enemy tiers, Bout wins | Core |
| **Relatedness** | The four heroes' bonds; the Academy cast | Supporting |

Player types: **Achievers** (levels, loot, rare drops), **Explorers** (two
open worlds, rare spawns, lore).

### Flow State Design

- **Onboarding curve**: the two story lanes teach combat, spells and mana/stamina before the open world.
- **Difficulty scaling**: enemy tiers and boss order; Celestials as an optional peak.
- **Feedback clarity**: health bars by tier, damage numbers **[OPEN]**, loot rarity colours, level-up and orb-spend moments.
- **Recovery from failure**: respawn at the last checkpoint; a lost Bout ends in kneeling, not death.

---

## Core Loop

### Moment-to-Moment (30 seconds)
Fight: dodge, basic attacks, cast spells until mana runs low, then keep
fighting on stamina.

### Short-Term (5–15 minutes)
Clear an enemy camp or a mid-tier boss; pick up loot, XP and spirit orbs.

### Session-Level (30–120 minutes)
Head out from the Academy, hunt in Myria Valley or the Frozenkeep, fight a story
boss or chase a Celestial, then return to upgrade gear at Kiku's Forge or
Swordstone Village, study at the desk, win Bouts for spirit orbs, and spend coins.

### Long-Term Progression
Character level (XP), ability upgrades (spirit orbs), three-branch skill
trees, weapon and armor upgrades, enchantments, cosmetics, story bosses 1–9.

### Retention Hooks
- **Curiosity**: rare Celestial spawns, unexplored parts of the valley, the next story boss.
- **Investment**: builds, gear, the dorm room.
- **Mastery**: bosses and Bouts.
- **Later**: new cosmetic sets added after launch to grind for.

---

## Game Pillars

### Pillar 1: Every fight feels heavy and earned
Combat has weight, readable enemy tells and real bosses, like *Black Myth: Wukong*.

*Design test*: if a feature makes combat floaty or cluttered, cut it.

### Pillar 2: The hunt always pays
Every fight can drop something useful, and rarer threats drop better things.

*Design test*: if an encounter gives nothing worth having, add a reward or remove the encounter.

### Pillar 3: A valley worth wandering
The open worlds reward curiosity, like *Breath of the Wild*: landmarks you can
see and reach, secrets and rare spawns.

*Design test*: when choosing between more content and a clearer landmark, choose the landmark.

### Pillar 4: Black heroes at the centre
The main cast are Black heroes from royal bloodlines, written and drawn with care.

*Design test*: character art and animation get the budget before generic props.

### Anti-Pillars (What This Game Is NOT)

- **NOT pay-to-win or live-service**: one purchase; later cosmetics never sell power.
- **NOT a seamless continent**: two story lanes and two bounded open worlds.
- **NOT built on other artists' work**: all Visual Library art stays reference; shipped art is original.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| *Breath of the Wild* | Open valley, landmarks that pull you, freedom to roam | Story lanes first, then open world; loot and builds | Shows exploration can carry the game |
| *Black Myth: Wukong* | Over-the-shoulder melee with weight, spells, many bosses | Four playable elemental heroes; rare Celestials; dorm hub | Shows a story-led boss game can land |

**Non-game inspirations**: the Spirited book series (Books 1–7) and the Visual Library.

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | **[OPEN]** (suggest 13+) |
| **Gaming experience** | Mid-core to core |
| **Time availability** | 30–60 minutes on weeknights, longer on weekends |
| **Platform preference** | PC |
| **Current games they play** | Breath of the Wild, Black Myth: Wukong, and similar action RPGs |
| **What they're looking for** | A boss-hunting action RPG with Black heroes at its centre |
| **What would turn them away** | Floaty combat, empty open world, pay-to-win |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Engine** | Unity 6 (6000.1.5f1, URP, new Input System). Already chosen and greyboxed. |
| **Key Technical Challenges** | Lock-on camera and hit feel; enemy and boss AI; loot tables and rarity; save system for gear, trees and the dorm; open-world streaming for Myria Valley |
| **Art Style** | 3D with an anime look in game: cel shading, warm rim light and ink outlines, to match the cutscenes. (Earlier plan: 3D painterly, with pixel art as the fallback.) **Cutscenes: hybrid (decided December 2026).** Big story moments are pre-rendered 2D anime video (AI-made in Higgsfield from approved character sheets); small, repeated moments (Bout intros, knock-outs, boss roars) are made in Godot with the anime look. See `design/research/cutscene-style.md` and `design/cutscenes/reference-board.md`. |
| **Art Pipeline Complexity** | High (four custom 3D heroes, 7–9 bosses, enemy tiers) |
| **Audio Needs** | Moderate to high (combat, bosses, arena crowd) |
| **Networking** | None |
| **Content Volume** | 2 story lanes, 2 open worlds, 1 hub, 4 heroes, 7–9 bosses, mid-bosses, Celestials |
| **Procedural Systems** | Loot rolls and rare spawns only |

---

## Risks and Open Questions

### Design Risks
- Four heroes × three skill branches × spells is a lot to balance.
- Mana-then-stamina must feel like a choice, not a punishment.
- The open world can feel empty without enough camps, bosses and secrets.

### Technical Risks
- Boss AI and hit feel at *Wukong* level is hard; prototype early.
- 3D painterly characters may not come out well (pixel art is the fallback).

### Market Risks
- Not researched.

### Scope Risks
- 7–9 unique bosses plus mid-bosses plus Celestials is the biggest content cost.
- Four playable characters each need full animation sets.

### Open Questions
1. Can the player switch freely between unlocked heroes?
2. Classes 3–6 and each class's objective.
3. Bosses 4–9 (revealed as the story is written; focus now is bosses 1–3).
4. Age rating target.

---

## MVP Definition

**Core hypothesis**: Fighting as Jaun (spells on mana, weapon attacks on
stamina) against tiered enemies and one boss is fun, and the loot makes you
want another fight.

**Required for MVP**:
1. Jaun: Arkham-style kick combos (jumping and spinning attacks), two or three weak wind spells, mana and stamina bars, his ultimate charged by landed hits, his existing movement kit.
2. Two enemy tiers with health bars (one that blocks, so blocked hits don't charge the ultimate) and one mini-boss.
3. Drops: coins, XP and spirit orbs, and one upgrade you can feel.

**Explicitly NOT in MVP**:
- Other heroes, skill trees, open world, Kiku's Forge, Swordstone Village, dorm, cosmetics, Celestials, Bouts.

### Scope Tiers

| Tier | Content | Features | Timeline |
| ---- | ---- | ---- | ---- |
| **MVP** | One greybox arena | Jaun combat + 2 enemy tiers + 1 mini-boss + drops | **[OPEN]** |
| **Vertical Slice** | Part of Stage 2 plus the dorm and one Bout | Core + skill tree branch, studying, one forge upgrade | **[OPEN]** |
| **Alpha** | Both lanes and both open worlds, placeholder art | All four heroes, all systems, rough | **[OPEN]** |
| **Full Vision** | Book 1 complete and polished | All features, polished | **[OPEN]** |

---

## Next Steps (Game Studios workflow)

- [ ] Kilo answers the open questions above; status moves to Approved
- [ ] `/setup-engine` (Unity 6) to record the tech stack
- [x] `/prototype` Jaun's combat (mana → stamina) against two enemy tiers (Unity `CombatArena` scene)
- [x] `/map-systems`: [systems-index.md](systems-index.md); world, hunts and spawns: [world-activities-hunts.md](world-activities-hunts.md)
- [x] Style direction: anime look (hybrid cutscenes), decided December 2026. In-game toon look built in the Godot graybox.
- [ ] Character sheets for each hero (start with Jaun and Khris), approved by Kilo before any cutscene video
- [ ] `/map-systems` to break this into systems and a design order
- [ ] `/design-system` for each system, starting with combat, then loot and progression
- [ ] `/art-bible` from the Visual Library and the location briefs
- [ ] `/vertical-slice` once the prototype passes
