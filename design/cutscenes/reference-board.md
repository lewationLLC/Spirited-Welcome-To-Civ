# Cutscene reference board (Book 1)

> **Status**: Draft (for Kilo's review). Built on 2026-12-15 from everything in `design/` so far, plus
> the two anime-style videos Kilo sent on 2026-12-15 as the style target.
> **Rules for this board:** the two videos and every image Kilo sent are other artists' work. They are
> described here in words only. Don't copy them into the repo, upload them anywhere or publish them.
> The prompts below are written from scratch and name no artists, studios or existing characters.
> Anything marked **[CHECK]** is a guess from the docs that Kilo needs to confirm.

---

## What Kilo should send next

The biggest gaps first. Each one blocks several cutscenes.

- [ ] **Character looks for everyone except Jaun.** Only Jaun is described (16, long dark locs, gold
      hoop earrings, travel outfit until after the Bridge, then the Academy uniform; both sheets done). We have nothing on how **Khris, Sol, Crowe,
      Yoru, Igbo, Brick, Bunty, Shauna, Jericho or Lord Jax Frost** look. A face, hair and outfit
      picture (or a few words) for each would unlock most of the cutscenes. Khris matters most: he's in
      the Bridge, the Final Flame, homeroom and the Yettiman intro.
- [ ] **Myria City and the suspension bridge.** L12 shows a classic old town, but the Bridge is set in a
      busy **modern** city with a suspension bridge and the ocean at the river mouth. No picture of that
      yet. Needed for the Colossus intro and Final Flame.
- [ ] **Crowe's Academy from outside, homeroom and the gym.** Only the Arena has a reference. Needed for
      the homeroom and rankings cutscenes.
- [ ] **Duneport market and a Transport** (the fire-lifted flying vehicle). Nothing yet.
- [ ] **The Breach streets and the Dark Tournament cage.** Only words so far.
- [ ] **The Hotel in the Middle of Nowhere, the storm and the Shifting Sands.**
- [ ] **The Prison Break, the Yikiza alleyway and Swordstone Village's ninja assassins.** Story beats
      are named but not described. A sentence each on what happens would be enough to start.
- [ ] **Bunty's look and his staff** (The Stick, then the Staff of Zulu).
- [ ] **The Stormcaller Spear** and **the Siege**: is the Yettiman fight the Siege? (Open in
      boss-yettiman.md.)
- [ ] **Answer the style question below**: are cutscenes 2D anime (like the videos) or the game's 3D
      characters with an anime shader?

---

## Style rules (from the two videos, in words)

**One open question first [CHECK]:** `game-concept.md` says the game is **3D painterly** (pixel art as
the fallback). The videos are **2D hand-drawn-style anime**. Either the cutscenes are drawn 2D anime
(a different look from gameplay), or they're made in-engine with a cel/toon shader that copies this
look. Kilo should pick one before any cutscene is built.

What the look is:

- **Cel shading.** Characters have flat colour in two or three tones (light, shadow, deep shadow), no
  soft gradients. Hard shadow edges.
- **Bold dark outlines** on characters and debris. Backgrounds have softer or no outlines.
- **Painterly backgrounds.** Skies, stadium walls and city skylines look brushed and textured, with
  more detail than the characters. Characters sit on top of them like a cel on a painted board.
- **Warm rim light on dark skin.** A thin orange or gold edge light along the side of the face,
  shoulders and arms makes dark-skinned characters pop against dark backgrounds. Use it on every
  hero shot.
- **Dramatic low angles.** Cameras sit at ankle or knee height looking up: feet planting into cracked
  ground, a fighter towering over the frame. Also the opposite: a straight-down overhead shot of the
  aftermath.
- **Dust and debris as shapes.** Dust clouds are big, puffy, cel-shaded blobs in two tones, not
  realistic smoke. Ground breaks into a spiky crown of rock slabs shooting outward. Small pebbles hang in
  the air.
- **Cracked ground.** Dry floors carry long dark crack lines that spread from impacts.
- **Speed lines and light bursts.** Radial lines or sun-ray bursts behind a character during a power-up
  or a grin to camera.
- **Impact frames.** For one or two frames on the biggest hit, the picture flips to pure black
  silhouettes on a white background, then snaps back.
- **Glowing eyes** for monsters and powered-up moments (white or element-coloured).
- **Colour moods.** Video 1: stormy green-grey sky over a ruined stone colosseum, ochre and brown
  ground, sandy dust. Video 2: night city in deep blue through floor-to-ceiling windows, warm lamp and
  fire accents, white marble floor. Pattern: one cool dominant colour plus one warm accent per scene.
- **Editing.** Short cuts (about 1–3 s). Wide establishing shot, then close-ups of feet and fists, a
  held face beat (smirk, glare), then the hit, then a wide shot of the damage.
- **Shot set to reuse:** wide establishing; low-angle hero; feet/ground close-up; over-the-shoulder
  toward the enemy; impact frame; dust-out wide; overhead aftermath; face close-up beat.

**Style line for every image prompt** (extends the line already used for the Higgsfield boss images in
`story-bosses-1-3.md`):

> 2D TV anime key frame, cel shading with hard two-tone shadows, bold dark outlines on characters,
> painterly textured background, warm rim light on dark skin, cinematic low camera, stylised puffy dust
> clouds and flying rock debris, 16:9, no text, no watermark, no logo.

**Keeping faces on-model:** Jaun now has two anime character sheets, saved as Higgsfield **Elements**
(2026-12-16): **"Jaun"** = Academy uniform, his main look (sheet `2e2617ab-d564-4da9-81b4-52ffb6e24194`,
Element `70d614f4-9ada-488f-b35f-aff5bbbf63ab`), and **"Jaun (travel)"** = travel clothes before the
Bridge (sheet `20a5847a-cf7d-4081-91a7-6d2ddec00ad6`, Element `9eb746c3-0c62-47ff-b501-1bdb76a2988c`).
Use the one that matches the scene (the older sheet `dc2c75b2` is retired) in
every prompt with Jaun, and the boss sheets listed in `story-bosses-1-3.md` for each boss.

---

## Cutscene list

| # | Cutscene | Where in the story | Source |
| --- | --- | --- | --- |
| C01 | Into the Arrowhead | Stage 1, Act 1, mission 1.1 | stage-1-mission-flow.md; arrowhead/README.md |
| C02 | Jericho's words | Act 1 (1.1) or remembered in Act 2 (2.2) | stage-1-mission-flow.md (**[OPEN]** there) |
| C03 | Eye of the storm: the Sand Serpent rises | Act 1, 1.2 → 1.4 | stage-1-mission-flow.md; story-bosses-1-3.md |
| C04 | Sand Serpent finisher | End of Act 1 | story-bosses-1-3.md |
| C05 | Duneport: Sol taken | Act 2, 2.1 → 2.2 | stage-1-mission-flow.md |
| C06 | Out of Death Valley: the Great Gate reveal | Act 2, 2.4 | death-valley/README.md; great-gate/README.md |
| C07 | Brick stands | Act 2, 2.7 | stage-1-mission-flow.md |
| C08 | Yoru and Igbo | Act 2, 2.8 | stage-1-mission-flow.md |
| C09 | The Beast transforms | Act 2, 2.9 (phase 2 beat) | story-bosses-1-3.md |
| C10 | The Beast finisher | Act 2, 2.9 | story-bosses-1-3.md |
| C11 | Crowe knows where he is | Act 2, 2.10 (end of Stage 1) | stage-1-mission-flow.md |
| C12 | The Bridge: the Colossus comes in from the sea | Stage 2, Ch. 1 (intro) | story-bosses-1-3.md |
| C13 | Final Flame | Stage 2, Ch. 1 (finisher) | story-bosses-1-3.md; game-concept.md |
| C14 | Homeroom: Khris takes over | Stage 2, 2-2 (Khris unlock) | stage-1-mission-flow.md |
| C15 | Result Unavailable (rankings) and Crowe explains the Bouts | Stage 2, 2-3b | stage-1-mission-flow.md |
| C16 | Bout intro and surrender | Academy Arena, every Bout | game-concept.md; academy-arena/README.md; godot/README.md |
| C17 | After the Prison Break: The Stick | Bunty unlock **[CHECK]** details | game-concept.md; stage-1-mission-flow.md |
| C18 | Yikiza Gang Lieutenant | An alleyway, after Bunty joins **[CHECK]** | story-bosses-1-3.md (Boss Roster) |
| C19 | Swordstone Village: Shauna and the assassins | Shauna unlock | stage-1-mission-flow.md; creature-references.md (S1) |
| C20 | The march north and the Frozen Keep reveal **[CHECK]** | Before the Yettiman | boss-yettiman.md; location-references.md |
| C21 | The Icebox **[CHECK]** | Frozenkeep area | location-references.md |
| C22 | The Yettiman crashes down | Yettiman intro | boss-yettiman.md |
| C23 | The Yettiman draws the club | Yettiman phase 2 beat | boss-yettiman.md |
| C24 | Fist clash and the warrior released | Yettiman finisher | boss-yettiman.md |
| C25 | The entrance to Myria Valley **[CHECK]** | Placement unknown | location-references.md (L13) |

**Short reusable stings** (not full cutscenes, but the same look): Greater Beast reveal when the Tracks
bar fills; Celestial appearing during a hunt; Celestial breaking into marble and white dust; wave-clear
finisher (already in the game: slow motion, zoom, gold shockwave, "WAVE CLEAR"). Shots for these are at
the end.

---

## C01. Into the Arrowhead

**What happens:** Jaun meets Sol, and they fly into the Arrowhead, the Edge of Civilization. First look
at the city and its landmark: a giant obsidian arrowhead buried point-first in the ground.
**Characters:** Jaun, Sol. **Location:** the Arrowhead (desert port city, two bays, rock pillar).
**References:**
- `design/arrowhead/reference.jpg` and `design/arrowhead/README.md` for setting, palette and mood. The
  picture is **missing the arrowhead itself**; the README describes it (obsidian, tilted 20–30°, point
  southeast, crater rim built over).
- Kilo's ref **L1** (sandstone wall and desert city, described in location-references.md) may also be
  the Arrowhead **[CHECK]**.
- Jaun's outfit: travel clothes, described at the end of story-bosses-1-3.md.

**Missing:** how Jaun and Sol meet; Sol's look; whether this is a cutscene or played (the mission list
calls 1.1 "Playable") **[CHECK]**.

