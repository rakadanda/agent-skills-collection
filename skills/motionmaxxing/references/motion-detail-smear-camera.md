# motion-detail-smear-camera.md: smear/blur, camera, clocks and bodies in full

Detail file for `motion.md` §4, §5, §6 and §7. Open with `muse.read` when you need smear lengths/implementation, blur peaks, frame-clock implementation, the one-frame-snap table, pan/scroll numbers, whip MEAS, push/pull multiplier tables, or the full press/body numbers. `motion.md` keeps the rules in short form.

## 4. Smear and blur

Three grammars, chosen once per film (R4.1): per-element smear, crisp steps, or camera shutter blur (R4.8). All use blur as a **focus** tool (type resolves, backgrounds rack-focus); only the smear grammar adds per-element directional smear on fast moves, and only the shutter grammar blurs everything by its own speed.

**R4.1** WHEN you choose a film's blur language -> DO pick ONE and keep it: **smear** (directional blur along the travel axis on every fast move; consumer/AI-agent/premium, M916-M920, M926, M929, M931, M937), **crisp steps** (hard steps and cuts, no smear even at 165 px/f; technical, developer, indie, flat vector, M913, M914, M921, M934, M939, M962-M969), or **shutter blur** (R4.8: a real camera shutter applied at render time to a smooth film). In a crisp film change content during the move instead (panels exit with the pan, M934) -- *because* mixed grammars read as different authors. Never combine shutter blur with per-element smear (double blur) or with an on-twos stepped film (the blur would smear the held poses).

**R4.2 Directional smear (smear films).** WHEN an object makes a fast move -> DO apply a blur along the travel axis only, on the FIRST frame of the move (peak), decaying ~halving each frame over 2-4 f (kernel 20 -> 4 -> 2 -> 0 in 3 f; a thin 2 -> 0.7 -> 0.25 gaussian over 6 f), plus 1-3 low-alpha trail copies (0.22/0.12/0.06) peaking on frame +1 -- *because* the smear reads as speed from frame 1 and is gone before the object is read (M929, M919, M920).

| Situation | Smear length / blur | IDs |
|---|---|---|
| Word arrival | 8-30 px along the entry axis (10-20 px vertical for rising words, 24-30 px horizontal for slide-ins) | M917, M920, M929 |
| Card/panel move | 15-35 px | M926, M944, M942 |
| Cursor, mascot sweep | 8-25 px along travel | M919, M943 |
| Whip | grows 3 -> 65 px (blur 2 -> 5) during the last 3-5 f; 100-140 px on a whip-out | M916, M931, M919 |
| Pan jump / one-frame camera smear | up to ~500 px around a 140 px core for ONE frame | M928 |
| Drop/burst on a vertical move | 100 px vertical smear on one frame | M919 |

Batch data: 3-65 px in ordinary use, 100-140 px on whips. PRACTICE (extrapolation): set the length to ~0.5-1x of that frame's displacement and keep it under ~0.15 W.

**Implementation.** SVG `<filter><feGaussianBlur stdDeviation="sx sy"/></filter>`: `"20 0"` horizontal, `"0 20"` vertical, applied via `filter: url(#id)`; tween stdDeviation per frame. For a diagonal travel (M916 45 deg, M918 -30 deg) put the element in a wrapper rotated to the travel angle, blur along x, rotate the element back. For radial streaks (crash-in logos) stack 64-96 scaled low-alpha copies whose length halves each frame (M929, M932). One-sided smears (trail only behind the object) read better than a symmetric blur for cursors (M943).

