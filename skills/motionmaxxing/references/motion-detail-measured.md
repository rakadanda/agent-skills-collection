# motion-detail-measured.md: measured evidence behind motion.md §1

Detail file for `motion.md`. Open with `muse.read` when you need the full MEAS tables, distributions, single-film (M-ID) examples, or the slop-tells table behind a rule in `motion.md` §1. This file holds §1 in full, rules in their original wording alongside the tables; `motion.md` keeps §1 in short form.

## 1. The measured defaults

### 1.1 Duration by property (MEAS, distinct moves, frames @30)

| Property | n | p10 / p25 / **median** / p75 / p90 | Travel (p25 / median / p75) |
|---|---|---|---|
| translate x | 1121 | 3 / 6 / **12** / 24 / 38 | 19 / 61 / 194 px (1.5 / 4.8 / 15% W) |
| translate y | 1023 | 3 / 6 / **12** / 22 / 33 | 15 / 61 / 179 px (2 / 8.5 / 25% H) |
| scale | 626 | 3 / 5 / **10** / 22 / 36 | 0.11 / 0.25 / 0.55 (delta) |
| rotation | 271 | 3 / 6 / **11** / 21 / 34 | 11 / 25 / 124 deg |
| opacity | 360 | 2 / 4 / **6** / 12 / 20 | 0.73 / 0.96 / 1.0 |
| blur | 391 | 3 / 4 / **7** / 10 / 14 | 2.5 / 5 / 10 px |
| size (w/h) | 175 | 2 / 4 / **8** / 16 / 23 | 15 / 56 / 228 px |

All moves pooled: median **10 f (0.33 s)**. Histogram of k: 2 f 8%, 3 f 5%, 4-5 f 13%, 6-8 f 18%, 9-12 f 15%, 13-18 f 14%, 19-30 f 15%, 31-60 f 10%, 61+ f 2%. So 13% are 2-3 f snaps and 12% run longer than 1 s.

**R1.1** WHEN you set a duration with no other information -> DO use translate/scale entries 12 f (0.40 s), opacity 6 f (0.20 s), blur 7 f (0.23 s), exits 13-14 f for translate and 10 f for scale; treat 6 f and 24 f as the p25 and p75 edges -- *because* these are the measured medians and any film built on 20-30 f ease-outs for everything is slower than the whole sample (MEAS).

### 1.2 Entry vs exit, and role (MEAS)

| Property | Entry median k (p25/75) | Exit median k (p25/75) |
|---|---|---|
| translate x | 12 (6/23) | 14 (7/27) |
| translate y | 12 (6/22) | 13 (7/24) |
| scale | 11 (6/22) | 10 (5/24) |
| rotation | 10 (5/25) | 10 (5/20) |
| opacity | 6 (4/12) | 7 (4/12) |
| blur | 8 (5/11) | 7 (4/9) |

| Role | Translate/scale entry | Translate/scale exit | Opacity entry/exit | Blur entry/exit | Share "snap" curves | Share ease-in | Overshoot share |
|---|---|---|---|---|---|---|---|
| hook | 12-14 f | 10-12 f | 6 / 6 | 7 / 9 | 17% | 23% | 12.3% |
| turn | 12-15 f | 14-16 f | 5 / 6 | 8 / 9 | 10% | 33% | 11.3% |
| proof | 12-14 f | 12-16 f | 7 / 7 | 9 / 6 | 11% | 27% | 5.7% |
| cta | **6 f** | 9-13 f | 4 / 6 | 6 / 6 | **39%** | 30% | 4.3% |

**R1.2** WHEN the beat is a CTA/sign-off -> DO halve the entry times (6 f), make 23% of moves snapSettle and 25% softLand, and keep overshoot out; the 6 f median is for supporting moves (stack, pills, copy), while a hero mark or button runs 18-30 f on snapSettle (close.md C1, C8) -- *because* the close is the most staccato part of a film (CTA median move 6 f vs 10-11 f elsewhere; MEAS).
**R1.3** WHEN the beat is a turn -> DO give it the longest exits (14-16 f) and lean on acceleration (33% ease-in), with up to 11% of moves carrying a late overshoot -- *because* turns are built on things being pulled away and replaced (MEAS).

### 1.3 Landing decelerates, leaving accelerates (MEAS)

| Direction (x/y/scale/rot/blur toward or away from neutral) | Ease-out | Linear | In-out | Ease-in |
|---|---|---|---|---|
| Landing (ends closer to 0 / 1) | **58%** | 14% | 10% | 16% |
| Leaving (ends farther) | 35% | 17% | 11% | **37%** |
| Scale leaving | 33% | 15% | 9% | **42%** (49% of labelled scale exits) |
| Blur leaving | 3% | 19% | 15% | **63%** |
| Translate exits (labelled) | 26-29% | 14% | - | 47-48% |

