# motion-detail-eases.md: the 12 measured eases in full

Detail file for `motion.md` §2. Open with `muse.read` when picking an ease by shape/share/role or when you need every ID example in the pick table. `motion.md` keeps the condensed picker.

## 2. The 12 measured eases

Fitted to the median curves of clusters of real moves (RMSE over 21 points: 0.02 = identical, 0.06 = close). 89% of measured moves lie within 0.12 of one of these, 53% within 0.06; the eases are anchors on a continuum, interpolate in between. "Share" = distinct moves nearest this ease (n = 3,573).

| Runtime name | Shape: % done at 10 / 25 / 50 / 75% | Frames @30 (p25 / median / p75) | Share | What the humans used it for |
|---|---|---|---|---|
| `M.ease.cruise` | 10 / 25 / 50 / 75 (linear) | 6 / 9 / 16 | 18% | fades (32% of opacity moves), drift, camera creep, counters, ambient motion; every drift is linear |
| `M.ease.glide` | 16 / 39 / 69 / 91 (power 1.7, ~sine.out) | 7 / 10 / 18 | 14% | all-purpose medium x/y/scale/blur lands and some fades; entries and exits alike |
| `M.ease.softInOut` | 4 / 17 / 50 / 83 (S-curve) | 6 / 9 / 16 | 14% | opacity (27%), blur (21%), counters off a handle, ground/colour ramps; no entry/exit bias |
| `M.ease.softLand` | 30 / 59 / 85 / 95 (power ~3, expo k 3.4) | 6 / 12 / 21 | 9% | text rises, panels slide, scale-ins; 85% are entries; hook/proof workhorse |
| `M.ease.gentleIn` | 1 / 6 / 24 / 55 (power 2.07) | 6 / 9 / 17 | 9% | exits (44% of it), blur-out and fade-out starts, slow push-ins running into a cut |
| `M.ease.snapSettle` | 54 / 84 / 96 / 98 (fast snap + soft tail) | 6 / 11 / 29 | 6% | hero entries; **CTA 23% of moves**; hook 7%, proof 4%, turn 2%; 79% are entries |
| `M.ease.whip` | 23 / 52 / 83 / 97 (power 2.5) | 8 / 13 / 21 | 6% | big fast moves; true whips median 7-8 f; 78% of entry whips land with it |
| `M.ease.accelExit` | 0 / 3 / 16 / 47 (power 2.6) | 9 / 13 / 19 | 5% | the leaving curve: scale exits (44%), pans off-frame, peak speed t~0.9 |
| `M.ease.crashOut` | 0 / 0 / 6 / 32 (power 4) | 11 / 17 / 31 | 4% | camera pull-offs and exits that end in a hard cut at full speed; ends in an immediate stop |
| `M.ease.popOver` | 10 / 46 / 96 / 108 (peak **1.08 at t 0.72**) | 11 / 15 / 27 | 2% | the late lean past the mark: 168 source moves, 88% of overshoots; scale and translate entries |
| `M.ease.crashIn` | 91 / 118 / 110 / 103 (peak **1.18 at t 0.27**) | 9 / 10 / 27 | 1% | slams: ty/tx drops that touch the mark almost at once, pass it, relax back by t 0.9 |
| `M.ease.bounceHard` | 13 / 62 / 138 / 139 (peak **1.48 at t 0.62**) | 11 / 22 / 28 | <1% | the big overshoot (ty drops, scale pops, rotations); 1.5% of moves; use sparingly |

Share by role (nearest ease): CTA snapSettle 23% / softLand 25% / cruise 8%; hook glide 16% / cruise 17% / whip 8%; turn cruise 22% / softInOut 16% / gentleIn 11%; proof cruise 20% / softInOut 16% / glide 15%. By where: entries mostly glide 17%, cruise 15%, softLand 14%, softInOut 13%, snapSettle 9%, whip 9%; exits mostly cruise 18%, softInOut 17%, gentleIn 15%, accelExit 10%, crashOut 9%.

### 2.1 Pick the ease

| What is moving | Ease | Frames @30 | Notes (IDs) |
|---|---|---|---|
| UI card / panel / modal landing | `softLand` | 12 (6-21) | hero card in a close-up: `snapSettle` 11 f then a 0.4-0.6 s tail (M913 card 70% in 4 f; M916 card 62% in 4 f) |
| Card/panel inside a CTA | `snapSettle` | 6 | (CTA entries median 6 f) |
| Whole-word arrival | `softLand` | 12-15 | offset 0.03-0.07 H; hero first word `snapSettle` 10-18 f (M938 words ~15 f; M964 decays 0.6/f; M929 59% in 5 f, 91% by 16 f, tail to 36 f = `snapSettle` stretched) |
| Logo crash-in from 3.5-3.75x | `snapSettle` | 18-30 | 39% of the drop in frame 1, 86% by 6 f, 1.0 at 0.67 s (M929, M932); then `cruise` creep 1.0 -> 0.93 over 1+ s; use `crashIn` only if it should punch past the mark |
| Camera push (zoom in, pan toward) | `glide` / `cruise` | 10-22 | pushes are 48% ease-out, 31% in; slow creeps are linear |
| Camera punch / reveal snap | one-frame step, then `softLand` tail | 9-18 | ratio 0.56-0.77 in 1 f (M913, M914) |
| Camera pull / exit / pull-off | `accelExit` or `crashOut` | 13-17 | camera pulls are 62% ease-in (median 1.8x, 17 f) |
| Whip (entry half) | `whip` | 7-8 | peak speed t~0.25; blur-matched across a cut (see 6.4) |
| Whip (departing half) | `accelExit` | 6-10 | ends at peak speed on the cut (M916, M919, M931) |
| Drift / creep / ambient | `cruise` | 26+ | 1-3 px/f; 1.16x scale |
| Press down | `glide` | 2-6 | cursor 2 f; button 0.63-0.80 min (M914, M919, M956) |
| Release | `popOver` (or `softLand` for none) | 6-10 | +5% rebound (M914); none in M922, M931 |
| Fade in / out | `cruise` | 4-7 | `softInOut` for ground/colour ramps; `gentleIn` for fade-out starts |
| Blur-in (focus reveal) | `glide` / `softInOut` | 4-8 | 12 -> 0 px in 4 f (M919, M920) |
| Blur-out / defocus-out | `gentleIn` | 7 | 63% of leaving blurs accelerate |
| Counter / number roll | values stepped per frame, steps decaying; or `softInOut` for a number tied to a handle | 7-23 f | M936 (+8-9/step, 7 f), M954 (16 values, steps 0.75 -> 0.07), M923 (50 f ease-in-out) |
| Exit off-frame / shrink to cut | `accelExit` | 13 | scale exits 10 f |
| One-off physical reward | `popOver`, rarely `bounceHard` | 15 / 22 | once per film (R1.11) |