**R4.3 Colour split.** WHEN a first word or a hero object arrives with smear -> DO add an RGB split (cyan -/+10 px, yellow +10/-5 px, blue) on the FIRST word only, peak 1-4 f, gone by <= 9 f; for a crash-in use a cyan/amber fringe of ~15 px decaying in ~5 f -- *because* the effect reads as speed and is spent where it matters (M929, M932, M927, M930).
**R4.4 Blur-focus reveal.** WHEN a status line, CTA word or label should appear without moving -> DO resolve it in place: blur 12 -> 0 px, opacity 0.1 -> 1, 4 f per word, words back-to-back (or 8 -> 6 -> 4 -> 1.5 -> 0 px with opacity 0.12/0.3/0.65/0.9/1) -- *because* it reads as inference/focus, nothing types (M919, M920).
**R4.5 Rack-focus backgrounds.** WHEN a UI sits behind a headline -> DO blur the UI, not the type: 0.7 -> 5.5 -> 10 -> 11 px over ~0.7 s (cap ~11 px) with 0.1 darkening while the headline stays crisp; for a defocused-but-readable backdrop hold ~4 px and let the cursor blur with it; pull focus back by animating blur 4 -> 0 over ~0.46 s, never by opacity -- *because* the proof stays visible and the type stays legible (M918, M942, M943).
**R4.6 Depth defocus.** WHEN a UI exits or recedes -> DO defocus by depth (top row 0.9 px, bars 3.2, labels 4 px) and leave the hero stat sharp; secondary panels sit at 7-15 px (M953, M956, M958).
**R4.7 Blur peaks to expect.** Entering card 6 px, disc dock 12, orb 15, button burst 25, roll 22, hero counter 12-17, whip 9, logo 18 -> 0 (M939-M946, M954, M958, M968).
**R4.8 Shutter blur (render-time).** WHEN the film is smooth (30 or 60 fps interpolation, camera moves, type that glides) and you want the look of a real lens -> DO render with `node scripts/render.mjs --shutter 180 --subframes 8` (add `--grain 0.03` for a little film grain): each output frame is the average of 8 sub-frames spread across a 180-degree shutter (half the frame interval), so every moving thing, including type and the camera, is blurred by its own speed and a still thing stays sharp -- *because* continuous, physically consistent blur is what separates a rendered camera from stacked tweens, and it costs no authored smear. Rules: this *is* the film's blur grammar (R4.1), so author no per-element smear and no radial streaks on top; fast cuts and whips need no extra blur; stepped, on-twos, glitch or crisp films must not use it; render time grows with the sub-frame count (use 4 for drafts, 8 for finals); keep grain at one level for the whole film (world.md finish). Check the result at real speed: type that must be read should be sharp within 3-4 f of landing.

---

## 5. Frame clocks

**R5.1** WHEN you start a film -> DO choose ONE clock per moment: (a) smooth 30 or 60 fps for brand morph/UI dive (M921-M924, M973, M974); (b) smooth 24-30 for camera/type with stepped reveals (M964-M966); (c) **on twos**: every pose holds 2 frames, every onset lands on an even frame (M947-M949, M967-M969, M945 pairs); (d) **12 fps drawn things on a 24 fps world** (hand-drawn loops, ring/fill/check poses) while the camera, type and cursor stay smooth (M933, M934); (e) 30 fps hard cuts on a constant interval (M962: every 10 f = 0.333 s) -- *because* mixed step rates read as a bug.
**R5.2 On-twos implementation.** Quantise time: `const f = Math.floor(frame/2)*2` and seek every timeline to `f/30`. Land all onsets and durations on even frames; the camera timeline gets the raw frame, the drawn layer's timeline gets the quantised one (two timelines, one `seek`). In a 24 fps comp 12 fps drawn poses are plain 2-f holds; in a 30 fps comp use 2-f holds (15 fps) or quantise t as `Math.floor(t*12)/12`. Stepped typing, glitch rectangles, radius steps and dial states are discrete states by design and are never tweened (M929 rectangles step every 2 f, M926 radius at five instants).
**R5.3 Stepped keyframes.** WHEN a thing must feel hand-posed -> DO reach each pose in 1 f and hold 1-2 f (a phone: 6 poses at 0.03/0.07/0.10/0.20/0.30/0.40 s; a camera: held steps at 1.70/1.80/1.87/1.90-1.97 s), and run the easing curve across the poses (M955, M957) -- *because* pose holds are what make the motion look drawn.
**R5.4 Real 60 fps morphs.** WHEN you want a liquid brand transform (flip, dive, rosette spin) -> DO use a true 60 fps clock with no holds on the morph (glyph squash 2-2.4 f per slot, icon spin to ~30 deg/f, dive x1.5-2 per 4 f@60) (M973, M974).
**R5.5 Held duplicate frames.** Real frame-accurate holds do appear inside smooth moves (a repeated frame in a camera jump, M940, M946 world jerk, M928 whip) -- one repeated frame in a fast move adds impact; use sparingly (1-2 per film).