Typical shapes, % of travel done at 10 / 25 / 50% of the time: snap 50/86/95, firm 26/60/85, soft 9/35/73, linear 9/24/50, S-curve 2/11/41, gentle accel 2/7/23, hard accel 0/2/8. Where ease-in sits: exits 45%, depart 29%, mid-move 24%, entries 16%, settles 14%, moves still going on the last frame 68%.

**R1.4** WHEN an element lands -> DO ease-out (softLand 12 f, glide 10 f, snapSettle 11 f for hero/CTA) -- *because* it reads as heavy and certain; 58% of landings do this (MEAS; M913, M914, M916, M919 land 60-72% of travel in the first 4 f).
**R1.5** WHEN an element leaves across the frame or into a cut -> DO accelerate (accelExit 13 f, crashOut 17 f, gentleIn 9 f) and end at peak speed; 23-29% of exits still ease-out or run linear (shrink-to-centre, blur-outs, things swept by a camera move) so do not make every exit ease-in -- *because* an accelerating exit is "thrown away" and clears the frame with no dead frames; peak speed sits at t~0.9 (MEAS; M920 card 17 -> 111 px/f = 6.5x, M919 button edge 0.37 -> -0.16 W in 5 f).

### 1.4 Opacity, blur, cuts versus fades (MEAS)

- Opacity: 6 f entry, 7 f exit (p25-75: 4-12 f). 23% of opacity tweens are 2-3 f (near-cuts), 44% 4-9 f, 33% >= 10 f. Shapes: linear 32%, softInOut 27%, glide 19%, gentleIn 10%.
- Blur: median travel 5 px (p25-75 2.5-10), 7-8 f. Blur-in lands ease-out 58% / blur-out accelerates 63%.
- Elements mostly arrive and leave by **moving**, not fading: 3,392 transform entries vs 584 opacity fades; exits 60% moves, 15% fades, 25% hard steps. Where an element simply appears or disappears: entry 57% hard 1-frame cut / 43% fade, exit 63% cut / 37% fade.
- 90% of moments use an opacity tween; 42% also use an opacity jump >= 0.5 in one frame; 96% use hard visibility switches (median 20 distinct cut-frames per moment: hook 27, turn 16, proof 22, cta 6).
- Slow colour/opacity ramps exist as a minority (>= 10 f is 33% of opacity moves): ground tint 0.5-0.7 s, grey -> black word 0.33-0.67 s, title alpha 0.8 s, last-phrase fade 10 f linear (M926, M941, M944, M920).

**R1.6** WHEN something enters -> DO make it move (offset, scale or blur decaying) and use opacity only as a 4-6 f helper (0.12-0.3 -> 1) -- *because* motion carries the arrival; a pure opacity fade is the AI default (MEAS; M919, M920).
**R1.7** WHEN a UI piece, row or word should read as a system event -> DO hard-cut it on (1 frame, no fade) -- *because* 16% of entries and 25% of exits in the sample are hard steps and a step reads as state, not animation (MEAS; M939, M940, M921).

### 1.5 Stagger and overlap (MEAS, 97 stagger groups in 25 moments)

| Interval between sibling onsets | 1 f | 2 f | 3 f | 4 f | 5 f | 6 f | 7-9 f | 10-14 f | 15-24 f |
|---|---|---|---|---|---|---|---|---|---|
| Share of all gaps | **56%** | 13% | 8% | 6% | 7% | 2% | 3% | 1% | 4% |

- Per-group median interval 3 f (p25-75: 1-5 f; p10-90: 1-8.6 f). By class: translate 2.2-2.5 f, scale 3, opacity 3, blur 4.8. By role: hook 3.0, turn 1.5, proof 2.2, **cta 8.0 (widest)**. Median group size 4 (p90 15).
- Metronomic (CV < 0.25) 45%, uneven 55%. Overlap: interval / move duration median **0.5** (p25-75 0.27-0.83): siblings overlap, each tail runs under the next entrance.
- What the 1-f gaps are: letters in a row, tiles in a cascade (13 tiles 1 f apart, M918), rows. Whole **words** run slower (2-5 f; 8-12 f when voice-led; see type.md).

