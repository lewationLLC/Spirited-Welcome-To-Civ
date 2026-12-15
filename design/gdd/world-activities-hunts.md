# Myria City, the Wilds and Hunts

> **Status**: Draft (infrastructure first; species, bosses and puzzles come later)
> **Author**: Kilo + Claude
> **Last Updated**: 2026-12-15
> **Depends on**: [game-concept.md](game-concept.md), [systems-index.md](systems-index.md)

This doc sets out the *structure* of the open world, so the code can be built to
hold it before any of the content exists. Kilo's direction: **functionality
first. Get movement and mechanics smooth, build most of the world, then reskin
it with real art.**

---

## 1. The map, from the inside out

| Zone | What it is | Content |
| --- | --- | --- |
| **Myria City** | Open-world city (Stage 2). Busy, modern, split by the river, joined by the suspension bridge. | Activities, puzzles, obstacles, the Hunt Board, shops, respawnable city bosses |
| **Myria Valley** | Open world around the city | Respawnable valley bosses, mid-tier enemies, points of interest |
| **The Wilds** | Three areas outside the valley (below) | Where Hunts happen. Spirit Beasts, Greater Beasts, rare Celestials (A-rank or lower) |
| ↳ **Myria Forest** (west) | Deep woodland | Its own species and loot |
| ↳ **The Grasslands** (south) | Open plains, marsh and lakes | Its own species and loot |
| ↳ **The Mountains** (north) | Rocky and mountainous | Its own species and loot |
| **Frozenkeep and Swordstone Village** | Smaller open world. The Frozen Keep is a dark grey castle wrapping three sides of a mountain, with the Icebox (a permafrost lake) in the gorge (location-references.md) | Weapon stats and enchantments (separate design); its own beasts: Greater Beasts **the Wynbear, the Tuskan and the Oriento**, plus frost leopard, woolly ram, tigers, grizzly, horned yak and the tusked arctic beast (creature-references.md, batch 3) |
| **The Cove** | Small coastal area | The ocean dragon fight: a ranged battle against a beast in the water |
| **Crowe's Academy** | Hub | Dorm, Kiku's Forge, Arena (Bouts) |

**How it's built:** each zone is its own Unity scene, loaded and unloaded around
the player in pieces as they move ("additive streaming"). Things that must survive
a zone change (save data, wallet, XP, hunt progress) live in the always-loaded
`GameServices`, never in a zone scene. Fog hides the edges while pieces load.

---

## 2. Myria City: things to do

The city has to fill hours on its own. Every activity is one of a small set of
reusable **activity types**, so building one gives us many:

| Activity type | Example | Built from |
| --- | --- | --- |
| **Wind puzzle** | Gust blocks onto pressure plates; fly through rings in order | Gust (exists), triggers, a puzzle-state component |
| **Obstacle / time trial** | Rooftop route against the clock; flight course under the bridge | Checkpoints + timer + best-time save |
| **Breakables hunt** | Smash every jar in a district | Breakables (exist) + a district counter |
| **Combat challenge** | Survive waves in an alley; beat X enemies without getting hit | The combat arena (exists) |
| **Respawnable city boss** | A gang lieutenant who returns after a cooldown | Boss spawner (below) |
| **Hunt Board** | Pick a Hunt and get taken to the Wilds | Hunt system (below) |
| **Bouts** (Academy) | 1v1 knock-off-the-platform duels | Separate design |

Every activity reports **start, finish, best result** to the save and to
telemetry, so we can see which ones people actually play.

---

## 3. Hunts

A Hunt is a short, repeatable trip into the Wilds. It's the grind loop: players
should be able to spend hours here working toward upgrades.

### Who can hunt
Jaun, Khris and Bunty (once each is unlocked). The player picks one hero at the
Hunt Board. AI partners are a later addition, and the system is built to allow
them.

### The Hunt Board (decided by Kilo)
Hunts are **targeted**, like a quest board. Each posting names one dangerous
creature that threatens people, and the hunter goes out to take it down before
it causes damage.

Postings unlock in three tiers. A tier opens when **every** hunt in the tier
before it has been cleared with **three stars**.

| Tier | Postings | Unlocked by |
| --- | --- | --- |
| 1. Mid-tier beasts | Several (5 placeholders) | Open from the start |
| 2. Greater Beasts | **5** | 3 stars on every mid-tier hunt |
| 3. Celestials | **3**, all A-rank | 3 stars on every Greater Beast hunt |

**Stars** (all limits are per hunt and tunable):
- 0 stars: failed or timed out.
- 1 star: completed, but slower than the par time.
- 2 stars: under par, but took too many hits.
- 3 stars: under par **and** took no more than the allowed hits.

The board keeps each hunt's best stars and best time separately.

**Rules decided:**
- Time limit: **25 minutes** (generous). The clock starts on arrival, not while travelling.
- Failing or timing out: the hero **keeps half** of what was earned.
- Celestials: **guaranteed** on the Celestial hunts. In Myria Valley they
  roam **rarely** (0.5% per check, lower than in the Wilds) and pay **slightly
  more**: +25% XP and a 25% chance of a second spirit orb.