---

## 6. Camera

### 6.1 One group, not many tweens

**R6.1** WHEN you simulate screen use -> DO put the entire UI (card, panels, chips, scrubber, video) in ONE camera group and move that single transform; dot grids/backgrounds stay screen-fixed; cursor, mascot and drag stack live on their own top layer outside the camera and scale with camera scale; screen-fixed headlines are not parented to it; text is never zoomed separately -- *because* one transform reads as a lens, many tweens read as animation (M913, M914, M917, M918, M919, M953, M958).
**R6.2** WHEN you reframe -> DO prove the scale with a fixed texture: a dot grid pitch doubling, the cursor growing, a hairline thickening -- *because* a 2x zoom must read as 2x and not 3x (M931, M914).

### 6.2 The one-frame snap and its tail

| Move | Numbers | IDs |
|---|---|---|
| Reveal snap | scale 2.50 -> 1.41 in 1 f (ratio 0.56), y -832 -> -226; then 0.56 s decelerating settle to 1.0; strongest frame of the moment | M913 |
| Reframe snap | 1.469 -> 1.137 in 1 f (ratio 0.77), fast ease-out to canonical by 0.32 s, regrow to ~1.13x over 0.36 s | M914 |
| Stepped zoom mid-typing | 1.0 -> 2.46x in ONE frame; peripherals step to 0.65-1 px blur and 0.4-0.5 opacity in the same frame | M923 |
| Push burst | 1.064 -> 1.299 over 2 f (-82 -> -389 px), decays to 1.368 by 0.4 s, 0.6 s hold with under 1 px creep | M913 |
| Hard scale cut | 0.037 W -> 0.136 W (3.7x) in one frame, background keeps its own scale | M964 |
| Hard scale cut + content jump | scale x0.42 and a multi-word tail appears in the SAME frame, then x3.86 | M949 |
| Discontinuous camera jump | button 0.04 W -> 0.27 W after an ease-in push, then pushes on to 0.31 W | M956 |
| 50% double-exposed frame, then 2.33x close-up | no zoom tween | M943 |

**R6.3** WHEN the camera should reveal or reframe -> DO one-frame snap (ratio 0.56-0.77) followed by a 0.3-0.6 s decelerating tail (`softLand`, 9-18 f); never one global ease-out zoom; sometimes fire the snap on a trigger (the last checklist tick releases the pull-back 0.40 s later, M913) -- *because* the jump has the punch of a cut, the tail lets the frame be read (M913, M914, M923).

### 6.3 Pans and parallax