**Shots:**
1. **Extreme wide, aerial, slow push in.** Over the sea toward the coast; the obsidian arrowhead rises
   out of the city, taller than the palace dome. Midday blue sky, orange rock, the arrowhead a dark
   blue-violet slash.
2. **Low angle from the causeway, looking up.** Jaun flies overhead with Sol on his back; wind whips
   his locs and wraps. Dust kicks off the causeway behind him.
3. **Close-up, Jaun's face, rim-lit.** He sees the arrowhead for the first time. Hold.
4. **Wide, from behind them.** They dive toward the crater rim and the terraced streets; the
   arrowhead's shadow falls across the city.

**Key-frame prompt:**
> [style line] A huge desert port city on a sunny coast at midday, built around a gigantic dark obsidian
> arrowhead driven point-first into the ground at a steep angle, taller than a domed palace, its glassy
> chipped faces catching blue-violet light. A layered red-orange sandstone rock pillar towers on the right.
> In the foreground, low camera looking up, a 16-year-old Black boy with long dark locs and gold hoop
> earrings flies on swirling wind, a young woman holding on to his back; cream tunic and tan wrap vest
> flapping. Blue sky, wispy clouds, sand blowing off the rooftops.

---

## C02. Jericho's words

**What happens:** Jericho tells Jaun to lay low and find his brother. Either shown at the start or
remembered in Duneport (C05). **[OPEN]** in stage-1-mission-flow.md.
**Characters:** Jaun, Jericho. **Location:** unknown (the Arrowhead? the Wildlands?) **[CHECK]**.
**References:** none. **Missing:** who Jericho is, his look, where this happens.
**Dialogue note:** Jaun speaks High Lucarian (gibberish, subtitled in square brackets).