### The flow

```
Hunt Board (city) ─► Transport ─► The Wilds (smaller forest area)
                                   │
                                   ├─ Spirit Beast encounters (a few packs)
                                   │     each fight fills the TRACKS bar
                                   │
                                   ├─ (very rare) a Celestial appears ◄── rolled once per hunt
                                   │
                                   ├─ Tracks full ─► the Greater Beast shows up
                                   │
                                   └─ Greater Beast defeated ─► Results ─► back to the city
```

| Step | What happens |
| --- | --- |
| **Board** | Choose a posting (the target creature) and a hero. |
| **Transport** | Load the hunt's forest area. |
| **Encounters** | 2–4 packs of **Spirit Beasts**. Each beast beaten adds to the Tracks bar. |
| **Greater Beast** | When Tracks are full, the **Greater Beast** (the strongest of the local species) is revealed. Beating it completes the hunt. |
| **Celestial roll** | Once per hunt, a very small chance that a Celestial (A-rank or lower) also spawns. It's optional and dangerous. |
| **Results** | XP, coins, spirit orbs, then back to the city. |
| **Fail** | The hero goes down or the 25-minute limit runs out → the hunt ends, and the player keeps half of what they earned (tunable). |

### Spirit Beasts
The animals of this world. Each has a **Spirit Expression** and **elemental
abilities**. Exact species come later. The data each species needs:

| Field | Example |
| --- | --- |
| Species name | (TBD) |
| Element | Fire / Water / Earth / Wind / Ice / Lightning / Nature |
| Spirit Expression | The species' signature ability (e.g., a charge, a breath, a burrow) |
| Tier | **Common** (pack member) or **Greater Beast** (the strongest of the species) |
| Stats | Health, damage, speed, resistances by element |
| Drops | Its own drop table |

Every species can have a Greater Beast. So adding one species adds a whole new
hunt.

---

## 4. Celestials and ranks

**Rank scale (destructive potential):** `E < D < C < B < A < S < S+`

- **Alpha Celestials** are **S+**: extremely powerful and usually huge. The
  Colossus at the Bridge is one. They are story events, never random spawns.
- **Wilds Celestials** are **A-rank or lower**. They spawn rarely during hunts.
  - Drops: **exactly 1 spirit orb plus XP** (amount scales with rank).
  - All are pale white marble and dissolve into white dust when beaten.

| Rank | Where | Spawns |
| --- | --- | --- |
| S+ (Alpha) | Story only (the Bridge) | Scripted |
| S | Story or late-game events | Scripted (TBD) |
| A, B, C, D, E | The Wilds, during hunts | Random, very low chance; higher ranks rarer |

### Spawn odds (starting numbers, all on the tuning panel)
- Chance a Celestial appears in a hunt: **2%**.
- If one appears, its rank is rolled with weights:
  E 40 · D 28 · C 18 · B 10 · A 4.
- **Bad-luck protection (optional, on by default):** each hunt without a
  Celestial adds +0.25% to the chance, which resets when one appears. That caps
  the dry spell without making them common. Turn it off for pure luck.

---

## 5. Respawnable bosses (city and valley)

Placed bosses that come back after a cooldown:

| Setting | Meaning |
| --- | --- |
| Respawn time | Real minutes until it returns after being beaten |
| Spawn chance | Chance it's actually there when the timer is up (1 = always) |
| First-kill bonus | An extra reward the first time only |
| Leash range | How far it chases before going back |

Timers are saved, so a boss beaten before quitting is still down after loading.

---

## 6. Infrastructure built now (Unity, `Assets/Scripts/World/Spawning` + `Hunts`)

| Piece | What it does |
| --- | --- |
| `WeightedTable<T>` | Picks from weighted options (ranks, species, drops) with optional bad-luck protection |
| `CelestialRank` | E–S+ ranks, their weights, XP and health multipliers |
| `RespawnTimer` | Down/up timing for respawnable bosses, save-friendly |
| `HuntSession` | The hunt state machine: Travel → Encounters → Greater Beast → Results / Failed; tracks bar; the once-per-hunt Celestial roll; reward totals |
| Tests | `Tests~/CombatCore` runs these without Unity |

Species data, the hunt scene, the Hunt Board UI and puzzle components come next.

---

## The three Wilds areas (Kilo, December 2026)
Each area spawns **different animals** and drops **different loot**, used for armor and
weapon upgrades at Kiku's Forge. Creature references and the proposed area for each are in
[creature-references.md](creature-references.md).

**The Elemental** is a Beast made from **dormant spiritual energy**. It spawns **only in a
dry area**: the dry ground **just north of the city, at the base of the Mountains**.

## Open questions
- How many species per Wilds area?
- Which creatures are the mid-tier and Greater Beast targets? (References in; names to come from Kilo.)
- Par time and allowed hits for each posting.

Answered: time limit 25 min; failing keeps half; respawn timers run only while
playing; Celestials are guaranteed on Celestial hunts and roam the valley rarely
with slightly better loot.
