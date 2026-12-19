---
name: voiceover-to-mp4
description: Turns the user's voiceover audio (and optional script) into a finished 1080p MP4 with a distinctive 2D/3D hybrid look, never stickman, never plain slideshow. Use this whenever the user uploads or mentions a voiceover, narration, audio file or script and wants a video, animation, explainer, documentary or YouTube video made from it, even if they only say "make the video", "animate this" or "make an mp4".
---

# Voiceover to MP4

Build a finished MP4 from the user's voiceover. The voiceover is the master clock: every visual, cut and caption is timed to it. The video must look hand-crafted and different from typical AI or stickman explainers.

## Hard rules

1. **No stickmen.** No stick figures, no plain circle-head characters, no white-background doodle explainers.
2. **No slideshow feel.** Never hold a static image. Every shot has camera motion or layered motion.
3. **No stock clip-art, no logos, no copyrighted characters, no real-person likenesses.**
4. **Voiceover is never altered.** Do not re-record, speed up or trim it unless the user asks. Video length = audio length.
5. **Output is a real MP4** (H.264 video, AAC audio, 1920x1080, 30 fps by default). If the user wants Shorts/Reels, use 1080x1920.
6. **Policy-safe by default.** No gore, no graphic violence, no sexual content, no hateful imagery. Do not depict children as characters in video prompts; use adult, animal, object or abstract characters instead. For war, crime or disaster topics, show maps, symbols, silhouettes, objects and aftermath-free scenes rather than injuries or bodies.

## Workflow

Follow these steps in order. Do not skip step 1.

### 1. Inspect the inputs
- Locate the voiceover file (mp3, wav, m4a). Get its exact duration.
- Check whether a script was provided. If not, transcribe the audio with word-level timestamps.
- If the audio cannot be read or no tool can render video in this session, say so plainly and tell the user what is missing. Do not claim an MP4 was made when it was not.

### 2. Break the audio into beats
- Split the transcript into beats of one idea each, about 3 to 7 seconds long.
- Mark each beat with start/end time (seconds), the line spoken, and its role: hook, setup, escalation, twist, payoff, outro.
- Mark 3 to 6 "emphasis words" per minute (big numbers, names, surprising claims). These get kinetic text.

### 3. Lock the look (style bible)
Before generating anything, write a short style bible and keep it fixed for the whole video:
- **Style preset** (see below; default is Paper Diorama unless the user picks another).
- **Palette**: 1 dark base, 1 light base, 2 accents, 1 glow color. Hex codes. Do not drift.
- **Lead character**: one recurring non-stickman mascot (see Character rules).
- **Type**: one bold display font for emphasis text, one clean font for captions.
- **Lighting**: one consistent light direction and mood.

Show the style bible to the user in 5 lines or fewer, then continue without waiting unless they ask for changes.

### 4. Plan shots
For every beat, write a shot card:
- Time range
- What the viewer sees (one sentence, concrete)
- Shot type (wide, medium, close, top-down, macro)
- Camera move (push-in, pull-back, orbit, parallax slide, tilt, whip pan)
- Transition into the next shot (see Transition vocabulary)
- Text on screen, if any

Variety rules:
- Change shot type at least every beat. Never repeat the same camera move twice in a row.
- At least one "wow" moment every 20 to 30 seconds: scale reveal, scene transform, world flip, object morphing into the next idea.
- Alternate between wide establishing shots and tight detail shots.
- Visual metaphor beats literal illustration. If the voice says "the economy collapsed", show a tower of coins losing its base, not a person looking sad.

### 5. Build the visuals
Pick the best available method in this order and tell the user which one you used:

1. **Code-rendered scenes** (most reliable and fully controllable): build layered scenes in Python, HTML canvas or Three.js and render frames; assemble with ffmpeg.
2. **AI-generated stills plus 2.5D motion**: generate each shot as a layered or single image, separate foreground/midground/background, and animate with parallax, depth and camera moves.
3. **AI video clips** (e.g. Veo-style generation): generate short clips per beat, then stitch. Keep the style bible text pasted into every prompt for consistency.

Mixing is encouraged: for example 3D-looking hero objects with 2D paper-cut backgrounds.

### 6. Edit and assemble
- Cut on the beat boundaries from step 2. Cuts land on spoken phrase starts, not mid-word.
- Add burned-in captions: max 2 lines, 5 to 7 words at a time, highlight the current word in the accent color.
- Add kinetic text for emphasis words only (scale pop, slide-in, glow). Never put full sentences as giant text.
- Add subtle sound design under the voice: soft whooshes on transitions, a low ambient bed, small impact hits on reveals. Keep it 18 to 25 dB below the voice. No copyrighted music.
- Add a light film-grain or vignette layer for cohesion.