**Shots:**
1. **Wide, warm dusk.** Two silhouettes on a rooftop or ledge; long shadows.
2. **Over-the-shoulder on Jericho**, a hand on Jaun's shoulder. Subtitle beat.
3. **Close-up, Jaun's eyes**, a slow nod. If used as a memory in C05, desaturate it and add soft
   film-grain edges.

**Key-frame prompt:**
> [style line] Dusk on a flat sandstone rooftop above a desert city. An older man, seen from behind and
> in shadow, rests a hand on the shoulder of a 16-year-old Black boy with long dark locs and gold hoop
> earrings. Long orange shadows, a warm sunset sky with purple clouds, quiet and serious mood.

---

## C03. Eye of the storm: the Sand Serpent rises

**What happens:** Jaun and Sol fly through a sandstorm, break into the calm eye, and a boss health bar
appears. The Sand Serpent bursts out of the Shifting Sands below.
**Characters:** Jaun (in his Aerosphere), Sol (on his back), the Sand Serpent.
**Location:** the storm and its eye over the Shifting Sands.
**References:**
- Creature: story-bosses-1-3.md, Boss 1 (dark brown jagged scales, eel-like, whiskered face, no back
  spines, ridged plates, sand stream from its mouth).
- Higgsfield: Serpent v2 `fa8e3f9f` (still a little cobra-like, redo noted), fight scene `23f0a51e`.
- Video 1's look fits well: sand-coloured dust blobs, a dark sky, shards bursting out of the ground.

**Missing:** the Hotel in the Middle of Nowhere (1.3) and what the storm wall looks like up close.

**Shots:**
1. **Tracking shot, behind Jaun**, in a wall of orange-brown sand, streaks of grit like speed lines.
2. **Burst into the eye: wide.** Sudden calm, a ring of storm wall all around, sunlight shafts falling on
   smooth dunes. The boss bar slams in.
3. **Low angle from the sand.** A ripple races across the dunes; the Serpent erupts, sand pouring off
   its scales in big cel-shaded clouds, rock shards flying.
4. **Close-up, the Serpent's whiskered face**, mouth opening, glowing throat, a jet of sand at camera.

**Key-frame prompt:**
> [style line] Inside the calm eye of an enormous sandstorm, a ring of swirling orange-brown storm wall
> all around, sunbeams falling on smooth dunes. A colossal eel-like serpent with jagged dark-brown scales,
> a long whiskered face and ridged armour plates down its spine bursts up out of the sand, throwing huge
> puffy dust clouds and rock shards. In the foreground, a boy with long dark locs flies inside a glowing
> sphere of wind, a young woman on his back.

---

## C04. Sand Serpent finisher

**What happens:** The last Aerrow punches through a cracked plate. The Serpent falls back into the
sand and the storm starts to clear. Hands off to Duneport.
**Characters:** Jaun, Sol, the Serpent. **Location:** the eye of the storm.
**References:** story-bosses-1-3.md (finisher); Aerrow look in game-concept.md and power-references.md
(spell circle, compressed-air cylinder, the air around Jaun kicking back).

**Shots:**
1. **Close-up, Jaun's palm.** A spell circle opens in front of it; the air around him snaps backward.
2. **Impact frame.** Black silhouettes on white: the air cylinder punching through the Serpent's back.
3. **Wide, slow motion.** The Serpent arcs and crashes into the dunes; a dome of sand blows outward.
4. **Wide, high angle.** The storm wall thins; blue sky opens overhead. Jaun and Sol hang in the light.

**Key-frame prompt:**
> [style line] Climax shot: a boy with long dark locs in a sphere of wind fires a dense rolling cylinder
> of compressed air from a glowing spell circle in front of his palm, the air around him blasting backward.
> The blast punches through a giant dark-brown serpent's cracked armour plate in a burst of shards and
> glowing cracks. Swirling sand everywhere, a gap of blue sky opening above.

---

## C05. Duneport: Sol taken

**What happens:** In Duneport's market, Sol is recognised and they're split up. Jaun watches her
manager hurry her into a Transport, a metal flying vehicle lifted by fire. Alone, he remembers Jericho
(C02) and leaves.
**Characters:** Jaun, Sol, Sol's manager, a crowd. **Location:** Duneport market.
**References:** none. **Missing:** Duneport, the Transport, Sol, her manager. Why Sol is recognised
(is she famous?) **[CHECK]**.

**Shots:**
1. **Wide, busy market**, awnings and dust in warm light; a crowd starts to point at Sol.
2. **Over-the-shoulder from Jaun**, crowd pushing between them; Sol looks back.
3. **Low angle.** The Transport lifts off on jets of fire, dust and cloth awnings blowing outward.
4. **Close-up, Jaun alone** in the dust as it settles. Cut to C02 as a memory.

**Key-frame prompt:**
> [style line] A crowded desert market with cloth awnings and spice stalls, late-afternoon light. A metal
> flying transport lifts off on jets of orange fire under its hull, blasting dust and awnings outward. In
> the foreground, from behind, a boy with long dark locs and gold hoop earrings stands still in the
> pushing crowd, watching it go.

---

## C06. Out of Death Valley: the Great Gate reveal

**What happens:** After the flight run, Jaun comes out of Death Valley's straight, cut-through cleft
onto the Breach's farmland, and sees the Great Gate. Hands off to the Great Gate mission.
**Characters:** Jaun. **Location:** Death Valley's southeast mouth, the farmland, the Great Gate.
**References:**
- `design/death-valley/README.md` (sheer sliced walls, glassy obsidian streaks, thin strip of sky).
- `design/great-gate/approach-distant.jpg` = Kilo's ref **L3** (pale limestone wall on a green hill,
  dark gatehouse, Citadel on the Hill behind).
- `design/great-gate/approach-near.jpg` = Kilo's ref **L2** (one giant carved arch, braided pilasters,
  bright plaza through the arch).
- Route: `design/world/overhead-layout.png`.

**Missing:** the man-bat creatures from the flight run (2.3) if they appear here.

**Shots:**
1. **Inside the valley, low and fast.** Sheer walls whip past, a thin strip of sky above, deep shadow.
2. **Light bursts.** The walls open; the camera pushes into bright green farmland. Sun rays and dust.
3. **Extreme wide (L3 framing).** The long pale wall, the dark gatehouse, the Citadel on its hill, a huge
   pink-streaked sky.
