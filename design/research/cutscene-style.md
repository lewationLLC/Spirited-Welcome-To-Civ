# Cutscene Style Research: matching Kilo's two reference videos

> Researched 2026-12-15. Nothing was generated, bought or installed. The two
> reference videos are another creator's work (watermarked "blxck.ai" /
> "BLXCK"). They are described here in words only, as a style target. No
> frames from them are stored in this repo, and none should be.

---

## Two-minute summary

**What the look is:** 2D TV-anime fight scenes. Thick dark ink outlines,
two-tone cel shading on the characters, soft painted backgrounds, heavy color
grading per scene, and fast cutting (a new shot about every 1.5 to 2
seconds). Every fight beat sells force with dust clouds, flying debris, speed
lines, and one or two "impact frames" where the picture flashes to pure
black-on-white silhouettes for a split second.

**How it's almost certainly made:** with AI. The watermark says ".ai", and
nearly every frame of motion is unique and smooth, which is how AI video
models move (hand-drawn anime usually holds each drawing for 2 frames). The
usual recipe: design the characters as still images, make one still
"keyframe" per shot, animate each still into a 3 to 5 second clip with an
image-to-video model, then cut the clips together in an editor with music,
sound effects and flash frames. Which exact tools this creator used is not
public. That part is a guess.

**Decided (Kilo, December 2026): the hybrid.** Built so far in Godot: the anime look on characters, the
in-engine cutscene player and the Bout intro, and playback for pre-rendered .ogv videos.

**What I recommend for Spirited: a hybrid.**
1. **Big story moments** (the Bridge, the Colossus finisher, first Bout,
   boss intros) are **pre-rendered AI video** made in Higgsfield, which Kilo
   already has, then played in Godot as a video file. This is the only
   route that gets close to the reference's quality without a team of
   animators.
2. **Small, frequent moments** (Bout intros, a boss's roar, level-start
   flyovers) are **made in Godot** with the game's own 3D models, a toon
   shader, outlines and scripted camera moves. These can never fully look
   like the reference, but they're free to change and always match gameplay.

**Cost (Higgsfield quotes taken today, nothing spent):** a 5-second test clip
at 480p is about 15 credits; the same clip finished at 1080p is about 80
credits (Seedance 2.5). A cheaper model (Kling 3.0) is about 10 credits per
5 seconds. Still keyframes are about 1.5 credits each. A 30-second scene
with retries will likely land between 300 and 900 credits.

**The hard part is keeping Jaun looking like Jaun** across many shots. Fix:
make one approved anime character sheet per character first, save each as a
Higgsfield **Element**, and feed it into every keyframe and every clip.

**Rules:** use the reference videos for style only. Don't copy their
characters, shots or watermark. Use paid plans for anything shipped. Steam
requires a disclosure that the game contains pre-generated AI content.

---

## 1. Style breakdown (for an artist or an AI prompt)

What I checked: contact sheets and 16 frames from both videos, plus a local
scene-cut and duplicate-frame analysis with ffmpeg (run on this machine; the
files were not sent anywhere).

### Format facts
- Both are phone screen recordings (720x1280, 24 fps). The actual picture is
  a **16:9 landscape video letterboxed** in the middle of the vertical frame,
  with a player timestamp and the creator's watermark on top. So the source
  is widescreen, which is what Spirited needs anyway.
- Video 1: about 21 s, roughly 13 to 15 shots. Video 2: about 28 s, roughly
  15 to 17 shots. **Average shot: 1.5 to 2 s.** The longest holds are about
  3 to 4 s (an establishing wide or an aftermath shot).
- Nearly every frame differs from the one before it. Classic hand-drawn
  anime animates "on twos" (each drawing held 2 frames), so this smooth,
  every-frame motion is a strong hint of AI video. Caveat: screen recording
  and re-compression add noise, so this is a strong hint, not proof.

### Line work
- Thick, dark brown-black outlines around characters, thinner lines inside
  (folds, muscles, face). Line weight is heavier on the shadow side and on
  outer silhouettes.
- Backgrounds have **little or no outline**. They're painted, which makes
  the characters pop off them. This is the classic TV-anime split: lined
  characters over a painted background.
