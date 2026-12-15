# motion.md: how things move

Durations, curves, smear, clocks, camera and bodies for a launch/explainer film. See also: transitions.md, type.md, ui-demo.md, layout.md, director.md, world.md, slop.md, tools.md (`render.mjs --shutter`, `look.py`).

**Evidence.** MEAS = statistics over 50 moments, 4,288 distinct moves (hook 12, turn 8, proof 24, cta 6; siblings counted once; 3 tile-mosaic excluded). Moment IDs (M913...) = single-film observations. MEAS wins where they disagree; the anecdote is a **signature move** (rarely, one per film). Full tables: Detail Files below.

**Conventions.** Time as `s (f@30)`; 1 f = 0.033 s, 3 f = 0.10, 6 f = 0.20, 10 f = 0.33, 15 f = 0.50, 30 f = 1.0. Sizes: % of frame height H or width W; px are on the 1280x720 reference stage (multiply by 1.5 at 1920x1080). Eases are `M.ease.<name>`: plain t -> value functions (GSAP direct, `ease: M.ease.softLand`, `duration: frames/30`); runtime exports exactly crashIn, popOver, bounceHard, snapSettle, softLand, whip, glide, cruise, softInOut, gentleIn, accelExit, crashOut. Rules: **WHEN** -> **DO** -- *because* effect (IDs).

---

## 1. Measured defaults

Pooled median move **10 f (0.33 s)**. Medians @30: translate 12 f, scale 10, rotation 11, opacity 6, blur 7, size 8; 13% are 2-3 f snaps, 12% run > 1 s. Entry/exit medians close (translate 12/13-14, scale 11/10, opacity 6/7). CTA entries halve to 6 f; turns longest exits (14-16 f). Landings ease-out 58%; exits ease-in 37% (scale 42%, blur 63%), but 23-29% of exits still ease-out/linear -- do not ease-in every exit. Full tables: detail §1.1-1.4.

**R1.1** WHEN you set a duration with no other information -> DO use translate/scale 12 f (0.40 s), opacity 6 f (0.20 s), blur 7 f (0.23 s), exits 13-14 f translate / 10 f scale; treat 6 f and 24 f as p25/p75 edges -- *because* 20-30 f ease-outs for everything are slower than the whole sample (MEAS).
**R1.2** WHEN the beat is a CTA/sign-off -> DO halve entry times (6 f), make 23% of moves snapSettle and 25% softLand, keep overshoot out; hero mark/button runs 18-30 f on snapSettle (close.md C1, C8) -- *because* the close is the most staccato part of a film (MEAS).
**R1.3** WHEN the beat is a turn -> DO give it the longest exits (14-16 f) and lean on acceleration (33% ease-in), up to 11% late overshoot -- *because* turns are built on things being pulled away and replaced (MEAS).
**R1.4** WHEN an element lands -> DO ease-out (softLand 12 f, glide 10 f, snapSettle 11 f hero/CTA) -- *because* it reads as heavy and certain (MEAS; M913, M914, M916, M919 land 60-72% of travel in first 4 f).
**R1.5** WHEN an element leaves across the frame or into a cut -> DO accelerate (accelExit 13 f, crashOut 17 f, gentleIn 9 f) and end at peak speed (t~0.9) -- *because* it is "thrown away" and clears the frame with no dead frames (MEAS; M920 17 -> 111 px/f, M919 edge 0.37 -> -0.16 W in 5 f).
**R1.6** WHEN something enters -> DO make it move (offset/scale/blur decaying) and use opacity only as a 4-6 f helper (0.12-0.3 -> 1) -- *because* motion carries arrival; a pure opacity fade is the AI default (MEAS; M919, M920). Elements mostly move, not fade: 3,392 transform entries vs 584 fades; exits 60% moves / 15% fades / 25% hard steps.
**R1.7** WHEN a UI piece, row or word should read as a system event -> DO hard-cut it on (1 frame, no fade) -- *because* a step reads as state, not animation (MEAS; M939, M940, M921).

**Stagger.** 56% of gaps are 1 f; group median 3 f; CTA widest at 8 f; overlap ratio median 0.5. Words run 2-5 f (voice-led 8-12 f, type.md). Full table: detail §1.5.
**R1.8** WHEN repeated siblings arrive -> DO space onsets 1-3 f apart, uneven (e.g. 3,2,2,2,2,2), each move ~2x the gap -- *because* a wave under ~0.6 s reads as one gesture; a uniform timer reads as a loading list (MEAS; M933, M935, M918).
**R1.9** WHEN a CTA stack arrives -> DO widen gaps to ~8 f (0.27 s); CTA words in a blur-resolve still run back-to-back at 4 f each (type.md 3.4) -- *because* CTA groups are the only ones that slow down (MEAS).