**R1.8** WHEN repeated siblings (letters, tiles, rows, avatars) arrive -> DO space onsets 1-3 f apart with uneven gaps (e.g. 3,2,2,2,2,2) and run each move ~2x longer than the gap so tails overlap -- *because* a whole wave under ~0.6 s reads as one gesture; a uniform timer-delay reads as a loading list (MEAS; M933, M935, M918).
**R1.9** WHEN a CTA stack of elements arrives -> DO widen the gaps to ~8 f (0.27 s); CTA words in a blur-resolve still run back-to-back at 4 f each (type.md 3.4) -- *because* the sample's CTA groups are the only ones that slow down (MEAS, 5 groups).

### 1.6 Overshoot: rare, late, small (MEAS)

- 8.8% of moves (k >= 4) overshoot by > 3%: translate x 9%, y 12%, scale 9%, rotation 15%, opacity/blur ~1%. 37 of 50 moments contain at least one. Median overshoot = 19% of that move's own travel (p75 38%, p90 66%).
- Shape: **88% of overshoots > 5% peak after 35% of the duration (median t = 0.65-0.70)**: a slow lean past the mark and back over 15-24 f, not a fast spring. 5% have an anticipation dip first. Early-peak crashes (peak before 35%) are ~1% of moves.
- Where: entries 147, exits 91, depart 31, settle 26. Roles: hook 12.3%, turn 11.3%, proof 5.7%, cta 4.3%.
- Absolute sizes seen in single films are small: button 1.055 (M914), bullet +4.7% (M963), badge +4% (M973), pill 0.51 -> 0.58 W (+14% width) held 3 f then back (M957), card width 0.63 -> 1.06 -> 0.82 W once (M939), phone/rim none (M922).

**R1.10** WHEN you want a bounce -> DO use popOver (peak 1.08 at t=0.72, 15 f) as a small late lean, at most once per beat (hook/turn ~1 in 8 moves, proof/cta ~1 in 18); the one VISIBLE spring of the film is R1.11 -- *because* an overshoot on everything is the AI default; the sample puts it on under 9% and mostly late (MEAS; M914, M948, M973).
**R1.11** WHEN the payoff of a beat needs a physical reward (a card docks, a pill springs out) -> DO make it the film's ONE visible spring: snap to 0.9x of the target, spring to 1.0 over ~0.17 s with a small wobble, children on 2-f stagger with ~0.06 H overshoot (signature move; M948, M957, M939).

### 1.7 Drift and no dead frame (MEAS)

- **Drift moves** (k >= 20 f, flat velocity, linear within RMSE 0.01): 221 distinct in 35 of 50 moments. Median 26 f (0.87 s), translate ~2.5 px/f (median travel 69 px), scale ~1.16x. Slower background creeps seen in single films: 1.1-1.5 px/f (M920, M921 -88 px = 6.9% W over 67 f@60), 0.02 W per 2.9 s (dot grid, M914), 0.027 W/s (M923), 0.07 W/s (tile field, M964).
- **Motion on ~99% of frames (in short moments).** This was measured on **3-7 s moments** from a gallery of dense, prompt-card clips; it is context for how much a held frame should stay alive, **not a target for a whole film**. Human-made whole films are calmer: their mean frame-to-frame luma motion has a median of **6.8 (IQR 4.4-9.8)**, a bright-ground film such as a major hardware launch is still for about 55% of its length, and the user has picked the calm, legible film over the frantic one. `look.py` prints your film's number as a *question*, not a gate: above ~10, does the film breathe anywhere? Below ~3, does it exist? Median share of perceptually still frames 1.1%; median longest still run 1 f; p90 3 f. Overall 8.5% of frames in the sample are still (604 of 7,091), mostly short stepped-motion stills. Still runs >= 6 f in 20% of moments, >= 12 f in 10%, >= 24 f in 2% (one end-card hold, 110 f, M946). At the "noticeable" threshold (0.5 px/f) 28% of moments park for >= 6 f; CTAs park longest (median run 12 f, 50% of CTAs >= 12 f; hook 0.6% parked frames, turn 6.8%, proof 3.0%, cta 9.0%).
- Legit long holds are all payoffs: readable list 0.8 s (M939), shape pile 0.8-1.0 s (M938), static lockup 0.67 s (M968), headline 0.67 s with solid caret (M969), living mark 3.66 s with tip sway +-1% W (M946, a measured outlier: your end hold stays <= 1.4 s, gate G3), single number 0.47 s (M945).