### 7. Render and check
- Export MP4 (H.264, yuv420p, AAC 192k, faststart).
- Verify: duration matches the voiceover within 0.3 seconds, audio is present, no black frames, no text cut off at the edges, captions readable.
- If something fails the check, fix and re-render once before reporting.

### 8. Deliver
Give the MP4 file, plus a short note: style used, method used, total shots, and anything the user may want to change. Offer one tweak round (palette, mascot, pacing, caption style).

## Style presets

The user can name one. If they don't, use **Paper Diorama**.

### Paper Diorama (default, 2D + 3D feel)
Scenes look like handmade layered paper dioramas lit like a miniature stage. Flat illustrated shapes with soft cast shadows, stacked at different depths so the camera creates real parallax. Torn-paper edges, subtle texture, small glowing details (windows, lanterns, screens). Hero objects (a coin, a rocket, a planet) are rendered as simple 3D volumes sitting in the paper world. This mix of flat layers and real depth is the signature look.

### Neon Blueprint World (dark, glowing, 3D)
Dark navy void with glowing wireframe and holographic geometry: isometric cities, rotating 3D objects with neon edge lighting, floating data rings. Camera orbits and dollies through the scene. Good for tech, space, economics, science.

### Clay Planet (soft 3D)
Rounded matte clay-like 3D objects, pastel palette, soft studio lighting, shallow depth of field, tiny toy-sized worlds seen in tilt-shift. Warm and playful, still clearly not cartoon-stickman.

### Living Map (2D + depth, history and geography)
A tabletop map with raised terrain, animated borders, little 3D markers and moving arrows. The camera flies across it. Time is shown as light and color sweeping over the land. Good for history and geography.

## Character rules (non-stickman)

The lead character must be designed, not default:
- Distinct silhouette: rounded or geometric body with proportions that are not a line figure. Examples: a round-bodied explorer with oversized boots and a scarf, a small robot with mismatched eyes, a fox in a lab coat, an animated paper crane.
- At least 3 signature traits (accessory, color block, face shape) that stay constant.
- Real expressions: eyes, brows and mouth change with the emotion of the line.
- Acts as the viewer's guide: appears in about 40 to 60% of shots, often small in a big world to create scale.
- Supporting characters are objects or creatures as often as humans. Avoid crowds of identical figures.
- If the topic is serious or tragic, shift the character to a smaller or observer role, with calmer lighting.

## Transition vocabulary

Use a mix; never the same one three times in a row:
- Match-cut on shape (coin becomes sun, door becomes screen)
- Paper fold or page peel
- Camera push through an object into the next scene
- Zoom-out reveal that shows the scene was a tiny part of a bigger one
- Color wipe using the palette's glow color
- Whip pan with motion blur
- Scale shift (macro to cosmic)
- Light flash on an impact word

Avoid plain crossfades except for quiet, emotional beats.

## Pacing guide

- Hook (first 5 to 8 seconds): fastest cuts, strongest visual, most contrast. Show the most surprising image of the whole video.
- Middle: steady rhythm, a visual escalation every 20 to 30 seconds.
- Twist or key fact: slow down for 1 to 2 seconds, hold a clean frame, then hit with impact.
- Outro: wide pull-back to a calm, memorable final frame; leave 1 second of silence-friendly tail.

## Prompt template for any AI image or video generator

Use this structure for each shot and always include the style bible:

```
[Style preset + palette hex codes + lighting], [shot type], [camera move],
[main subject doing a concrete action], [foreground / midground / background layers],
[mood], [lens/depth of field], no text, no logos, no stickman, no stick figures,
no gore, no children
```

Keep text out of generated images; add all text in the edit stage so it stays sharp and editable.

## Quality checklist (run before delivering)

- [ ] No stickman or stick-figure look anywhere
- [ ] Style bible followed in every shot (palette, character, lighting)
- [ ] No shot is a static image; each has motion
- [ ] Cuts and emphasis text line up with the spoken words
- [ ] At least one wow moment per 30 seconds
- [ ] Captions readable on a phone
- [ ] Voice clear above music and effects
- [ ] Duration matches the voiceover
- [ ] Content is policy-safe

## If the user's request is vague

Make sensible choices and proceed. Only ask a question when something blocks the job, such as a missing audio file. Never ask more than one question at a time.