4. **Low angle at the arch (L2 framing).** Jaun lands on the paved road; the arch towers over him, the
   Breach glowing through it.

**Key-frame prompt:**
> [style line] A boy with long dark locs flies out of a narrow, perfectly straight canyon with sheer sliced
> rock walls into bright green rolling farmland. Ahead, a long pale limestone wall with round towers runs
> along a hill, its dark ornate gatehouse in the centre, and a hilltop citadel rises behind it. Huge sky
> with pink-white streaks of cirrus, late-afternoon sun, light rays pouring out of the canyon mouth.

---

## C07. Brick stands

**What happens:** After the hostage fight in the Breach, Jaun speaks life into Brick, a large enslaved
man. Brick stands and walks off, away from the city, to find his destiny.
**Characters:** Jaun, Brick, freed hostages. **Location:** the Breach streets.
**References:** stage-1-mission-flow.md 2.6–2.7 (Brick is big: bigger model and more health).
**Missing:** Brick's look; what "speaks life" looks like on screen (words only, or a visible power?)
**[CHECK]**; the Breach streets.

**Shots:**
1. **Wide, aftermath.** Soldiers down, dust settling, freed people huddled.
2. **Low angle on Brick kneeling**, chains broken; Jaun crouches in front of him.
3. **Close-up two-shot.** Jaun speaks (subtitled Lucarian); light catches Brick's eyes.
4. **Wide from behind.** Brick stands, towers over everyone, and walks out toward open country, back to
   camera. Warm low sun.

**Key-frame prompt:**
> [style line] A dusty street in a crooked frontier town after a fight, broken chains on the ground. A
> huge, broad-shouldered Black man rises from his knees, towering over a 16-year-old Black boy with long
> dark locs who looks up at him. Low camera, warm sunset rim light on both, dust hanging in the air,
> freed people watching from the background.

---

## C08. Yoru and Igbo

**What happens:** Yoru and Igbo run into Jaun in the Breach. Jaun answers in High Lucarian. Yoru knows a
little Lucarian, learns Jaun is looking for his brother, and points him to the Dark Tournament.
**Characters:** Jaun, Yoru, Igbo. **Location:** the Breach (market or back alley).
**References:** stage-1-mission-flow.md 2.8 ("animated cutscene"); great-gate/README.md for the Breach's
feel (liars, thieves and merchants).
**Missing:** Yoru's and Igbo's looks; who Igbo is.

**Shots:**
1. **Wide, crowded alley**; Yoru and Igbo round a corner at a run and nearly collide with Jaun.
2. **Over-the-shoulder on Yoru**, his face working out the Lucarian.
3. **Close-up, Jaun:** "[I am looking for my brother, a mighty warrior.]"
4. **Two-shot, Yoru grinning**, pointing down the alley toward torchlight: the Dark Tournament.

**Key-frame prompt:**
> [style line] A narrow, busy back alley in a shady merchant town, hanging lanterns and laundry, warm
> torchlight. Two young men skid to a stop in front of a 16-year-old Black boy with long dark locs and gold
> hoop earrings; one of them leans in, grinning and pointing down the alley toward a glowing doorway.

---

## C09. The Beast transforms

**What happens:** Phase 2 beat in the Dark Tournament cage. The huge human fighter turns into his beast
form: dark skin, red eyes, fur, a tail and bat-like wings.
**Characters:** the Beast, Jaun, the crowd. **Location:** the cage arena under the Breach.
**References:** story-bosses-1-3.md, Boss 2 (6'9", 285 lb; Metamorphic; Yikiza Clan, belongs to
Goldjaw). Higgsfield: Beast v2 `8de571c8` (both forms), fight scene `a6050046`. Video 2's mood fits:
dark room, warm fire accents, glowing eyes, close body shots.
**Missing:** the cage arena itself.

**Shots:**
1. **Low angle, the Beast's back** as it hunches; muscles split, fur spreading.
2. **Close-up, eyes snap red**; glow on a dark face.
3. **Wings tear open**, chain-link rattling, torches gusting; dust from the cage floor.
4. **Wide from the crowd behind the fence**, silhouettes in front, the winged beast roaring.

**Key-frame prompt:**
> [style line] An underground chain-link cage arena lit by torches, a packed crowd pressed against the
> fence in dark silhouette. In the centre, a huge dark-skinned fighter mid-transformation into a furred
> werewolf-like chimera with glowing red eyes, a tail and large bat-like wings tearing open, roaring.
> A small boy with long dark locs crouches ready across the cage. Warm fire light, deep shadows.

---

## C10. The Beast finisher

**What happens:** Jaun leaps off the cage wall and drives a flying kick into the Beast's chest. The Beast
goes through the cage door and turns back into a man. The crowd chants for Jaun.
**Characters:** Jaun, the Beast. **Location:** the cage arena.
**References:** story-bosses-1-3.md (finisher). Video 1's impact frame and video 2's black-on-white
silhouette frame are the model for the hit.

**Shots:**
1. **Low angle, Jaun's feet** push off the chain-link; the fence bows.
2. **Impact frame**, black silhouettes on white: the kick landing in the chest.
3. **Wide, slow motion**: the cage door bursts open, the Beast flies through, fur and feathers of dust.
4. **Overhead, straight down**: the man lies in a crater of debris outside the door, human again.

**Key-frame prompt:**
> [style line] Dynamic action key frame: a slim boy with long dark locs flies feet-first off a chain-link
> cage wall and drives a flying kick into the chest of a huge winged, furred beast, smashing it through a
> metal cage door. Speed lines, flying chain-link and rock debris, torchlight, a shocked crowd behind the
> fence.

---

## C11. Crowe knows where he is

**What happens:** Crowe approaches Jaun. Yoru steps in, then realises he owes Crowe money too. Crowe
calls it even if Jaun comes with him. In broken Lucarian, Crowe asks if Jaun has a twin. Jaun says yes.
Crowe smiles: he knows exactly where he is. **End of Stage 1.**
**Characters:** Crowe, Jaun, Yoru. **Location:** outside or inside the Dark Tournament.
**References:** stage-1-mission-flow.md 2.10. **Missing:** Crowe's look (the most important adult in the
story: he runs the Academy).