**Overshoot.** Only 8.8% of moves overshoot > 3%; median 19% of travel. 88% of overshoots > 5% peak after 35% of duration (median t 0.65-0.70) -- a slow lean over 15-24 f, not a spring. By role: hook 12.3%, turn 11.3%, proof 5.7%, cta 4.3%.
**R1.10** WHEN you want a bounce -> DO use popOver (peak 1.08 at t=0.72, 15 f) as a small late lean, at most once per beat (hook/turn ~1 in 8 moves, proof/cta ~1 in 18) -- *because* overshoot on everything is the AI default (MEAS; M914, M948, M973).
**R1.11** WHEN a payoff needs a physical reward (card docks, pill springs) -> DO make it the film's ONE visible spring: snap to 0.9x, spring to 1.0 over ~0.17 s with small wobble, children on 2-f stagger, ~0.06 H overshoot (M948, M957, M939).

**Drift / no dead frame.** Drift: median 26 f, ~2.5 px/f. Motion on ~99% of frames was measured on **3-7 s dense moments only -- not a whole-film target**; human whole films run median luma motion 6.8 (IQR 4.4-9.8). `look.py` prints your number as a *question*, not a gate (above ~10: does it breathe? below ~3: does it exist?). Stats/holds: detail §1.7.
**R1.12** WHEN a thing holds > 3 f -> DO keep something alive (**no dead frame**): drift 1-3 px/f, scale creep, sweep, caret, sway, moving light -- *because* a locked frame reads as a slide. A **designed breath** (0.6-1.5 s, stated reason, before a payoff) may be quiet with one living thing; only a must-read payoff may be still, < ~1 s (hero 1.2 s; CTA lockup 0.6-1.4 s alive, close.md R2.6) (MEAS; M913, M916, M920, M946, M955).
**R1.13** WHEN a clip ends -> DO end mid-motion (accelerating exit, still-shrinking lockup) -- *because* the cut is the edit and the next frame inherits the speed (M913, M916, M920, M929, M931, M944; ends-at-rest only M946).

