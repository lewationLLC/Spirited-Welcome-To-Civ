# Stage 1 Mission Flow (Story Lane)

*Created: 2026-12-14 from Kilo's outline*
*Status: Draft (for Kilo's review)*
*See also: [game-concept.md](game-concept.md), the location briefs in `design/`.*

Stage 1 is the linear story lane, played as **Jaun only**. It has two acts and
ends when Crowe tells Jaun he knows where his twin brother is. Stage 2 is the
open world (Myria Valley, the Frozenkeep and Swordstone Village).

Items marked **[OPEN]** need Kilo's decision.

---

## Language: High Lucarian

Jaun speaks High Lucarian, and the player hears it as **Sims-style gibberish**,
the way everyone else in the world experiences it. Characters who know a
little Lucarian (Yoru, Crowe, later Khris) translate for the player.
Jaun's High Lucarian lines are subtitled inside square brackets, e.g.
`[I am looking for my brother.]`, so the player knows he's speaking Lucarian.

---

## Act 1

| # | Map / mission | Type | What happens |
| ---- | ---- | ---- | ---- |
| 1.1 | **The Edge** | Playable | Jaun meets **Sol**. They fly into the Arrowhead, known as the Edge of Civilization. |
| 1.2 | **The storm** | Flight section | Jaun and Sol fly through a sandstorm. It ends with a boss health bar appearing out of nowhere as Jaun flies into a clearing, the eye of the storm. |
| 1.3 | **The Hotel in the Middle of Nowhere** | Simple playable stage, little functionality | A stop before the storm. |
| 1.4 | **Boss 1: The Sand Serpent** | Boss fight | In the eye of the storm, the Sand Serpent slithers out of the Shifting Sands. Ends Act 1. |

Note: Jericho tells Jaun something before he leaves the Arrowhead (lay low,
find his brother). **[OPEN]** Is that scene shown in 1.1, or only remembered in Act 2?

## Act 2

| # | Map / mission | Type | What happens |
| ---- | ---- | ---- | ---- |
| 2.1 | **Duneport market** | Playable (map 3) | Jaun and Sol come out of the storm into Duneport. In the market Sol is recognized and they're separated. Jaun watches her manager usher her into a **Transport** (a metal flying vehicle pushed up by fire, like a flying car or bus). |
| 2.2 | Jaun alone | Cutscene | He remembers Jericho's words: lay low and find his brother. He leaves Duneport. |
| 2.3 | **The Valley of Death** | Flight mission (on rails) | Jaun flies down the valley, dodging and shooting stationary targets and **man-bat creatures**, like a trench run in a Star Wars game. |
| 2.4 | Arrival | Cutscene | Hands off to the Great Gate. |
| 2.5 | **The Great Gate** | Mission | Already greyboxed in the first draft of the game files; use it as reference. |
| 2.6 | **The Breach: protect the hostages** | Escort / defense fight | Jaun fights off soldiers to protect enslaved people. Each hostage has a health bar; **the mission fails if any hostage dies**. **Brick** is a large hostage: bigger model, bigger hitbox, more health. |
| 2.7 | Brick | Cutscene | Jaun speaks life into Brick. Brick stands and walks off, away from the city, to find his destiny. |
| 2.8 | Yoru and Igbo | Animated cutscene | Yoru and Igbo run into Jaun in the Breach. Jaun replies in High Lucarian. **Yoru** (a bastard child of a lesser Dawnfire family member) knows a little Lucarian. Jaun says he's seeking his brother, a mighty warrior. Yoru says he might find him through the **Dark Tournament**. |
| 2.9 | **The Dark Tournament** | Three fights in a row in a cage arena | Jaun signs up and starts winning money to pay Yoru's debts. Fight 3 is **Boss 2: The Beast**. |
| 2.10 | Crowe | Cutscene | **Crowe** approaches Jaun. Yoru steps in, then realizes he owes Crowe money too. Crowe will call it even if Jaun comes with him. In broken Lucarian, Crowe asks if Jaun has a twin brother. Jaun says yes, he's been looking for him. Crowe smiles: he knows exactly where he is. **End of Stage 1.** |

Note: the old world map shows Death Valley as a cutscene. It is now a
playable flight mission (2.3), and Duneport is a new map between the Hotel
and the Valley. The overhead map in `design/world/` needs updating.

---

## After Stage 1: The Bridge and Khris's first day

**The Bridge is Stage 2, Chapter 1.** It happens right after the Dark
Tournament: Crowe takes Jaun to Myria City to meet Khris. Khris's school day
is the day after, because school was cancelled after the attack.

| # | Mission | Playable as | What happens |
| ---- | ---- | ---- | ---- |
| 2-1 | **The Bridge: Boss 3, the Colossus Celestial** | Jaun | On the way into Myria City, Jaun fights and destroys the Celestial. Only the students who were on the Bridge know it was him. |
| 2-2 | **Homeroom** | **Khris** (first time playable) | The day after The Bridge (school was cancelled after the attack). Khris sits next to Jaun in homeroom. |
| 2-3 | **The school day** | Khris | Jaun has hardly ever been around other people. Khris guides him to objectives across the school through **all six classes**, helping him fit in. |
| 2-3a | Class 1: Homeroom | Khris | **[OPEN]** objective |
| 2-3b | Class 2: **Gym, rankings** | Khris, then cutscene | Jaun goes to get his combat ranking. The equipment can't measure him and shows **"Result Unavailable"**. He's ranked **B** based on what they know of his fighting. Crowe appears and explains the rules of the Bouts to Jaun and the player; Khris translates into the High Lucarian gibberish. |
| 2-3c–f | Classes 3–6 | Khris | **[OPEN]** names and objectives |

**Name check:** Kilo called the Bridge boss both the **Colossus Celestial** and
the **Alpha Celestial**. **[OPEN]** Same creature (e.g. "the Colossus, an Alpha
Celestial"), or should one name be used?

## When each hero becomes playable

Playable characters unlock at story moments: the player starts a level as the
new character.

| Hero | First playable | Notes |
| ---- | ---- | ---- |
| Jaun | Start of the game | Only playable hero through Stage 1 and The Bridge |
| Khris | Stage 2, the school day | Morning after The Bridge |
| Bunty | After **the Prison Break** | Jaun starts training him with his staff, which Bunty first calls **"The Stick"**. As it's upgraded to extend for longer-range attacks, it becomes the **Staff of Zulu**. |
| Shauna | The **Swordstone Village** chapter | The player plays as her while Jaun and Khris help fight off ninja assassins. |

**[OPEN]** Can the player switch freely between unlocked heroes after that?

---

## Bosses so far

| # | Boss | Where |
| ---- | ---- | ---- |
| 1 | The Sand Serpent | After the Hotel (end of Act 1) |
| 2 | The Beast | Dark Tournament, final cage fight |
| 3 | The Colossus Celestial | The Bridge (Stage 2, Chapter 1) |
| 4–9 | Revealed as the game's story is written | |

**Current focus:** fight patterns for bosses 1–3 (to be written with
Game Studios `/design-system`).

**Celestials**: all are pale white and made of a smooth, marble-like material
that breaks apart and fades away when they're defeated. Besides the Colossus,
Celestials appear very rarely in the open world as stronger-than-mini-boss
spawns with better rare drops.

---

## Maps to build for Stage 1

1. The Edge / the Arrowhead
2. The Hotel in the Middle of Nowhere (simple)
3. The storm flight run, ending in the eye of the storm (Sand Serpent arena)
4. Duneport (market)
5. The Valley of Death (flight run)
6. The Great Gate (greybox exists)
7. The Breach (streets, hostage fight)
8. The Dark Tournament cage arena