**Shots:**
1. **Low angle, Crowe's shoes** stepping into a pool of torchlight.
2. **Medium on Yoru**, his confident face dropping when he recognises Crowe.
3. **Close-up, Jaun**, hearing "twin" in his own language.
4. **Close-up, Crowe's smile.** Cut to black. Title card for Stage 2 **[CHECK]**.

**Key-frame prompt:**
> [style line] A dim stone corridor behind an underground fight arena, a single torch. A tall, calm older
> man in a long coat stands in the light, half-smiling, looking down at a 16-year-old Black boy with long
> dark locs, bruised from a fight. A nervous young man stands frozen between them. Low camera, deep
> shadows, warm rim light.

---

## C12. The Bridge: the Colossus comes in from the sea

**What happens:** Crowe brings Jaun to Myria City. A giant marble knight (an Alpha Celestial) walks in
from the ocean and stops knee-deep at the river mouth, facing the suspension bridge. Jaun and Khris
take off from the bridge to fight it.
**Characters:** Jaun, Khris (first appearance), Crowe, students on the bridge, the Colossus.
**Location:** the suspension bridge, the river mouth, modern Myria City.
**References:**
- story-bosses-1-3.md, Boss 3 (pale smooth marble, plate armour, closed helm, sword and shield, 25–30×
  Jaun's height; knees in the water, ocean behind).
- Higgsfield: Colossus v2 `812c17ee`; old fight scene `6c5b8bb1` is **out of date** (stone arch bridge,
  classical city). **Anime redo (2026-12-16): `0becfb19-4991-4331-ad81-9eff2e4e141b`**: modern
  suspension bridge, glass-tower city on both banks, the knight in the river mouth with the ocean
  behind, Jaun floating in his travel clothes, Khris on fire jets. The camera came out high rather
  than low; Khris's look comes from his old image and is still a placeholder.
- Kilo's creature refs **3** (armoured mech with a scythe) and **6** (hunched brute) are the closest
  Celestials (creature-references.md).
- Kilo's ref **L12** (classic old town, clock tower, aqueduct) is Myria City's possible old centre.

**Missing:** a modern-city and suspension-bridge reference; Khris's look; how Jaun and Khris first meet
on the bridge (do they recognise each other?) **[CHECK]**.

**Shots:**
1. **Extreme wide, from the bridge deck.** The sea at the river mouth bulges; a white helm rises out of
   the water, then shoulders. Water pours off in cel-shaded sheets.
2. **Low angle, at water level.** The Colossus plants a foot; a wave rolls up the river at the bridge.
3. **Medium on the twins**, side by side at the railing, crowd running behind them. Two faces, one
   look.
4. **Wide, low angle up from the deck.** Jaun lifts off on wind, Khris on fire jets from his feet,
   balancing with fire from his hands; the knight raises its sword above them.

**Key-frame prompt:**
> [style line] A colossal knight in full plate armour with a closed helm, a longsword and a kite shield,
> all made of smooth pale-white marble, stands knee-deep at the mouth of a river, the open ocean behind it.
> In front of it, a modern suspension bridge with tall towers and cables joins two halves of a busy modern
> city. Two 16-year-old Black boys take off from the bridge deck, one carried by swirling wind, the other
> on jets of fire from his feet and hands. People flee along the bridge. Late-afternoon sky.

---

## C13. Final Flame

**What happens:** The finisher. A silence beat. Jaun's blue flame shows for the first time: potential
energy drawn in from all around him, his eyes glowing. Khris fires his charged Flare of Fire into it. It
becomes Final Flame and explodes like an H-bomb in the Colossus's chest, throwing it back into the
river, where it bursts into marble chunks that dissolve into white dust.
**Characters:** Jaun, Khris, the Colossus. **Location:** a rooftop by the river, the river mouth.
**References:** story-bosses-1-3.md (finisher row); game-concept.md (blue flame: potential energy, eyes
show possible outcomes); Higgsfield Final Flame scene `582ee484`.
**Missing:** what Jaun's eyes "see" (possible outcomes) as a visual idea **[CHECK]**.

**Shots:**
1. **Silence beat, extreme close-up of Jaun's eye** turning blue; ghostly overlays of possible outcomes
   flicker in it.
2. **Wide on the rooftop, low angle.** Blue flame spirals into Jaun from the city around him: light
   pulled off streetlamps, water and stone.
3. **Over-the-shoulder on Khris** firing an orange-red Flare of Fire into the blue; it turns white-hot.
4. **Impact frame, then extreme wide.** The blast hits the chest; the knight flies back into the river
   and breaks into marble chunks that turn to white dust and light over the sea.

**Key-frame prompt:**
> [style line] Two 16-year-old Black boys on a city rooftop at dusk. One stands wreathed in spiralling
> bright-blue flame, drawing streams of blue light in from all around, his eyes glowing blue. The other
> fires a charged blast of orange-red fire into the blue flame, and it erupts as a blinding white-gold
> beam that slams into the chest of a colossal white marble knight standing in a river mouth, its armour
> cracking apart into marble chunks and white dust. Strong backlight, shockwave rings, flying debris.

---

## C14. Homeroom: Khris takes over

**What happens:** The day after the Bridge (school was cancelled after the attack). Khris sits next to
Jaun in homeroom. The player takes control of Khris for the first time.
**Characters:** Khris, Jaun, classmates (some saw the Bridge). **Location:** Crowe's Academy, homeroom.
**References:** stage-1-mission-flow.md 2-2. **Missing:** the Academy building, the classroom, school
uniforms (does Jaun change out of his travel clothes after the Bridge? story-bosses-1-3.md says the
travel outfit lasts "until after the Bridge") **[CHECK]**.

**Shots:**
1. **Wide, morning light** through tall windows; students whispering and glancing at Jaun.
2. **Medium two-shot**: Khris drops into the seat next to Jaun with a grin.
3. **Close-up, Jaun**, a little lost among so many people.
4. **Close-up, Khris**, looking at camera as control passes to the player.

**Key-frame prompt:**
> [style line] A bright academy classroom in the morning, tall windows and warm sunlight. Two 16-year-old
> Black twin brothers sit side by side at desks; one leans back grinning, the other, with long dark locs
> and gold hoop earrings, sits stiffly and looks around at whispering classmates. Soft, warm mood.

---

## C15. Result Unavailable, and Crowe explains the Bouts

**What happens:** In gym, Jaun takes the combat ranking test. The machine can't measure him and shows
"Result Unavailable". He's ranked B. Crowe appears and explains the Bouts. Khris translates.
**Characters:** Jaun, Khris, Crowe, gym class. **Location:** the Academy gym, then the Academy Arena.
**References:** stage-1-mission-flow.md 2-3b; Bout rules in game-concept.md (octagon over the moat,
ring-out or zero health, the loser kneels); `design/academy-arena/reference.jpg` and README for the
arena; godot/README.md for what exists in-game (countdown, FIGHT, no flying in Bouts).
**Missing:** the gym and the ranking machine.

**Shots:**
1. **Low angle**, Jaun striking the ranking machine; its screen glitches and flashes
   "RESULT UNAVAILABLE" in red.
2. **Reaction wide**: the class goes quiet.
3. **Crowe steps in**; cut to an **establishing high wide of the Arena** (high in the stands, looking down
   at 30–40°, silhouetted crowd in front, the glowing cyan moat around the octagon).
4. **Close-up, Khris** muttering the translation to Jaun.

**Key-frame prompt:**
> [style line] A huge sunken night stadium under a dark ribbed dome, tens of thousands of spectators in
> steep tiers glittering with lantern lights. At the bottom, a raised octagonal sandstone fighting
> platform with marked zones, surrounded by a ring of glowing cyan water. Camera high in the stands
> looking down, dark cheering silhouettes framing the foreground.

---

## C16. Bout intro and surrender

**What happens:** The short sting before and after every Bout: the two fighters on the octagon, the
countdown, FIGHT. At the end, the loser kneels in surrender or falls into the moat.
**Characters:** the player's hero and a random Fire, Water or Earth student.
**Location:** the Academy Arena. **References:** as C15; the arena README's palette and lighting.
**Missing:** the Academy students' looks (12 movesets: 4 each for Fire, Water and Earth).

**Shots:**
1. **Wide, arena reveal**, crowd roar, the moat glowing up on the platform.
2. **Split low angles**, each fighter in their corner, element flaring (fire, water, rock).
3. **Close-up, feet on the centre line**; "3, 2, 1, FIGHT".
4. **End: low angle**, the beaten fighter kneeling, winner standing over them, cyan light from below;
   or a **ring-out splash** in the moat.

**Key-frame prompt:**
> [style line] Two teenage fighters face off on a raised octagonal sandstone platform in the middle of a
> glowing cyan moat inside a packed night stadium. One has fire curling around his fists; the other has
> water spiralling around her arms. Low camera at the platform edge, cyan light from below, crowd lights
> sparkling behind.

---

## C17. After the Prison Break: The Stick **[CHECK]**

**What happens:** After the Prison Break, Bunty becomes playable. Jaun starts training him with his
staff, which Bunty calls "The Stick". (It becomes the Staff of Zulu as it upgrades.)
**Characters:** Bunty, Jaun. **Location:** unknown **[CHECK]**.
**References:** game-concept.md (Bunty: staff extends and grows; starts weak and slow, wild swings);
creature-references.md ref 16 (Bunty's staff combo sheet "Weakening Charge", described there).
power-references.md says Bunty has no reference images otherwise.
**Missing:** the Prison Break itself; Bunty's look; how he meets the twins; the staff's look.

**Shots:**
1. **Wide, training ground at dawn**: Bunty swings the staff wildly and spins himself off balance.
2. **Close-up, Jaun** trying not to laugh.
3. **Low angle, the staff stretches** past camera as Bunty pokes; dust ring when it slams down.
4. **Medium, Bunty grinning**, holding up "The Stick".

**Key-frame prompt:**
> [style line] Dawn on an empty training yard. A stocky teenage boy swings a plain wooden staff wildly,
> the staff stretching longer mid-swing, kicking up a ring of dust. A slim boy with long dark locs and gold
> hoop earrings watches with crossed arms and a small smile. Soft gold light, long shadows.

---

## C18. The Yikiza Gang Lieutenant **[CHECK]**

**What happens:** Jaun, Khris and Bunty face a Yikiza Gang Lieutenant in an alleyway, after Bunty joins.
Name and powers **[OPEN]** (story-bosses-1-3.md, Boss Roster).
**Characters:** Jaun, Khris, Bunty, the Lieutenant, Yikiza thugs (in-game already: Yikiza Thugs,
Shieldmen, the Enforcer). **Location:** a Myria City alley **[CHECK]**.
**References:** none for the Lieutenant. Video 2's night city mood (deep blue, warm lamp and fire
accents) fits a night alley.
**Missing:** everything about the Lieutenant.

**Shots:**
1. **Low angle down a wet night alley**, neon or lamp light, the three heroes walking in.
2. **Reveal**: thugs step out of doorways; the Lieutenant's eyes catch the light.
3. **Three-shot, low**: each hero powers up (wind, fire, staff).

**Key-frame prompt:**
> [style line] A narrow night alley in a modern city, wet ground reflecting warm lamps, deep blue shadows.
> Three teenage heroes walk in side by side: one with swirling wind around his feet, one with fire on his
> fists, one holding a long staff. At the far end, a big figure in a sharp coat waits with thugs stepping
> out of doorways. Low camera.

---

## C19. Swordstone Village: Shauna and the assassins

**What happens:** The Swordstone Village chapter. The player plays as Shauna while Jaun and Khris help
fight off ninja assassins.
**Characters:** Shauna, Jaun, Khris, ninja assassins. **Location:** Swordstone Village.
**References:** creature-references.md ref **S1** (snowy terraced town up a cliff, stone keep on a rock,
frozen river valley with stone bridges, warm windows, red-brown roofs). Shauna's kit in
game-concept.md (sword plus ice: freezing cone, icicles, ice spikes, lobbed ice block).
**Missing:** Shauna's look; the assassins' look; why they're attacking.

**Shots:**
1. **Wide, snowfall over the terraced village**, warm windows against blue snow.
2. **Rooftop, low angle**: dark figures drop from the eaves.
3. **Close-up, Shauna's sword** frosting over; ice spikes burst along the ground at the assassins.
4. **Wide**: the three heroes back to back in the street.

**Key-frame prompt:**
> [style line] A snowy mountain town built in terraces up a cliff, a stone keep on a rock above it, warm
> lit windows and red-brown roofs, falling snow, blue night. On a snowy street, a teenage girl with a
> frost-covered sword sends a line of ice spikes bursting out of the ground at masked assassins dropping
> from the rooftops. Low camera, ice shards and snow spray.

---

## C20. The march north and the Frozen Keep reveal **[CHECK]**

**What happens:** Lord Jax Frost's army marches north with Crowe and three teens riding wolfdogs (from
the existing Higgsfield scenes, per boss-yettiman.md). First look at the Frozen Keep. **[CHECK]** whether
this is its own cutscene and whether it's the Siege.
**Characters:** Jaun, Khris, a third teen **[CHECK]** (Bunty? Shauna?), Crowe, Lord Jax Frost, the
Frost Army. **Location:** the tundra; the Frozen Keep.
**References:** location-references.md: the Frozen Keep wraps three sides of one mountain, dark grey
stone. South side = Kilo's ref **L6** (walled town, timber houses, gate plaza with lanterns); northwest
= **L8** (black fortress in the cliff, high arched bridge over the gorge); northeast = **L7** (greenhouse,
steaming hot spring, pale red tree). **L4** and **L5** (ice-crystal castle, dark castle against a
glacier) for the slopes between. **L10** for the journey north (alpine meadow → snowfields → frozen lake
→ glacier).
**Missing:** Lord Jax Frost (human and polar-bear form); the wolfdogs; the Frost Army's armour.