- Hard-edged "crack" lines on the ground (Video 1) and marble veins (Video 2)
  are drawn as dark linework so they read clearly.

### Shading
- **Two-tone cel shading** on characters: one flat base color plus one
  hard-edged shadow shape. Occasionally a third, darker tone in deep folds.
- **Rim light**: a thin warm (orange or gold) edge light along the shoulders,
  arms and face on the side facing the light source. This shows up on almost
  every character close-up and is a big part of the "premium" feel.
- Skin is rendered in rich warm browns with a cool, darker shadow tone; no
  gray-washing. Highlights on skin are small and sharp (cheekbones, biceps,
  bald head).
- Glowing eyes on masked or powered characters: pure white with a small soft
  glow, no pupil.

### Color palettes per scene
- **Video 1, ruined colosseum, storm:** sky in murky **green-gray and
  olive** with dark churning clouds and one break of pale yellow light;
  ground in **warm ochre, khaki and mud brown**; dust clouds in **sand beige
  with brown shadow**. The overall grade is warm and desaturated, like old
  film, with a green tint in the shadows. A god-ray (shaft of light) falls
  diagonally across the arena wall in one shot.
- **Video 2, night penthouse:** a **teal-blue night** city through
  floor-to-ceiling windows, warm **amber** practical lights (lamps, recessed
  ceiling lights, a small fire), and **white marble and white sofas** that
  act as a bright stage for dark figures. High contrast: near-black suits
  against white. Small spots of **red** (blood, embers) are the only
  saturated warm accents.
- Common rule: **one dominant hue family per scene plus one warm accent**,
  and the characters' skin and rim light are always the warmest thing on
  screen.

### Background treatment
- Painterly, soft-edged, with simplified detail that fades with distance.
- Atmospheric depth: far elements (stadium wall, city towers) are lighter
  and lower-contrast; near elements are darker and sharper.
- Environments show damage that tells the story: cracked earth, broken
  stone, scattered banknotes and overturned furniture.

### Camera language
- **Low-angle wides** with fighters small against a huge environment
  (the colosseum, the glass penthouse) to set scale.
- **Ground-level foot shots**: the camera at ankle height as a foot slams
  down and the ground cracks, debris hopping up. A power cue before an
  attack.
- **Over-the-shoulder from behind** the hero, looking at the enemy or the
  blast in the distance.
- **Hero close-up with radial speed lines** behind the character (the
  "charging in" shot), body leaning toward camera, grinning.
- **Foreshortened punch / grab toward the lens**: a hand fills a third of
  the frame.
- **Top-down overhead** aftermath shot (Video 2): bodies, sofas and stairs
  seen from directly above, like a crime-scene map.
- **Inferred moves** (from how framing shifts between sampled frames): slow
  push-ins on standoffs, fast whip/tracking moves on lunges, small
  camera shake on impacts, and a slow drift on wides. No long handheld
  takes; every move is short and purposeful.

### Cut rhythm
- A beat pattern you can copy: **wide (2 to 3 s) → detail/power cue (1 s) →
  action (1.5 s) → impact (2 to 6 frames of flash) → reaction (1.5 s) →
  reset wide (2 to 3 s)**.
- Clusters of very short cuts (a few frames each) right around hits. The
  analysis found two such bursts in each video, about half a second long.
- Cuts land on the impact or on the start of a motion, never in the middle
  of a slow move.

### VFX
- **Dust clouds**: big, puffy, cel-shaded cumulus shapes with a hard
  shadow side, not realistic smoke. They roll outward from impacts and hang
  in the background of wides.
- **Debris**: angular rock shards and flat stone slabs thrown upward;
  in Video 1 a burst of huge pointed rock spikes erupts in a ring
  (an earth power).
- **Shockwave bursts**: a star-shaped flash or a ring of debris at the
  point of impact, seen from far away.
- **Speed lines**: radial lines behind a charging character; streaked
  motion trails on fast lunges.
- **Impact frame**: the whole picture flips to **pure black silhouettes on a
  white background** for a few frames at the moment of a big hit (Video 2).
  This is a classic anime trick and the single cheapest way to make a hit
  feel enormous.
