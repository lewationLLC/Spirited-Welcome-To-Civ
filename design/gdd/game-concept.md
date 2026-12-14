# Game Concept: Spirited — Welcome to Civ

*Created: 2026-12-14*
*Status: Draft (for Kilo's review)*
*Format: Claude-Code-Game-Studios `game-concept.md` template (commit `abc0de7`).*

This draft is built from what already exists: the design briefs in this repo
(`design/arrowhead`, `death-valley`, `great-gate`, `academy-arena`, `world`), the
Unity greybox in `lewationLLC/Spirited`, the older elemental prototype in
`Spirited-Frozen-Fortress`, and the lore cards in the Spirited Visual Library.
Anything marked **[OPEN]** is a guess or a gap that Kilo needs to decide.

---

## Elevator Pitch

> It's a third-person action-adventure where you play Jaun, a young Wind Prime
> candidate, and ride, dash and fly on the wind across a huge fantasy world to
> reach civilization, prove yourself in the Academy's arena Bouts, and grow
> into the power of Phoris, the First Wind.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | Third-person action-adventure; arena fighting (the Bouts) as a second pillar |
| **Platform** | PC (Windows, Steam). From the Frozen Fortress plan. **[OPEN]** consoles later? |
| **Target Audience** | See Target Player Profile |
| **Player Count** | Single-player. **[OPEN]** local or online versus for the Bouts? |
| **Session Length** | 30 to 90 minutes |
| **Monetization** | **[OPEN]** Premium is assumed. The greybox already has cosmetics and an account-wide wallet, which could also support cosmetic sales. |
| **Estimated Scope** | Large (9+ months) for the full game; a Medium-sized first slice (see MVP) |
| **Comparable Titles** | Not researched (no sales figures). Feel references listed under Inspiration. |

---

## Core Fantasy

You are the heir of a storm. The wind answers you: you leap twice, take off,
cut through the air in a dash and blast the world out of your way. You start
as a raw kid coming out of the Wildlands and arrive at the edge of
civilization, where everyone wants something from a Prime candidate, and you
have to prove in the arena that the wind chose right.

## Unique Hook

It's like a third-person elemental action game, **and also** your movement
kit *is* your Prime: every element (Wind for Jaun, Fire for Khris, Water for
River, Nature for Bunty, Ice for Shauna, Sun for Sol) is a different way of
moving through the same world, and those same moves decide fights in the
Bouts, where knocking an opponent off the platform into the moat wins.

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Fantasy** | 1 | Being a Prime candidate: wind traversal, the Stormcaller Spear, the Nightstorm bloodline |
| **Sensation** | 2 | Fast, airy movement; huge landmarks (the Arrowhead, the Great Gate, the Academy Arena) |
| **Discovery** | 3 | A world with deep written lore: 13 Sacred Relics, royal houses, regions to reach |
| **Challenge** | 4 | The Bouts: ring-out fights on the octagonal platform |
| **Narrative** | 5 | Book 1 story beats (Wildlands, Death Valley, the Breach, Crowe's Academy) |
| **Expression** | 6 | Cosmetics (already in the greybox), later a choice of playable characters |
| **Fellowship** | N/A **[OPEN]** | Only if the Bouts get multiplayer |
| **Submission** | 7 | Breaking jars, collecting coin, wandering the city |

### Key Dynamics

- Players chain double jump, flight and dash to find their own routes and shortcuts.
- Players use Gust on the world (jars, crates, crowds, opponents) just to see what happens.
- Players learn each Bout opponent and look for the ring-out.
- Players hunt for lore and landmarks they've seen in cutscenes.

### Core Mechanics

1. **Elemental traversal**: Jaun's wind kit (double jump, flight, wind dash, gust), built on a shared character motor any Prime can plug into. *Exists in the greybox.*
2. **The Bouts**: arena fights on a zoned octagonal platform over a moat; ring-outs and a breakable floor. *Designed (academy-arena brief), not built.*
3. **Hub exploration**: cities you walk, fly and break things in (the Breach, Myria City). *City and Academy scenes greyboxed; traffic of hover cars exists.*
4. **Light economy and cosmetics**: breakables drop coin into one shared wallet; coin buys cosmetics with small stat bonuses. *Exists in the greybox.*
5. **Story missions and choices**: cutscenes and missions, with player decisions recorded. *Telemetry already logs decisions; no missions yet.*

---

## Player Motivation Profile

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Autonomy** | Free movement in three dimensions; choose your route | Core |
| **Competence** | Movement mastery; winning Bouts | Core |
| **Relatedness** | Jaun's bonds (Khris, Lord Horus, the Academy cast) | Supporting |

Player types: **Explorers** (world and lore), **Achievers** (Bout ladder, cosmetics),
**Competitors** only if the Bouts get versus play **[OPEN]**.

### Flow State Design

- **Onboarding curve**: the Wildlands teach each wind move one at a time before Death Valley.
- **Difficulty scaling**: Bout opponents rise through the Academy ranks.
- **Feedback clarity**: big readable hits, splash on ring-out, coin counts up in the wallet HUD.
- **Recovery from failure**: a lost Bout restarts in seconds; falling in the world respawns at the last spawn point.

---

## Core Loop

### Moment-to-Moment (30 seconds)
Move on the wind: jump, double jump, take off, dash, gust. In fights, the
same moves plus spear attacks to push opponents toward the edge.

### Short-Term (5–15 minutes)
A traversal stretch or city errand that ends at a landmark, or one Bout.

### Session-Level (30–120 minutes)
A story chapter: reach a new place (the Arrowhead → Death Valley → the
Great Gate → the Breach → Crowe's Academy), play its missions, fight its Bouts.

### Long-Term Progression
Jaun grows into Phoris's power (new wind techniques; the late vortex form),
climbs the Bout ranks, and unlocks the other Prime candidates. **[OPEN]**
whether progression is story-gated, earned, or both.

### Retention Hooks
- **Curiosity**: what's beyond the Great Gate; who rules the Breach (the Yikiza clan); the 13 Relics.
- **Investment**: Jaun's growth, cosmetics, wallet.
- **Mastery**: the Bout ladder.

---

## Game Pillars

### Pillar 1: The wind is the controller
Moving as a Prime has to feel great on its own, before any enemy or goal is added.

*Design test*: if a feature slows down or interrupts movement (long climbing
animations, invisible walls), movement wins.

### Pillar 2: Landmarks you can read from anywhere
The world is built around giant, readable landmarks: the obsidian Arrowhead,
the cut of Death Valley, the Great Gate, the Academy Arena.

*Design test*: when choosing between more content and a clearer silhouette,
choose the silhouette.

### Pillar 3: Lore with a point of view
Places and people have character: the noble gate in front of a town of
liars, thieves and merchants.

*Design test*: a location without a story reason to visit gets cut or merged.

### Pillar 4: Black heroes at the centre
The main cast are Black heroes from royal bloodlines, written and drawn with care.

*Design test*: character art and animation get the budget before generic props.

### Anti-Pillars (What This Game Is NOT)

- **NOT an MMO or live-service game**: scope would swallow the story.
- **NOT a fully open, seamless continent at launch**: hubs plus authored routes first.
- **NOT built on other artists' work**: all reference art in the Visual Library stays reference; shipped art is original.

---

## Inspiration and References

**[OPEN]** Kilo to name the games this should feel like. Fill in the table below.

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| | | | |

**Non-game inspirations**: the Spirited book series (Books 1–7), the Visual
Library's art and lore references.

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | **[OPEN]** (suggest 13+) |
| **Gaming experience** | Mid-core |
| **Time availability** | 30–60 minutes on weeknights, longer on weekends |
| **Platform preference** | PC |
| **Current games they play** | **[OPEN]** |
| **What they're looking for** | A big-feeling elemental fantasy with Black heroes at its centre |
| **What would turn them away** | Clunky movement, generic world, grind |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Engine** | Unity 6 (6000.1.5f1, URP, new Input System). Already chosen and greyboxed. |
| **Key Technical Challenges** | Flight camera and collision; huge landmarks at distance (LOD, streaming); breakable arena floor; ring-out physics |
| **Art Style** | 3D stylized, painterly concept-art finish (from the Arrowhead brief) **[OPEN]** confirm. Note: there is also a pixel-art redesign doc for the prologue animation. |
| **Art Pipeline Complexity** | High (custom 3D characters) |
| **Audio Needs** | Moderate; crowd and arena audio for the Bouts |
| **Networking** | None for now **[OPEN]** |
| **Content Volume** | First slice: one route + one city + one arena |
| **Procedural Systems** | None planned |

---

## Risks and Open Questions

### Design Risks
- Flight can make levels trivial; spaces need reasons to land.
- Bouts and exploration may feel like two separate games.

### Technical Risks
- Landmark scale (the Arrowhead taller than a mountain's waist) needs LOD and draw-distance work early.
- A destructible arena floor is costly.

### Market Risks
- Not researched.

### Scope Risks
- Six Prime candidates each need a full movement kit and animations.
- The world spans many regions across seven books.

### Open Questions
1. Which games should this feel like? (fills Inspiration)
2. Is it Jaun-only for Book 1, or can you switch to Khris and others? (The greybox motor supports more than one character.)
3. What happens to Jaun in Death Valley: cutscene only, or an encounter?
4. Where does the Academy Arena sit on the world map? Is it in Myria City at Crowe's Academy?
5. How do the Bouts work: health bars, ring-out only, or both? Best of three?
6. Monetization: premium only, or premium plus cosmetics?
7. Art style: 3D painterly, or the pixel-art direction?

---

## MVP Definition

**Core hypothesis**: Moving as Jaun is fun by itself, and the same moves make a Bout fun.

**Required for MVP**:
1. Jaun's wind kit, tuned (exists; needs tuning and a proper flight camera).
2. One Bout on a greybox octagonal platform with a moat: one opponent, ring-out wins.
3. One short traversal route from a Wildlands stretch to the Great Gate.

**Explicitly NOT in MVP**:
- Other playable Primes, cosmetics shop, missions, traffic, full cities, cutscenes.

### Scope Tiers

| Tier | Content | Features | Timeline |
| ---- | ---- | ---- | ---- |
| **MVP** | Test route + one arena | Wind kit + one Bout | **[OPEN]** |
| **Vertical Slice** | Death Valley exit → Great Gate → the Breach → one Academy Bout | Core + coin, cosmetics, one mission | **[OPEN]** |
| **Alpha** | All Book 1 areas, placeholder art | All Book 1 features, rough | **[OPEN]** |
| **Full Vision** | Book 1 complete and polished | All features, polished | **[OPEN]** |

---

## Next Steps (Game Studios workflow)

- [ ] Kilo answers the open questions above; status moves to Approved
- [ ] `/setup-engine` (Unity 6) to record the tech stack
- [ ] `/prototype` the Bout (ring-out on the octagon), using the existing wind kit
- [ ] `/map-systems` to break this concept into systems and a design order
- [ ] `/design-system` for each system, starting with the character motor and wind kit
- [ ] `/art-bible` from the Visual Library and the location briefs
- [ ] `/vertical-slice` once the prototype passes