**Shots:**
1. **Extreme wide, aerial**: a long column of soldiers and wolfdogs crossing snowfields (L10 strip two).
2. **Low angle, wolfdog paws** in the snow; the teens riding.
3. **Crest of a ridge**: the Frozen Keep's south side rises (L6 framing), dark grey walls climbing the
   mountain, lanterns in the gate plaza.

**Key-frame prompt:**
> [style line] An army in fur-trimmed armour marches across a snowfield under a pale sky, with three
> teenagers riding huge wolf-like dogs at the front beside an older man in a long coat. Ahead, a massive
> dark grey castle wraps around a snowy mountain, a walled town of timber houses climbing the rock below
> it, lanterns glowing at its gate. Falling snow, cold blue palette with warm lantern accents.

---

## C21. The Icebox **[CHECK]**

**What happens:** A location reveal: the gorge under the Frozen Keep's northwest bridge holds a lake
frozen into permafrost, the Icebox. Far out in the mist, a soft groan echoes. Something lived down
there, unseen for three generations. A future boss hook.
**Characters:** Jaun, maybe a local telling the story **[CHECK]**. **Location:** the Icebox.
**References:** location-references.md (the Icebox and the creature below); Kilo's ref **L8** for the
bridge and gorge; **L10** strip three (frozen lake with cracked blue ice).
**Missing:** where in the story this plays.