Statistic vs signature (full table detail §1.8): defaults are softLand/glide entries, 37%-accelerating exits, < 9% late-lean overshoot, 18 f camera pushes (median 1.46x). Signatures (rare, one per film): 54-72% of travel in first 4 f + tail on the hero beat; every exit accelerating into a cut; no overshoot (technical) or one spring (consumer); one-frame camera snap 0.56-0.77x + tail; 0.67-1.0 s payoff holds, never in hooks (M946's 3.66 s hold is an outlier past the 1.4 s end gate).

---

## 2. The 12 measured eases (condensed picker)

Fitted to median curves (89% within 0.12 of one; anchors on a continuum). Full table -- shape %, frames, share, human use, share by role/where -- in `motion-detail-eases.md` §2. Note: `whip` all-moves median 13 f vs true entry whips 7-8 f (§6); use 7-8 f for an entry whip. Peaks: popOver 1.08 @0.72, crashIn 1.18 @0.27, bounceHard 1.48 @0.62 (all shapes in detail §2).

| What is moving | Ease | Frames @30 |
|---|---|---|
| Card/panel/modal landing | `softLand` (hero close-up: `snapSettle` + 0.4-0.6 s tail) | 12 (11) |
| Card/panel inside a CTA | `snapSettle` | 6 |
| Whole-word arrival | `softLand`; hero first word `snapSettle` | 12-15 (10-18) |
| Logo crash-in from 3.5-3.75x | `snapSettle`, then `cruise` creep to 0.93 | 18-30 |
| Camera push | `glide`/`cruise` | 10-22 |
| Camera punch/reveal snap | 1-f step, then `softLand` tail | 9-18 |
| Camera pull/exit | `accelExit`/`crashOut` | 13-17 |
| Whip entry / departing half | `whip` / `accelExit` | 7-8 / 6-10 |
| Drift/creep/ambient | `cruise` | 26+ |
| Press down / release | `glide` / `popOver` or `softLand` (none) | 2-6 / 6-10 |
| Fade in/out | `cruise` (`softInOut` ramps, `gentleIn` fade-outs) | 4-7 |
| Blur-in / blur-out | `glide`/`softInOut` / `gentleIn` | 4-8 / 7 |
| Counter roll | stepped per frame, steps decaying (or `softInOut` on a handle) | 7-23 |
| Exit off-frame / shrink to cut | `accelExit` | 13 (scale 10) |
| One-off physical reward | `popOver`, rarely `bounceHard` | 15 / 22 |

IDs per row: `motion-detail-eases.md` §2.1.

---

## 3. Entry and exit grammar

**Entries** spend **two or more decaying channels at once**, never opacity alone (MEAS order: transform 71% of entries, blur-in 8%, opacity-only 12%, hard cut 16%). Start states: words offset 0.03-0.07 H over 12-15 f (hero first word 0.10-0.24 H); cards rise 0.6 H / slide 0.14 W, 62-72% in first 4 f; scale oversize or 0.46-0.75x for identity objects; blur 3-6 px type, 12-18 px hero; colour tint -> ink 4-17 f; opacity 0.12-0.3 -> 1 over 4-6 f. Full channel table with IDs: `motion-detail-entry-exit.md` §3.1.
**R3.1** WHEN anything enters -> DO start the beat already in progress on frame 0 and cut onto it -- *because* frame 0 carries the previous clip's momentum (M933, M934, M938, M914, M918).
**R3.2** WHEN an item pops in whole -> DO give a 1-f reveal of its final form + small settle (3-10% over 7-14 f), not a morph -- *because* cut into ~90% then settle reads as engineered (M962, M964).
**R3.3** WHEN several entries share a beat -> DO give each a different offset size and ease tail -- *because* different decays read as separate bodies (M937, M938).

**Exits** (full table detail §3.2): accelerate off-frame 6-10 f staying sharp; shrink to centre ~0.3; clip wipe through glyphs 5 f; words out 1 f apart 3-4 f each overlapping next entrance ~2 f; dissolve to cells/strips (transitions.md); hard cut 1 f (25% of exits); single-object fade 10 f linear / 4-5 f stepped (one object only, never between scenes).
**R3.4** WHEN an element is removed -> DO exit by moving (60%) or one hard frame; words ~3-4 f (faster than entrances) -- *because* a fade leaves a ghost the eye must wait out (MEAS; M938).
**R3.5** WHEN a drawn highlight/stroke leaves -> DO exit with NEW motion (tail pushes out, curls smaller), not entry reversed -- *because* reversed motion reads as an undo (M933).

**Start oversized.** Per-object sizes/times (logo 3.5-3.75x, calm mark 1.86x, plate scaleX 1.46, cursor 1.5-5.1x about the TIP, camera on UI 1.4-4.39x): detail §3.3.
**R3.6** WHEN an identity object (logo, word, cursor, card, mark) enters -> DO start 1.4-5x and scale **down** to rest, never grow from zero, never fade up -- *because* "arrives from the camera" reads as authority without a bounce (M929, M932, M947, M959, M968).
**R3.6b** WHEN you apply R3.6 -> DO read it as *arrival* (decelerate in from oversize), not a recipe for a giant cropped word or a crashing logo at every end. Spend scale once per film, let the ending get smaller (director.md §6); a calm brand's logo may arrive at 1.1x with a long ease (close.md C4) -- *because* "start big" in every beat is a house style that says nothing.
**R3.7** WHEN R3.6 seems to fail -> DO allow growth from small only for: 1-f-apart cascades (M918), a growing object that IS the next scene (M922, M962), loader dot -> QR (M954), and identity objects starting >= ~0.30-0.60x (M967, M959, M945) -- *because* there the growth is the content.

---

## 4. Smear and blur

Three grammars, chosen once per film (R4.1). All use blur as a **focus** tool; only smear adds per-element directional smear on fast moves; only shutter blurs everything by its own speed. Lengths by situation, SVG implementation, blur peaks: `motion-detail-smear-camera.md` §4.

**R4.1** WHEN you choose a film's blur language -> DO pick ONE: **smear** (directional blur on every fast move; consumer/premium, M916-M920, M926, M929, M931, M937), **crisp steps** (no smear even at 165 px/f; technical/flat vector, M913, M914, M921, M934, M939, M962-M969), or **shutter blur** (R4.8, render-time). In a crisp film change content during the move (M934) -- *because* mixed grammars read as different authors. Never combine shutter + per-element smear, or shutter + on-twos (blur smears held poses).
**R4.2 Directional smear.** WHEN an object moves fast -> DO blur along the travel axis only, FIRST frame at peak, halving each frame over 2-4 f (20 -> 4 -> 2 -> 0 in 3 f), plus trail copies (0.22/0.12/0.06) at frame +1 -- *because* it reads as speed from frame 1, gone before the object is read (M929, M919, M920). Ordinary 3-65 px, whips 100-140 px; ~0.5-1x displacement, < ~0.15 W.
**R4.3 Colour split.** WHEN a first/hero word arrives with smear -> DO add RGB split (cyan -/+10 px etc.) on the FIRST word only, peak 1-4 f, gone <= 9 f (crash-in fringe ~15 px, ~5 f) (M929, M932, M927, M930).
**R4.4 Blur-focus reveal.** WHEN a status/CTA word appears without moving -> DO resolve in place: blur 12 -> 0 px, opacity 0.1 -> 1, 4 f per word back-to-back -- *because* it reads as focus, nothing types (M919, M920).
**R4.5 Rack-focus backgrounds.** WHEN a UI sits behind a headline -> DO blur the UI, not the type: 0.7 -> 11 px over ~0.7 s (cap ~11 px) + 0.1 darkening, headline crisp; refocus by blur 4 -> 0 over ~0.46 s, never opacity (M918, M942, M943).
**R4.6 Depth defocus.** WHEN a UI exits/recedes -> DO defocus by depth (rows 0.9 px, bars 3.2, labels 4 px; panels 7-15 px), hero stat sharp (M953, M956, M958).
**R4.7 Blur peaks.** Entering card 6 px, disc dock 12, orb 15, button burst 25, hero counter 12-17, logo 18 -> 0 (detail §4).
**R4.8 Shutter blur (render-time).** WHEN the film is smooth and you want a real lens -> DO render `node scripts/render.mjs --shutter 180 --subframes 8` (add `--grain 0.03`): each frame averages 8 sub-frames across a 180-degree shutter, so everything moving (type, camera) blurs by its own speed, still things stay sharp -- *because* physically consistent blur separates a rendered camera from stacked tweens at no authored-smear cost. Rules: this *is* the grammar (R4.1) -- no authored smear on top; never on stepped/on-twos/crisp films; 4 subframes drafts, 8 finals; one grain level (world.md); must-read type sharp within 3-4 f of landing.

---

## 5. Frame clocks

Choose ONE clock per moment (full R5.1-R5.5 in detail §5): (a) smooth 30/60 fps morph/dive; (b) smooth 24-30 with stepped reveals; (c) **on twos** (poses hold 2 f, onsets even; quantise `Math.floor(frame/2)*2`; discrete states never tweened); (d) **12 fps drawn things on a smooth world**; (e) 30 fps hard cuts on a constant interval. Hand-posed: 1 f to pose, hold 1-2 f (R5.3). Liquid morphs: true 60 fps, no holds (R5.4). One held duplicate frame max 1-2/film (R5.5) -- *because* mixed step rates read as a bug.

---

## 6. Camera

**R6.1** WHEN you simulate screen use -> DO put the whole UI in ONE camera group, single transform; backgrounds screen-fixed; cursor/mascot/drag on their own top layer scaling with camera; headlines not parented; text never zoomed alone -- *because* one transform reads as a lens, many tweens read as animation (M913, M914, M917-M919, M953, M958).
**R6.2** WHEN you reframe -> DO prove scale with a fixed texture (dot-grid pitch, cursor growth, hairline thickening) -- *because* a 2x zoom must read as 2x, not 3x (M931, M914).
**R6.3** WHEN the camera reveals/reframes -> DO one-frame snap (ratio 0.56-0.77) + 0.3-0.6 s decelerating `softLand` tail (9-18 f); never one global ease-out zoom; snap may fire on a trigger (M913 tick releases pull-back 0.40 s later) -- *because* the jump punches like a cut, the tail lets the frame be read (M913, M914, M923; numbers detail §6.2).
**R6.4 Two pushes.** WHEN a pan crosses the scene -> DO two pushes with different accelerations, never one ease (fast, drift, accelerating second push) -- *because* two pushes read as an operator, one ease reads as a keyframe (M966, M918, M917; numbers detail §6.3).
**R6.5 Parallax.** WHEN layers pan -> DO separate tracks at **2-2.4x** speed ratios, staggered exits, some layers not scaling at all -- *because* depth comes from speed difference (M966, M964, M957, M936).
**R6.6 One shared track.** WHEN you pan a wide timeline/list -> DO one track for all parts (~126 px/f peak, no zoom, gutter 0.03 W) -- *because* a rigid track reads as camera (M940).
**R6.7 Accelerating scroll.** WHEN a long log scrolls as proof -> DO accelerate ~6 -> ~250 px/f over ~1.8 s, no blur, decelerate 9 f onto one block, hold 0.8 s (M939).
**R6.8 Slow-in, fast-middle, long-tail.** WHEN a card/panel carries the settle -> DO slow-in, fast-middle (42% in 3 f), long tail, no overshoot, 0.20 W of edge left on screen (M933, M913; numbers detail §6.3).

**Whips.** MEAS (207 moves <= 14 f, >= 300 px or >= 0.25 scale): median 8 f, peak speed t = 0.25, entry whips 79% ease-out.
**R6.9** WHEN the camera whips between regions -> DO 3-5 f of travel around the peak (entry `whip` 7-8 f, departing `accelExit`), cut landing at peak speed, new content starting along the same vector -- *because* motion continues across the cut in the viewer's head (M934, M931, M916, M919).
**R6.10 Blur-matched.** WHEN the film uses smear -> DO ramp blur/smear on last 3 f of old view (~100-140 px), cut into an already-blurred view, resolve ~8 f; in a crisp film change content during the whip instead (M931, M937, M934).
**R6.11 Content in the whip.** WHEN a whip exits one thing and enters another -> DO have an anchor ride the pan (cursor/bead/card), size constant -- *because* the eye needs a carrier through a fast move (M922, M934).
**R6.12** WHEN you size a camera move -> DO read multiplier off duration: 1.25x 6-f punch, 1.4x 12-18 f, 1.5x 20-45 f, 2.4x slow drifts only; reveal pull 1.8x ease-in; per-moment hero scale move ~4x (MEAS; full tables detail §6.5).
**R6.13** WHEN the camera dives brand -> product -> DO scale from frame 0, no hold, constant octave rate (x1.5-2 per 2 f@30, log(scale); sequence detail §6.6), toward a logo feature so it exits the edge as a near-full-frame mass, then zoom a container OUT to rest -- *because* the logo is felt to contain the product (M974). Vector/oversampled only; 22x raster softens.
**R6.14** WHEN the camera appears to hold -> DO keep moving >= 0.003 H/f or ~1 px/f (grid drift, scrubber 0.9 px/f, slow shrink, badge growth); where camera must be still, move something else (M913, M914, M923, M934, M936, M964).
**R6.15** WHEN the camera ends a moment -> DO end still accelerating, no settle (M913 pan ends hard, M944 roll, M924 card).

---

## 7. Physical bodies, pulses and springs

**R7.1 Bodies.** WHEN several shapes arrive/leave as "physical" -> DO simulate each as its own body (own path/rotation, one 0.03 H bounce), one in late (0.60 s), settle by 1.8-2.2 s, HOLD 0.8-1.0 s as the weight beat; shapes pass behind words -- *because* individual bodies read as consequence, a group slide does not (M938).
**R7.2 Pulses.** WHEN something is pressed -> DO asymmetric press/release: fast squeeze (cursor 2 f to 0.71-0.9; button to 0.76-0.80 over ~0.2 s), slower release (~0.32 s or +5% rebound 1.055), target reacts 0-1 f later and **brightens** (#4C4DF5 -> #7FA7F5 beats a ripple ring). NEVER ripple ring/white flash by default (M914, M919, M922, M931, M953, M956, M959; full numbers, MEAS pulse median 23 f: detail §7).
**R7.3 Springs.** WHEN you add overshoot -> DO keep leans to R1.10, visible spring once per film (R1.11); `bounceHard` (peak 1.48 @0.62, 22 f) only for a ty drop/scale pop in an otherwise ease-out film (M948, M957, M973).
**R7.4 Anticipation.** WHEN a move needs wind-up -> DO a 3-f drift opposite travel, or 0.1 s still before a press; only 5% of moves carry it -- use on the key one (M929, M930, M943).
**R7.5 Stepped-then-smooth.** WHEN a hand-posed thing meets smooth motion -> DO keep its own clock (R5.1), physical bit exits as new motion (M933, M934).

---

## Detail Files

Open with `muse.read` only when the short rule is not enough. All in this folder.

- `motion-detail-measured.md` -- §1 evidence: all MEAS tables/distributions, statistic-vs-signature table, slop tells. Open when checking a number behind R1.1-R1.13.
- `motion-detail-eases.md` -- §2 full: 12 eases (shape/frames/share/use) + full pick table with IDs. Open when choosing between eases.
- `motion-detail-entry-exit.md` -- §3 full: entry/exit/start-oversize tables with M-IDs. Open when sizing an entry/exit (R3.1-R3.7).
- `motion-detail-smear-camera.md` -- §4-§7 full: smear/blur implementation, clocks R5.1-R5.5, camera/whip/push-pull/dive numbers, press/body numbers. Open for smear, clock, camera or press work beyond the short rules.