- **Smear frames** (stretched, blurred in-between drawings on fast swings)
  are implied by the motion; AI video gives a softer version of this as
  motion blur.
- Light-based VFX: lens flare on lamps, god-rays, embers.

---

## 2. How these videos are most likely made today

**Confirmed:**
- The creator brands itself as AI (".ai" watermark). I could not find a
  public page from the creator describing their tools.
- The general AI anime workflow that guides and tool makers describe is
  **keyframes first**: make still images for the key moments of a fight,
  then animate each one ([Picsart](https://picsart.com/blog/how-to-make-ai-fight-videos/),
  [aiimagetovideo.pro](https://aiimagetovideo.pro/blog/anime-with-best-fight-scenes/),
  [Dreamina guide](https://dreamina.capcut.com/resource/anime-fight)).
- Image-to-video models accept a **start frame and an end frame** to guide
  a shot; Kling also takes multiple keyframes and up to many reference
  assets for consistency ([Kling anime image-to-video](https://kling.ai/explore/anime_image_to_video_kling_ai)).
- Character consistency today comes from **saved character references**:
  Higgsfield calls them **Elements** (pick a saved character with @ in the
  prompt), and Seedance 2.0 and 2.5 accept several reference images per clip
  ([Higgsfield: Seedance 2.0](https://higgsfield.ai/blog/generating-with-seedance-2-0),
  [Higgsfield: consistent characters](https://higgsfield.ai/blog/best-ai-video-consistent-characters)).
- The usual sequence: design characters and style, storyboard, generate
  each shot, add voice or lip sync, edit into a final cut
  ([Higgsfield: AI animated short film](https://higgsfield.ai/blog/ai-animated-short-film-2026)).

**Educated guess (not confirmed) for these two videos:**
1. Character and location stills made in an image model with a strong
   anime look (Midjourney's Niji mode, Nano Banana, Seedream or similar).
2. Each shot animated separately for 3 to 5 s with a start frame, in a
   model good at action (Kling, Seedance, Hailuo, Veo or similar), keeping
   only the best 1 to 2 seconds.
3. The impact frame (white silhouettes) is probably made in the editor,
   not by the AI: take a frame, threshold it to black and white, hold it
   for 2 to 4 frames.
4. Edited in a phone/desktop editor (CapCut-style) with music, hit sounds,
   speed ramps and flash cuts; possibly upscaled.
5. Frame interpolation (making extra in-between frames) is not needed;
   these models already output smooth 24 fps.

---

## 3. Options for Spirited's cutscenes

Spirited's game art target is 3D painterly (see `gdd/game-concept.md`), and
the existing Higgsfield images use the style line "Vibrant modern TV anime
key frame, clean line art, cel shading, cinematic lighting".

| | a. Pre-rendered AI video | b. Real-time in Godot | c. Hybrid |
| --- | --- | --- | --- |
| Quality vs the reference | Closest: same kind of tool made the reference | Clearly 3D; with strong art can feel "anime-like", not hand-drawn | Best of both where each fits |
| Cost | Credits per clip (see below) | Free tools; cost is time and 3D assets | Credits only for big beats |
| Effort for Kilo | Low tech skill: writing prompts, picking takes, editing | High: animation, camera keys, shaders. Needs a developer | Medium |
| Character consistency | The weak spot; needs character sheets + Elements + retries | Perfect: it's the same model every time | Good |
| Matches gameplay look | No: switches from 3D game to 2D anime | Yes | Contrast is fine if used for "story chapters" |
| Changes later | Each change means regenerating clips | Edit and re-run | Mixed |
| Godot | VideoStreamPlayer + .ogv file | AnimationPlayer + Camera3D | Both |

### a. Pre-rendered AI video in Godot

**Godot side:**
- Core Godot plays **only Ogg Theora** video (`.ogv`) with optional Vorbis
  audio. Convert MP4 with ffmpeg. The Godot docs suggest **1080p at most,
  preferably 30 fps** for desktop and **720p** for mobile or web, and give
  quality 6 for video and audio. They warn that official ffmpeg releases
  from before 20 Feb 2025 can produce broken Theora, and that 64-bit Windows
  builds have had Theora encoding artifacts, so use a recent build
  ([Godot docs: Playing videos](https://docs.godotengine.org/en/4.8/tutorials/animation/playing_videos.html)).
  Note: I could only read the docs through search summaries (the docs site
  was blocked from this session), so check the page for exact wording.
- Conversion commands (run in the folder with the clip):

  ```
  ffmpeg -i bout_intro.mp4 -c:v libtheora -q:v 7 -c:a libvorbis -q:a 5 bout_intro.ogv
  ```

  Scaled to 1080p height with a keyframe every 2 seconds, which makes
  skipping and seeking smoother:

  ```
  ffmpeg -i bout_intro.mp4 -vf "scale=-2:1080" -r 24 -c:v libtheora -q:v 7 -g 48 -c:a libvorbis -q:a 5 bout_intro.ogv
  ```

  To check your ffmpeg can do this, run `ffmpeg` alone and look for
  `--enable-libtheora` and `--enable-libvorbis` in the `configuration:` line.
- Advice: keep the source at 1080p, 24 fps (what the models output). `-q:v`
  runs 0 to 10; 6 to 8 is the sweet spot. Theora is bigger than MP4 for the
  same quality, so expect roughly 2 to 5 MB per second at 1080p q7 (my
  estimate; test one clip). For a game that also ships a lot of 3D, 720p is
  a fine fallback for long scenes.
- Scene setup: a `CanvasLayer` with a full-screen `VideoStreamPlayer`
  (Anchors: Full Rect, **Expand** on), `Stream` set to the `.ogv`. In C#,
  call `Play()` and listen to the `Finished` signal to hand control back.
  Let the player skip with a button press (call `Stop()` and go on).
- Keep music and sound effects as separate Godot audio if you want to
  change them later without re-encoding video.

**Making the clips:** see the pipeline in section 4.

### b. Real-time in-engine cutscenes (toon look)

How it's done:
- **Cel shader**: a custom `ShaderMaterial` whose light function snaps
  lighting to 2 or 3 hard bands. Free Godot 4 options exist, for example
  *Flexible Toon Shader* (MIT, Asset Library) and *Complete Cel Shader for
  Godot 4* on godotshaders.com ([Asset Library](https://www.godotengine.org/asset-library/asset/1900),
  [godotshaders](https://godotshaders.com/shader/complete-cel-shader-for-godot-4/)).
  Paid packs on itch.io add outlines and comic shaders. Any add-on goes
  through the usual scan-first rule before install.
- **Outlines**: the "inverted hull" trick (a second material pass that draws
  the mesh slightly bigger, inside-out, in solid dark brown) set as the
  material's `next_pass`. A screen-space edge shader is the alternative.
- **Anime-specific tricks from Guilty Gear Xrd** (the best-known 3D game
  that passes for 2D anime): hand-edited normals so shadow shapes are clean,
  a **light per character** that lights only that character so shading always
  looks posed, and **limited animation** (holding poses for 2 to 3 frames
  instead of smooth motion). Cutscenes also removed 3D cues like perspective
  wobble to look flatter ([GDC Vault: GuiltyGearXrd's Art Style](https://gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The),
  [Motomura handout PDF](https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf),
  [Famitsu on Xrd's cutscenes](https://www.famitsu.com/news/201508/27087024.html)).
- **Camera work**: `AnimationPlayer` keys a `Camera3D` (position, rotation,
  FOV) and character animations on one timeline; `Engine.TimeScale` for
  hit-stops.
- **Effects that copy the reference**: a full-screen shader that, for 3
  frames, turns everything into black silhouettes on white (impact frame);
  a radial speed-line overlay; cel-shaded dust using billboard sprites or
  particles with a stepped color ramp; small camera shake on hits.

How close can it get? With a skilled 3D artist and hand-tuned models, it can
look like a high-end anime game (Guilty Gear, Dragon Ball FighterZ). With the
current greybox and no dedicated artist, it will look like a stylized 3D
game, not like the reference. Painted backgrounds and dramatic posing are the
hardest parts to match.

### c. Hybrid (recommended)

- **In-engine:** anything that repeats or sits right next to gameplay: Bout
  intros (opponent walks out, name card, camera orbit over the moat), knock-out
  into the moat, boss roars, level-start flyovers, ultimate activations
  (Jaun's Windstorm with an impact frame).
- **Pre-rendered anime:** one-off story beats: the Colossus finisher (Final
  Flame), Khris's reveal, chapter openings, the first Bout's big moment.
- Present the pre-rendered ones as a deliberate "anime chapter" style (a
  short black flash in and out) so the jump from 3D to 2D feels intended.

---

## 4. Recommended pipeline (step by step)

**What Higgsfield offers right now** (checked through Kilo's connected
account, browsing only):
- **Character Sheet workflow** with an **Anime** style (front, side and back
  views of one character, drawn), made with Seedream 5.5 at 2K.
- **Elements**: save a character once and reference it in any prompt.
  Element references work with Nano Banana, Seedream, GPT Image, Seedance 2.0,
  Cinema Studio video, and Kling 3.0 (Kling only if you also give a start
  image).
- **Video models** that take a start frame and character references:
  Seedance 2.5 (default; 4 to 30 s; 480p draft then finish at 1080p or 4K;
  up to 30 reference images), Seedance 2.0, Kling 3.0 / 4.0, Wan 3.0, Veo 3.1,
  Cinema Studio Video 3.0 and 4.0 (genre "action", speed ramps including an
  "impact" option, multi-shot).
- **Genjutsu motion transfer**: a reference video drives your character's
  motion. Useful later with Kilo's own recorded moves (never with someone
  else's video).
- **Video upscale** and **Editing Room** (cutting clips together) inside
  Higgsfield.
- Cost quotes today: Seedance 2.5, 5 s, 480p draft = **15 credits**;
  5 s at 1080p = **80 credits**; Kling 3.0, 5 s = **10 credits**; one
  Seedream 5.5 2K still = **1.5 credits**.

**Steps for Kilo:**

1. **Write the beat.** One paragraph: who, where, what happens, how it ends.
2. **Make the shot list** (format below). 8 to 15 shots for a 20 to 30 s
   scene. Copy the rhythm from section 1: wide, power cue, action, impact,
   reaction, wide.
3. **Lock the characters.** Run Higgsfield's Character Sheet in **Anime**
   style for Jaun (16, long dark locs, gold hoop earrings, his outfit) and
   each opponent. Approve one sheet each and **save it as an Element**. Do
   this once; reuse forever.
4. **Lock the locations.** Make one wide still of the Academy Arena at
   night in the anime style, using `design/academy-arena/README.md` palette
   and layout. Save it too.
5. **Make one keyframe per shot.** A still image for each row of the shot
   list, with the style line, the character Element(s) and the location
   still as references. Pick the best of 2 to 4 tries. This is where most of
   the quality is decided, and stills are cheap.
6. **Animate each keyframe** with Seedance 2.5 (start image = the keyframe,
   character Element as reference, 5 s, **480p draft**, audio off). Try 2
   drafts per shot. When one is right, **finalize it at 1080p**. Use Kling
   3.0 for cheap tests or simple moves.
7. **Edit.** Cut each clip down to its best 1 to 2 seconds. Add impact
   frames (hold a black-and-white silhouette frame for 2 to 4 frames), white
   flashes, speed ramps, camera shake, music and hit sounds. Use Higgsfield's
   Editing Room or a free editor (DaVinci Resolve, CapCut). Export 1920x1080,
   24 fps MP4.
8. **Convert and drop into Godot** with the ffmpeg command in section 3a,
   then put the `.ogv` in the project's cutscene folder.
9. **Log it.** Record every kept image and clip ID in the design doc, as
   the boss docs already do, so shots can be redone later.

### Shot list format

| # | Length | Shot (size / angle) | Camera move | Action | VFX | Keyframe ID | Video model + settings | Sound | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2.5 s | Extreme wide, high in the stands, 35° down | Slow push-in | Crowd roars; two fighters walk onto the octagon | Camera-flash sparkles in stands | | Seedance 2.5, 5 s, 480p draft | Crowd swell | Draft |
| 2 | 1 s | Ankle-height close-up of Jaun's feet | Static, tiny shake | Wind kicks up dust in a ring around his feet | Dust ring, loose grit | | | Wind whoosh | |
| 3 | 0.2 s | Impact frame | None | Silhouettes at the moment of contact | Black on white | (made in editor) | | Bass hit | |

### Three example prompts (written for Spirited, not copied)

Start every image prompt with the project's style line, then add the shot
details. Character names below stand for the saved Elements.

**1. Establishing wide: Bout night** (keyframe)
> Vibrant modern TV anime key frame, clean line art, cel shading, cinematic
> lighting, no text, no watermark. A vast sunken night stadium seen from high
> in the stands, looking down at 35 degrees. Steep tiers of spectators wrap
> all the way around, glittering with thousands of tiny camera flashes. Far
> below, a raised octagonal sandstone fighting platform sits in the center,
> ringed by a moat of glowing cyan water that lights the platform's base from
> below. Two small fighters face each other on the platform. Dark navy
> vaulted roof with ribbed beams and pin lights. Foreground spectators as
> dark silhouettes with raised arms. Painted, soft-edged background; deep
> navy and teal palette with warm gold highlights on the platform. 16:9.

Motion prompt for the clip: *Slow, steady push-in toward the platform. The
crowd waves and flashes flicker. The moat shimmers. Light drifting haze. No
cuts.*

**2. Jaun charges in** (keyframe)
> Same style line. Medium close-up of Jaun, a 16-year-old Black boy with long
> dark locs and gold hoop earrings, leaping toward the camera mid-spin-kick
> on the sandstone platform, body leaning hard into the motion, determined
> grin. White radial speed lines burst out behind him. Ribbons of pale
> wind swirl around his legs, kicking up sand-colored cel-shaded dust.
> Warm gold rim light on his shoulders and face, cool cyan glow from the moat
> below. Thick dark outlines on the character, two-tone shading, painted
> stadium lights blurred behind. 16:9.

Motion prompt: *He spins through the kick toward the lens, locs whipping;
the wind ribbons tighten into an arc. Fast whip-pan following him, small
camera shake on the kick's end.*

**3. Aerrow hits: the knock-out** (keyframe for the hit, then the impact frame)
> Same style line. Low over-the-shoulder shot from behind Jaun, his arm
> thrust forward. A glowing circular spell ring hangs in the air in front of
> his palm, and a dense cylinder of compressed air blasts out of it across
> the platform, kicking his locs and clothes backward from the recoil. Far
> side of the octagon: a water-element opponent is struck mid-chest, lifted
> off their feet toward the cyan moat, spray exploding upward. Shards of
> sandstone fly. Night stadium blurred behind. 16:9.

Motion prompt: *The air blast fires; the opponent is thrown backward off the
edge and into the moat with a huge splash. Camera holds steady, then a quick
push-in on the splash.*
Then in the editor: take the frame where the blast connects, turn it into
pure black silhouettes on white, and hold it for 3 frames right before the
splash.

---

## 5. Legal and safety notes

- **Reference only.** Using someone else's videos to study pacing, color and
  camera language is normal. Don't copy their characters (the masked
  fighter, the bearded brawler, the white-gi kid), their exact shots or shot
  order, their locations as composed, or their watermark. Never upload their
  video or frames to any AI tool as a reference (that would also feed their
  work into the tool). Spirited's own scenes (the Academy Arena, wind powers,
  the moat) keep the work distinct.
- **Who owns AI output.** In the US, purely AI-generated material isn't
  protected by copyright; human-made parts (your own characters' design,
  your selection, arrangement and editing of the clips) can be. So your
  edited cutscene is better protected than any single raw clip
  ([US Copyright Office, AI Part 2](https://www.copyright.gov/newsnet/2025/1060.html),
  [Library of Congress blog](https://blogs.loc.gov/copyright/2025/02/inside-the-copyright-offices-report-copyright-and-artificial-intelligence-part-2-copyrightability/)).
- **Higgsfield:** its help center says users own their generations and can
  use them commercially, with no extra license. But the terms also give
  Higgsfield a broad license to your content and the right to train on it
  (unless on Enterprise), outputs aren't exclusive, and legal protection
  against third-party claims is Enterprise-only. The terms changed in 2026
  after public backlash, so read the current version before release
  ([Higgsfield help center](https://higgsfield.ai/creator-hub/help-center/account-and-privacy/who-owns-my-generations-and-can-i-use-them-commercially),
  [Higgsfield terms](https://higgsfield.ai/terms-of-use-agreement),
  [MindStudio on the backlash](https://mindstudio.ai/blog/higgsfield-terms-of-service-backlash)).
  I couldn't open higgsfield.ai directly from this session, so this is from
  search summaries.
- **Kling:** commercial use is for **paid** members; free-tier output is
  personal use only and keeps a watermark (per secondary guides; the
  official paid-service terms are dated 2026-04-21)
  ([Kling paid service terms](https://kling.ai/docs/payment-policy),
  [Kling user policy](https://kling.ai/docs/user-policy)).
- **Midjourney / Niji:** paid plans allow commercial use; a company with
  over US$1M yearly revenue needs the Pro or Mega plan
  ([Midjourney commercial use](https://docs.midjourney.com/hc/en-us/articles/27870375276557-Using-Images-Commercially)).
- **Steam:** the store's AI disclosure still requires saying the game
  contains **pre-generated** AI content (it shows on the store page); AI
  tools used only behind the scenes no longer need disclosing (changed
  January 2026) ([PC Gamer](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/),
  [VGC](https://www.videogameschronicle.com/news/valve-has-significantly-rewritten-steams-rules-for-how-developers-much-disclose-ai-use)).
- **Audio:** turn off AI audio generation in video models and use sound you
  have rights to, so music licensing stays clear.
- **Tone:** Video 2 includes blood. Decide how much violence Spirited's
  cutscenes show, since it affects age ratings.

---

## Sources

- Godot docs, Playing videos: https://docs.godotengine.org/en/4.8/tutorials/animation/playing_videos.html
- Kling, anime image to video: https://kling.ai/explore/anime_image_to_video_kling_ai
- Picsart, how to make AI fight videos: https://picsart.com/blog/how-to-make-ai-fight-videos/
- aiimagetovideo.pro, anime fight scenes tutorial: https://aiimagetovideo.pro/blog/anime-with-best-fight-scenes/
- Dreamina, anime fight guide: https://dreamina.capcut.com/resource/anime-fight
- Dreamina, AI tools for anime videos: https://dreamina.capcut.com/ai-video/ai-anime-video-tools-style-motion-story
- Higgsfield, Seedance 2.0: https://higgsfield.ai/blog/generating-with-seedance-2-0
- Higgsfield, consistent characters: https://higgsfield.ai/blog/best-ai-video-consistent-characters
- Higgsfield, AI animated short film: https://higgsfield.ai/blog/ai-animated-short-film-2026
- GDC Vault, GuiltyGearXrd's Art Style: https://gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The
- Motomura handout: https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf
- Famitsu, Xrd art direction: https://www.famitsu.com/news/201508/27087024.html
- Flexible Toon Shader: https://www.godotengine.org/asset-library/asset/1900
- Complete Cel Shader for Godot 4: https://godotshaders.com/shader/complete-cel-shader-for-godot-4/
- Smear frames: https://Www.Wikipedia.org/wiki/Smear_frame
- Impact frames: https://knowyourmeme.com/memes/cultures/impact-frames
- US Copyright Office, AI report Part 2: https://www.copyright.gov/newsnet/2025/1060.html
- Library of Congress blog on Part 2: https://blogs.loc.gov/copyright/2025/02/inside-the-copyright-offices-report-copyright-and-artificial-intelligence-part-2-copyrightability/
- Higgsfield help center, ownership: https://higgsfield.ai/creator-hub/help-center/account-and-privacy/who-owns-my-generations-and-can-i-use-them-commercially
- MindStudio, Higgsfield terms backlash: https://mindstudio.ai/blog/higgsfield-terms-of-service-backlash
- Kling paid service terms: https://kling.ai/docs/payment-policy
- Midjourney commercial use: https://docs.midjourney.com/hc/en-us/articles/27870375276557-Using-Images-Commercially
- PC Gamer, Steam AI disclosure update: https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/
- Higgsfield model catalog, Character Sheet workflow and cost quotes: read through Kilo's Higgsfield connector on 2026-12-15 (no generation).