**R1.12** WHEN a thing must hold for more than 3 f -> DO keep something alive on it (**no dead frame**): linear drift 1-3 px/f, 0.5-1% scale creep, a sweep, a caret, a counter tick, a sway, video, light moving on the ground -- *because* a locked frame reads as a slide. A **designed breath** (0.6-1.5 s, a reason you can state, immediately before a payoff or after a matched cut) is wanted and may be quiet, with one living thing on it; only the payoff the viewer must read may be perfectly still, and then for under ~1 s (hero figure up to 1.2 s; a resolved CTA lockup 0.6-1.4 s with something alive, close.md R2.6) (MEAS; M913, M916, M920, M946, M955).
**R1.13** WHEN a clip ends -> DO end mid-motion (accelerating exit, still-shrinking lockup, half-faded field) -- *because* the cut is the edit and the next frame inherits the speed (M913, M916, M920, M929, M931, M944; ends-at-rest only in M946).

### 1.8 Statistic vs signature move

| Topic | Default (MEAS) | Signature move | Use the signature when |
|---|---|---|---|
| Entry curve | softLand 15%, glide 14%; snapSettle only ~8% | 54-72% of travel in the first 4 f + 0.4-0.6 s tail (M913, M914, M916, M929) | the entry is the hero object or the first beat; one per scene |
| Exit curve | 37% of leaving moves accelerate | every exit accelerates off-frame (M919, M920) | the exit crosses the frame or ends on a cut |
| Overshoot | 8.8% of moves, late lean | none at all except one spring (M948) or only +4-5% pops | pick "none" for technical films, "one spring" for consumer films |
| Word stagger | 1-3 f median (letters, rows) | 6-7 f @60 = 3-4 f@30 inside a phrase, 10 f@60 before the stinger (M921) | whole-word headline builds (see type.md) |
| Camera | 18 f push/pull, median 1.46x | one-frame snap 0.56-0.77x + 0.3-0.6 s tail (M913, M914) | the camera reveals or reframes the product |
| Stills | motion on ~99% of frames in 3-7 s moments (not a whole-film target; human films: mean motion median 6.8, IQR 4.4-9.8) | 0.67-1.0 s payoff holds (M938, M968; M946's 3.66 s is an outlier, not a licence past the 1.4 s end-hold gate); a designed breath 0.6-1.5 s before a payoff | after the claim has landed; never in hooks; always one living thing on the frame |

---

## Slop tells for this topic

| An AI default would | Do instead |
|---|---|
| Use one ease (`power2.out`, 0.6 s) on every tween | Pick per role from the 12 eases: softLand 12 f, glide 10 f, cruise 6 f fades, accelExit 13 f exits; CTA moves 6 f |
| Fade every element in with opacity 0 -> 1 over 0.5 s | Move it: offset/scale/blur decaying over 12 f, opacity only as a 4-6 f helper; hard-cut 16% of entries |
| Ease-out everything including exits | Landing 58% out; leaving 37% in; scale and blur exits accelerate; exit across the frame ends at peak speed |
| Bounce every pop (back.out(1.7)) | Overshoot on < 9% of moves, late lean (popOver), once per film as a payoff spring; CTA/proof ~5% |
| Constant stagger (0.1 s for all) | 1-3 f uneven gaps overlapping at ~0.5 of the move; CTA 8 f |
| Grow a logo from scale 0 and fade | Start 1.4-5x and scale DOWN, with excess halving every 2 f; `snapSettle` 18-30 f |
| Smooth global zoom-in | One-frame snap 0.56-0.77x + 0.3-0.6 s tail; two-push pans; hard scale cut; constant-octave dive |
| Blur everything the same 20 px or smear on some beats and not others | One blur grammar per film: per-element smear on frame 1 of fast moves decaying over 3 f, OR crisp steps, OR render-time shutter blur (R4.8); backdrop blur capped ~11 px |
| Hold a settled frame for 1-2 s | No dead frame: one living thing (1-3 px/f drift, a creep, a sweep, moving light) on every hold; a designed breath of 0.6-1.5 s only before a payoff; only the payoff holds still, < 1 s |
| Drive every film toward "motion on 99% of frames" and constant energy | That figure is for 3-7 s moments; human whole films run a mean motion median 6.8 (IQR 4.4-9.8) and breathe; use the band as a question, not a dial |
| Start big on every logo, word and cursor in every film | Arrival decelerates from oversize, once; spend scale once and let the ending get smaller (R3.6b) |
| Press with ripple ring and glow | 2-6 f squeeze to 0.75, target reacts 0-1 f later, brightens, slower release; no ring |
| Mix 24, 30 and 12 fps motion in one beat | One clock per moment; on-twos quantised to even frames; drawn things at 12 fps on a smooth world |
| Move every part with its own tween | One camera group; cursor on its own layer; text never zoomed alone |
| Treat a whip as a fast ease | 8-f whip, peak speed at t 0.25, cut at peak, blur-matched both sides (or content changes inside it in a crisp film) |