**R6.4 Two pushes.** WHEN a pan crosses the scene -> DO build it as two pushes with different accelerations, never one ease: push 1 fast at frame 0 (x 1.09 -> 0.87 in 0.25 s, -> 0.78 at 0.79 s), slow drift 0.78 -> 0.74 to 1.08 s, push 2 accelerating to a peak 0.025 W/f at 1.54-1.63 s, settling by 2.08 s; or fast/slow/fast/slow zoom speeds that never hold (M918) -- *because* a single ease reads as a keyframe, two pushes read as an operator (M966, M918, M917 exponential decay tau 0.36 s).
**R6.5 Parallax.** WHEN layers pan -> DO run them on separate tracks at **2-2.4x** speed ratios (tiles > diagram > orb: diagram peaks 0.05-0.06 W/f vs orb 0.025), stagger the exits (text clipped at 1.54 s, grid at 1.92 s), and let some layers not scale at all (tile field keeps its own scale during a 3.7x cut; the unit label travels 4x less than the timer) -- *because* depth comes from speed difference (M966, M964, M957 stars ~0.07 H/f, M936).
**R6.6 One shared track.** WHEN you pan a wide timeline or list -> DO run every part (sidebar, ruler, blocks) on one track, peak ~126 px/f, ~2.9 frame widths, long tail, no zoom, clipped by a fixed left gutter of 0.03 W -- *because* a rigid track reads as camera, growing bars read as charts (M940).
**R6.7 Accelerating scroll.** WHEN a long log scrolls past as proof of volume -> DO accelerate from ~6 px/f to ~250 px/f (0.35 H per frame) over ~1.8 s, no blur, let the viewport run empty at the end, decelerate over 9 f onto one readable block and hold it 0.8 s (M939).
**R6.8 Slow-in, fast-middle, long-tail.** WHEN a card/panel carries the camera settle -> DO 27% of travel in the first 0.46 s, 42% in 3 f, the last 25% over a 0.7 s tail with scale 1 -> 0.6, no overshoot, leaving 0.20 W of the edge on screen (M933); for a lateral card swap 0.5 -> 0.19 -> 0.12 W with 84% by 4 f (M913).

### 6.4 Whips

MEAS (207 whip-sized moves, <= 14 f and >= 300 px or >= 0.25 scale, in 37 moments): median **8 f**, 68% decelerate (entry whips 79% ease-out), 24% accelerate (mostly exits), peak speed at t = 0.25; 159 are entries, 32 exits. Peak per-frame displacement ~13% W (M934: 12.9% W/f at its peak; 27% of travel over 10 f of ease-in, then 31% in 2 f and 49% in 4 f, then a 15-f tail).

**R6.9** WHEN the camera whips between regions -> DO give it 3-5 f of travel around the peak (entry: `whip`, 7-8 f; departing half: `accelExit`), with the cut landing at peak speed and the new content starting along the same vector -- *because* motion continues in the viewer's head across the cut (M934, M931, M916, M919).
**R6.10 Blur-matched.** WHEN the film uses smear -> DO ramp blur and smear on the last 3 f of the old view (text 8-20 px, ~100 px smear, up to 140 px), cut with a one-frame discontinuity into a view that is already blurred (button as a smeared pill, 2x scale swap) and resolve over ~8 f; in a crisp film do not blur, change the content during the whip (panel, logo and link lines exit with the pan) (M931, M937, M934).
**R6.11 Content in the whip.** WHEN a whip exits one thing and enters another -> DO have an anchor ride the pan (cursor, bead, card), size constant (a pan is not a zoom: badge size constant, M934) -- *because* the eye needs a carrier through a fast move (M922, M934).

### 6.5 Push and pull multipliers (MEAS)

| Group | n | Multiplier p25 / **median** / p75 / p90 | Duration median | Ease |
|---|---|---|---|---|
| all pushes | 256 | 1.19 / **1.46** / 2.0 / 4.0 | 10 f (p25-75 6-22) | 48% out, 31% in |
| all pulls | 280 | 1.15 / **1.32** / 1.72 / 3.7 | 13 f | 50% out, 31% in |
| camera-wrapper pushes | 21 | 1.17 / **1.63** / 2.0 / 4.3 | 18 f | 52% out, 24% in |
| camera-wrapper pulls | 21 | 1.15 / **1.82** / 3.3 / 4.4 | 17 f | **62% in**, 29% out |

By length: punch <= 6 f -> 1.26x median; short 7-18 f -> 1.39x; medium 19-45 f -> 1.52x; long drift 46+ f -> 2.4x (p75 5.6x). 84% of moments contain a >= 1.5x scale move; the largest per moment has median 4x (includes scale-ins from small).

**R6.12** WHEN you size a camera move -> DO read the multiplier off the duration: 1.25x for a 6-f punch, 1.4x for 12-18 f, 1.5x for 20-45 f, 2.4x only for slow drifts; for a reveal pull go 1.8x with an ease-in; the per-moment hero scale move is ~4x -- *because* these are the measured pairings (MEAS).

### 6.6 Dive zoom, constant octave rate