**Shots:**
1. **Wide, from the high arched bridge** looking down into the gorge: a flat white-blue sheet of ice
   to the horizon, icicles hanging off the bridge.
2. **Ground level on the glass-like surface**, mist rolling in; tiny figure walking away from camera.
3. **Extreme close-up of the ice**: deep below, a huge dark shape slides past. A low groan. Cut.

**Key-frame prompt:**
> [style line] A vast frozen lake in a deep mountain gorge, its surface smooth and glassy like
> permafrost, fading into thick white mist at the horizon. A high stone arched bridge hung with icicles
> spans the gorge above, a black fortress carved into the cliff beside it. A lone small figure stands on
> the ice; far beneath the surface, a huge dark shape is barely visible. Cold, quiet, eerie.

---

## C22. The Yettiman crashes down

**What happens:** The Yettiman slams into the battlefield, leaving a crater and a ring of blown snow.
Lord Jax Frost charges in polar-bear form and is thrown, turning back into a man as he falls. Khris's
fire washes over the giant and turns to steam. The snow settles on Jaun, alone between the giant and the
fallen lord, with a small smirk.
**Characters:** the Yettiman, Lord Jax Frost, Khris, Jaun, Frost Army soldiers.
**Location:** a frozen battlefield on the tundra near the Frozenkeep.
**References:** boss-yettiman.md (intro, creature: 12 ft of blue-white permafrost, a bearded warrior's
face inside the ice, fur and bronze scraps frozen in, permafrost club on its back). Higgsfield: model
sheet `7b6fa809`; scenes `50ec3d5f` (slam), `583ebea8` (fire turns to steam). Video 1 matches this
cutscene almost shot for shot: landing in a crown of debris, dust wall, low feet shot, grin to camera.
**Missing:** Lord Jax Frost and his polar-bear form; does Jaun carry the Stormcaller Spear here?
**[CHECK]**

**Shots:**
1. **Extreme wide, battlefield.** A shadow grows on the snow; impact. A crown of ice slabs bursts up,
   a ring of snow blows out at camera.
2. **Tracking side shot**: a polar bear charges in, is backhanded, and spins through the air, turning
   into a man mid-flight.
3. **Medium**: fire washes over the giant's chest and hisses into steam. Glowing eyes through the
   steam.
4. **Low angle behind Jaun's boots**, snow settling; he lifts his head. Close-up: the smirk.

**Key-frame prompt:**
> [style line] A frozen battlefield on open tundra. A twelve-foot giant made of cracked blue-white
> permafrost, glowing pale-blue eyes, the faint face of a bearded warrior visible inside the ice of its
> head, scraps of old fur and bronze armour frozen into its shoulders, stands in a fresh crater ringed by
> blown snow and jutting ice slabs. Steam rises where fire splashes off its chest. In the foreground, low
> camera behind him, a 16-year-old Black boy with long dark locs stands alone in the settling snow, a small
> smirk. Soldiers lie scattered behind.

---

## C23. The Yettiman draws the club

**What happens:** Phase 2 beat. The Yettiman pulls the permafrost club off its back and roars.
**Characters:** the Yettiman, Jaun. **Location:** the battlefield.
**References:** boss-yettiman.md phase 2; Higgsfield `3b90318a` (draws club).

**Shots:**
1. **Low angle, over the Yettiman's shoulder**: its hand closes on the club; frost cracks up its arm.
2. **Wide**: the club swings round and slams into the ice; spikes burst along a line toward camera.
3. **Close-up, the roar**, frost vapour pouring out, snow blasting off the ground.

**Key-frame prompt:**
> [style line] Low camera looking up at a twelve-foot giant of blue-white permafrost as it drags a massive
> club of solid ice off its back and roars, frost vapour pouring from its mouth, a line of ice spikes
> bursting out of the frozen ground toward the viewer. A small boy with long dark locs braces in the
> foreground. Grey-blue sky, swirling snow.

---

## C24. Fist clash and the warrior released

**What happens:** At 10% health, Jaun's fist meets the Yettiman's fist; shockwave rings. Then the
finisher: a single bolt of royal-blue lightning charges Jaun's spear and he drives it through the
Yettiman's chest. The giant shatters into falling ice crystals; the ghost of the bearded warrior rises.
Jaun plants his spear in the snow and bows.
**Characters:** Jaun, the Yettiman, the warrior's spirit. **Location:** the battlefield.
**References:** boss-yettiman.md (phase 3, finisher, origin: a northern warrior with an Indomitable
Spirit, released at last); Higgsfield `0567378f` (fist clash), `686c150f` (spear vs club), `275fdb09`
(hole through the chest, spirit rising), `96364e56` (spirit-pressure roar).
**Missing:** the Stormcaller Spear's look; the warrior's ghost (face, clothes) beyond "bearded".

**Shots:**
1. **Profile wide**: two fists meet; **impact frame** in black and white; shockwave rings blow the snow
   flat.
2. **Low angle**: a royal-blue lightning bolt falls into the raised spear.
3. **Wide**: the spear goes through the chest; the giant shatters into a slow rain of ice crystals.
4. **Medium, quiet**: the ghost of a bearded warrior rises, pale blue; Jaun plants the spear and bows.
   Choir swell.

**Key-frame prompt:**
> [style line] On a snowy battlefield at dusk, a giant made of blue-white ice shatters into a slow rain of
> glittering crystals, and from them rises the pale, glowing ghost of a bearded warrior in old furs. A
> 16-year-old Black boy with long dark locs has planted a spear in the snow and bows his head to the
> spirit. Royal-blue lightning still crackles along the spear. Calm, reverent, cold blue light with a warm
> rim on the boy.

---

## C25. The entrance to Myria Valley **[CHECK]**

**What happens:** A location reveal: two needle-sharp peaks with a narrow gap between them over a meadow
of wildflowers, the natural gateway into the valley. **[CHECK]** when this plays: the trip to Myria City
before the Bridge (C12), or the first time the player leaves the city into the open world.
**Characters:** Jaun (and Crowe, if it's on the way to the Bridge) **[CHECK]**.
**Location:** the valley entrance. **References:** Kilo's ref **L13** (location-references.md); **L11**
(Myria Forest) and **L9** (grasslands and marsh) for what lies beyond.

**Shots:**
1. **Low angle through wildflowers**, the two peaks far ahead.
2. **Push through the gap**: wind, petals in the air.
3. **Extreme wide on the other side**: the whole valley, the river, the city on the horizon.

**Key-frame prompt:**
> [style line] Two needle-sharp mountain peaks with a narrow gap between them rise over a green meadow full
> of bright wildflowers. Low camera in the flowers, a boy with long dark locs flying through the gap on
> swirling wind, petals lifting in his wake. Clear blue sky, big white clouds, bright hopeful mood.

---

## Reusable stings (hunts and the open world)

**Greater Beast reveal** (when the Tracks bar fills; world-activities-hunts.md). References: the Greater
Beasts in creature-references.md (refs 9, 11, 12, 13, 14; S2 Wynbear, S3 Tuskan, S7 Oriento; ref 10 for
the Cove's ocean dragon).
- Shots: ground shakes, birds scatter (wide) → low angle on huge feet or claws → one roar close-up with
  the name card.
- Prompt: *[style line] A giant bear with blue ice crystals growing from its back and forearms rears up
  out of a snowy pine forest, roaring, snow blasting off the trees. A small hunter with long dark locs
  stands in the foreground. Low camera.*

**Celestial appears / dissolves** (all pale white marble; break apart and fade into white dust).
References: creature-references.md refs 1 and 2 (the two A-rank Celestials so far).
- Shots: the air goes still and colour drains (wide) → a pale figure steps out of a light flare →
  on defeat, marble cracks, chunks fall, white dust lifts away in slow motion.
- Prompt: *[style line] A tall, thin, pale white figure with a long neck and huge smooth head, made of
  polished marble, breaks apart into chunks that dissolve into drifting white dust and light in a dark
  forest clearing.*

**Wave clear** (already in the game, stage-plan.md): longer freeze, slow motion, camera zoom, gold
shockwave, flash, "WAVE CLEAR". The anime videos add one thing worth trying: a one-frame black-on-white
impact frame on the last hit.

---

## Sources used

- `design/gdd/`: game-concept.md, stage-1-mission-flow.md, story-bosses-1-3.md, boss-yettiman.md,
  location-references.md, creature-references.md, power-references.md, world-activities-hunts.md,
  systems-index.md (Cutscenes is system #29, not started), stage-plan.md.
- `design/arrowhead/`, `design/death-valley/`, `design/great-gate/`, `design/academy-arena/`,
  `design/world/` READMEs and images.
- `Spirited/godot/README.md` (in-game: Academy Arena Bouts, combat test arena, wave-clear finish).
- Style target: the two anime videos Kilo sent on 2026-12-15 (other creators' work, described only).