**R6.13** WHEN the camera dives from a brand into the product -> DO scale from frame 0 with no hold at a constant octave rate: 1, 1.02, 1.15, 1.46, 2.28, 4.52, 8.98, 14.67, 21.9 at 0/.067/.133/.2/.267/.333/.4/.467/.533 s, i.e. x1.5-2 per 2 f@30 (per 4 f@60), accelerating 0.4 s then decelerating to ~1.1 s; implement by interpolating log(scale) (`scale = exp(lerp(0, ln 21.9, e))`); translate toward a feature of the logo (the underscore) not the centre so it exits the frame edge; let that feature become a near-full-frame mass, fade it in place in 3 f, show 3 blank frames, then zoom a container OUT to rest (0.05/0.98 -> 0.25/0.78 over 0.62 s, stroke 10 -> 4 px) -- *because* the logo is felt to contain the product (M974). Use vector or oversampled sources; a 22x raster zoom softens.

### 6.7 Camera micro-drift

**R6.14** WHEN the camera appears to hold -> DO keep it moving at >= 0.003 H/f or ~1 px/f: grid drift 0.02 W per 2.9 s, scrubber 0.9 px/f, slow right drift 0.027 W/s, slow shrink 1.0 -> 0.82 per 0.6 s, badge growth 120 -> 208 px over 3 s (M934), title row -0.01 W per 0.44 s; where the camera must be still, move something else (M913, M914, M923, M934, M936, M964).
**R6.15** WHEN the camera ends a moment -> DO end it still accelerating with no settle (pan ends hard at 0.39 -> 0.31 W, M913; accelerating roll to -76 deg with 22 px smear, M944; accelerating card up to the last frame, M924).

---

## 7. Physical bodies, pulses and springs

**R7.1 Bodies.** WHEN several shapes leave or arrive as "physical" -> DO simulate each as its own body (own path, rotation, one small bounce 0.03 H, slight rotation overshoot -95 -> -90 deg), bring at least one in late (0.60 s) so the choreography is not uniform, settle the pile by 1.8-2.2 s and HOLD 0.8-1.0 s motionless as the weight beat, then bring the next idea; shapes pass behind words without covering ink -- *because* a group translation reads as a slide, individual bodies read as consequence (M938).
**R7.2 Pulses.** WHEN something is pressed -> DO an asymmetric press/release: fast squeeze (cursor 2 f to 0.71-0.9; button to 0.76-0.80 over 11-13 f@60 = 0.2 s), slower release (19 f@60 = 0.32 s, or a +5% rebound, 1.055), the target reacts 0-1 f after the cursor (button 0.63-0.80, arrow 0.75, avatar 0.77, card 0.97), the 391 raw pop-and-return pulses in MEAS run median 23 f total (0.77 s). Compression reference: arrow/avatar 71-77%, button 97% (close-up) to 63-80%, cursor close-up 88%, cursor body 0.81-0.92. Brightening of the target (#4C4DF5 -> #7FA7F5) beats a ripple ring. NEVER a ripple ring or white flash as the default (M914, M919, M922, M931, M953, M956, M959, M939-M946).
**R7.3 Springs.** WHEN you add overshoot -> DO keep leans to R1.10 and spend the visible spring once per film (R1.11). popOver for the lean, bounceHard (peak 1.48 at 0.62, 22 f) only for a ty drop or scale pop in a film that is otherwise ease-out (MEAS 1.5% of moves; M948, M957, M973).
**R7.4 Anticipation.** WHEN a move needs wind-up -> DO use a 3-f drift opposite to travel (+196 -> +234 px before sliding left), or a 0.1 s still before a press (hand stops 0.10 s, violet shadow grows 0.1 s before the burst) -- *because* wind-up makes the next move read as intended; only 5% of moves carry it, so use it on the key one (M929, M930, M943).
**R7.5 Stepped-then-smooth objects.** WHEN a hand-posed thing meets smooth motion -> DO keep it on its own clock (R5.1) and let a physical bit (tail, loop, ring) exit as new motion (M933, M934).
