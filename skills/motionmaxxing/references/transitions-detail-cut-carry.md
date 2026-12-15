# transitions-detail-cut-carry.md: anatomy, hard cuts, carried objects, containers

Detail file for `transitions.md` §1-§2 (T1-T5, T18, T19). Open with `muse.read` when the short rule in `transitions.md` is not enough: every measured number, example and ID behind the hard-cut / carried-object / effect-becomes-ground / container / grey-dip / ghost / word-replacement rules. `transitions.md` keeps the condensed catalogue and the rules (R1.1-R1.2, R2.1-R2.2, R3.1, R4.1, R5.1, R3.2.1-R3.2.6).

Conventions as in `transitions.md`: time as `s (f@30)`; positions normalised frame coordinates (x, y in 0-1); sizes % of H (height) or W (width); source fps differ, noted where it matters.

## 1. Anatomy of a cut

Seen across the sample, in order:

1. **A accelerates into the cut** (last 3-8 f): an exit with growing step size, a shrink with biggest step on the final frame, blur/smear ramping, or an action peak. Steps seen: 0.033, 0.022, 0.031, 0.014, 0.024, 0.031, 0.034, 0.051 (M959); lockup 1.0 -> 0.835 accelerating (M938); roll to -76 deg with 22 px smear (M944); card 17 -> 111 px/f (M920).
2. **The cut itself**: one frame, zero fade. 96% of moments have hard visibility switches (median ~20 cut-frames per moment), 25% of exits are hard steps (MEAS).
3. **B's first frame is already moving or already built**: a card sliding 105 px in frame 1 (M914), a modal at 1.42x already zooming out (M918), a word half-risen (M938), a hero mid-open (M933), a layout pre-built then moved (M940).
4. **Optional 0-3 empty frames** where the vector continues: 3 empty gradient frames after a whip (M916), 2-3 empty ground frames after a slide-out (M919), 1-frame empty text gap (M936).
5. **B's entrance continues A's vector**: the new word drifts up-left after the up-left whip (M916); smear that ends A is the smear that starts B (M925 -> M926).

**R1.1** WHEN you plan a cut -> DO author it as a pair: spec A's last 6 frames and B's first 6 frames together (object, position within ~0.02, scale, colour, blur, ground, velocity), then draw both -- *because* in every handoff in the sample something concrete is identical across the cut (all films).
**R1.2** WHEN a clip ends -> DO end on a peak (peak velocity, maximum compression, still-shrinking lockup, half-faded field) -- *because* the next clip inherits momentum; settled endings exist only in M946 (3.66 s living hold) and M968 (0.67 s static lockup before its outro).

## 2. Catalogue (detail)

### T1. Hard cut on motion
- **What**: the cut lands mid-move at peak velocity, never on a settled frame.
- **Mechanics**: (a) A's exit accelerates and the cut lands on its fastest frame (button edge 0.37 -> -0.16 W in 5 f, M919; whip cut mid-smear at 65 px, M916; shrink step biggest on the last frame, cut at 1.53, M959; growth cut mid-acceleration 2.67x -> peak 1.23 s, M948; scan fade 0.73/0.50/0.30/0.13 then cut 2.07, M954; stacks scaled 2x cut at 2.53, M941; arc circle 0.25 W with empty cream at right, cut 3.04, M958). (b) B opens in motion (M914 card 862 -> 757 px in frame 1, 53% by frame 2, 72% by frame 4; M918 1.42x -> 1.07x fast ease-out; M913 camera already at 3.3x and sliding). (c) If B is an empty or one-frame field, let it arrive built, then move it: layout visible at full size, overlay clearing in ~0.36 s, panel dropping 0.09 H decelerating (M940 trace panel after the 1.28 hard cut).
- **Use when**: any scene boundary by default; the sample has no crossfades between scenes.
- **Eye carried by**: velocity and direction across the cut.
- **Evidence**: M914, M916, M918, M919, M941, M944, M948, M954, M958, M959, M940, M953 (cursors jump to new positions rather than interpolate).

### T2. Carried-object match cut
- **What**: the same object (or same layout) sits at the same screen position and pose on both sides.
- **Mechanics**: match position within ~0.02, scale, colour and the velocity vector; start B mid-motion. Examples with numbers: a dot at (0.28, 0.50) -> (0.27, 0.50), the seed of the next product shape (M962 -> M963); a token module/badge at x 0.32, ticker x 0.40, subtitle y 0.58 becomes the app header (M921 -> M922); an empty #0B0B0B card with a 1 px #292929 border -> the same card with a 1.5 px #262627 border (M914 -> M913); a gray caret 0.008-0.01 W x 0.25 H at x 0.50, y 0.38-0.63 -> the typed-prompt scene (M948 -> M949); a badge lattice, cols x 0.18/0.39/0.62/0.83, rows y 0.12/0.50/0.88, headline ink x 0.36-0.64 at y 0.47-0.53 (M934 -> M935); panel right edge x 0.20, y 0.16-0.85, 8 toggles, avatar columns x 0.84/0.96 (M933 -> M934); a card at (0.33, 0.15), 0.37 x 0.76 over a 4 px blurred prompt with the cursor parked at (0.24, 0.64) (M942 -> M943); a card at (0.17, 0.43) still easing up -> (0.17, 0.42) still drifting (M939 -> M940); badge/connector/motif columns at the same x stops (M945 -> M946); a lockup at the same centre (M973 -> M974); one headline at 0.74 W, 0.11 H over a swapped backdrop (M918 -> M919); a title off-centre at x 0.47 with the same washes and a moving icon (M947 -> M948); a one-frame word card at centre (0.46, 0.53) -> same word opening the next scene (M957 -> M958); the last terminal frame held for exactly 1 f, then black (M958 -> M959); the same smeared six-photo orbit with 35 px tangential smear (M925 -> M926); a five-dot loader ring at (0.65, 0.50) (M926 -> M927); the typed value and data string carried through four clips (M921-M924).
- **Use when**: you want two clips to read as one take; every film in the sample does this at most boundaries.
- **Eye carried by**: the object that does not change.
- **Evidence**: above.

**R2.1** WHEN a film has several moments -> DO choose, for each boundary, one carried object (caret, dot, card, headline, cursor position, ground colour, text string) and record it in a handoff table -- *because* a film of 15 different looks still reads as one piece (M947-M959, M913-M920).
**R2.2** WHEN the recurring character exists -> DO let it dock into a UI slot each time and change scale up to 6x between moments (disc: 0.25 W -> 0.22 W -> 0.036 W -> 0.10 W -> 0.04 W) -- *because* the viewer follows one object (M942, M943, M944).

### T3. The effect becomes the next scene
- **What**: the thing that finishes A is the ground or surface of B.
- **Mechanics**:
  - *Burst -> ground*: a navy burst grows 0.37 -> 0.81 W with blur 3 -> 25 px over 5 f (3.93-4.07 s) and a lavender glow radius 0.26 -> 0.47; next clip frame 0 is the burst as a black band with lavender page strips at y 0-0.18 and 0.82-1.0, cropped copy from the previous scene still at the top left, the disc carried across at 12% opacity; band expands to full frame by 0.30-0.33 s, strips slide away (M943 -> M944).
  - *Wave -> wipe*: the brand shape's own white stair-edged wave starts at x 0.73 at 1.80 s and floods left while the world jerks left by -0.04, -0.10, -0.29, -0.41, -0.63, -0.86 W (per-frame jumps up to 0.22 W, one repeated frame), full white at 2.23 s, then the logo pixel-resolves (M946; see T9).
  - *Growing bead -> full-frame disk*: a 0.04 W bead runs the rim of the device, grows x1.5-2.2 per 0.05 s (0.07 W at 4.00, 0.11, 0.24, 0.37 at 4.12) then at 4.13 hands off to a white disk 0.58 W, 1.01 W at 4.20, pure white by 4.23 (17x total); the new scene's first element is the old action's carrier (M922).
  - *Centre dot -> next surface*: a centre disc 0.01 W -> 0.23 (1.00) -> 0.47 (1.25) -> 0.68 -> 0.90 (1.42) -> fills the frame by 1.58 as a rounded rect relaxing from a circle, the content on a separate scale track (M935); a dot -> 0.33 H disc by a hard step then +11% ease-out (M962); a dot -> 0.15 W QR in 0.30 s (M954).
  - *Dark band over the button*: a far-track dark band sweeps down with a 25 px blurred edge, only a 13% dark strip is left on a pale frame at 1.83, the cut at 1.85 sits inside it (M924).
  - *Shapes -> wash -> brand*: feathered teal haze rises from the bottom (feather 0.28 H, 0.4 s), content swells 1.07 -> 1.20x, objects fade bottom-first, at the peak frame everything gives way to a pale gradient (never a solid colour) (M938).
- **Use when**: A's last action has a visible product (a click, a burst, a wipe, a growing mark) and B is a different ground or act.
- **Eye carried by**: the effect's own growth and direction.
- **Evidence**: M922, M924, M935, M938, M943, M944, M946, M954, M962.

**R3.1** WHEN the ground must change -> DO make the effect of A's last action (a burst, a growing disk, a travelling band, a feathered wash) fill the frame and become B's ground -- *because* the change has a cause and a direction; never a white flash (M922, M924, M943, M938).

### T4. Container replacement
- **What**: the old container (bar, card, pill) contracts and a new container takes its place at full size; or a one-frame placeholder holds the slot.
- **Mechanics**: old container eases in and contracts ~9% (0.70 -> 0.64 W, 0.13 -> 0.12 H, biggest step on the last frame, pointer riding the shrinking button); hard replacement: bar and pointer gone, new card 0.83 x 0.85 at x 0.09, y 0.08 appears at full size with a faint 0.02 W halo; ground shifts one step darker (#ECEBE3 -> #C4C2B1) (M969). A ONE-frame placeholder card or capsule (0.30 W x 0.06 H, radius 16 px, #EEEEEE with 1 px #727672 rim at x 0.35-0.65, y 0.74-0.80) steps in on the last frame while phrases slide out, and the next scene's content fills it (M966). A one-frame lone empty rounded card as B's first frame, carrying border and surface colour (M914 -> M913); after the lockup softens (1.5 -> 6 px blur), a one-frame step at 4.27 s to a new blurred mint panel 0.34 W x 0.20 H, 45 px radius that opens the next shot (M926); an empty near-white UI frame with the same panel position as B's first frame (M941 -> M942).
- **Use when**: A ends on an input or a list and the result is the next container; also when the next scene's content is not yet known to the viewer.
- **Eye carried by**: the container outline and position.
- **Evidence**: M969, M966, M914, M913, M926, M941, M942, M958 (badges replaced by a dumbbell in 1 f at 1.90, then 5 f recolour).

**R4.1** WHEN the next scene is a result in a box -> DO contract A's container ~9% on `M.ease.gentleIn`, then replace it outright at full size with a faint halo and a one-step ground shift; use a 1-f empty capsule/card as a placeholder if B needs a beat to arrive -- *because* the cut is the proof of the click and no frame is spent on a loading state (M969, M966).

### T5. Grey/flat dip hiding a theme flip
- **What**: a 4-frame contrast dip masks a light -> dark flip plus a magnification.
- **Mechanics** (24 fps source): contrast washes 30% (1.21 s) -> 65% (1.25) -> ONE flat #7D7D7D frame (1.29) -> dark macro under a grey veil (1.33) -> clear by 1.42. Across the dip the same object is magnified ~1.5x (rail height 0.14 H -> 0.21 H, labels 0.05 H -> 0.07 H) and inverted to dark; the action carries over (the selection pill that was sliding right continues onto its target, left edge 0.32 -> 0.38 -> 0.45 -> 0.56, decelerating, peak 0.04 W/f, rim smear, no overshoot).
- **Use when**: the film changes mode (human UI -> AI part) and a light-to-dark and scale jump would otherwise show.
- **Eye carried by**: the continuing pill/slide and the same object at 1.5x.
- **Evidence**: M916. Similar but harder steps: light plateaus of 0.3-0.4 s with 1-f gaps (white 3.90-4.20, teal 4.23-4.53, cyan 4.57-4.97, white 5.00) for a state change inside a scene (M944).

**R5.1** WHEN a theme flip would be visible -> DO hide it in a 4-frame flat grey dip, not a black cut, and carry the object's motion across (M916); for a state change within a scene use hard plateaus of 0.3-0.4 s with a 1-f gap, never cross-fade (M944).

### T18. One-frame double exposure and carry-over ghosts
- **What**: 1-3 frames where A and B coexist, or a one-frame word/card carries across.
- **Mechanics**: exactly one frame at 50% double exposure (both buttons grey, cursor in the old spot) before a hard close-up (M943 2.73 s); a 2-f ghost of the previous headline with blurred 4-5 px thumbnails shifted 30-60 px outward on frame 1, then the hard cut (M942 0.00-0.07 s); a 2-f ghost of the old word behind the new hero (0.18 W grey), fragments over the new letters for 2-4 f (M947); a 2-f drafting diagram at frame 0 as a "receipt" before the first hard cut (M962); one frame of A (tilted order panel, headline at x 0.63-0.86) then black (M959 0.00-0.03 s); a one-frame word card, 0.10 H coral on cream at centre (0.46, 0.53) with 3 px blur (M957 4.27-4.30 s) that opens the next scene.
- **Use when**: you want the cut felt but not seen; a handoff needs one more frame of identity.
- **Eye carried by**: the surviving ghost.
- **Evidence**: M943, M942, M947, M962, M959, M957.

### T19. Hard replacement of a word or line
- **What**: text is replaced without a transition.
- **Mechanics**: drop leading words in single frames (0.84 s, 0.88) without re-centring, add new words at 0.92, 1.08, 1.24 (backspace-and-retype) (M914); phrase 1 -> phrase 2 hard cut at 1.67 (M920); the line leans out (7 -> 14 px/f in the last 2 f) then a hard replace (M921); a phrase winds up (0 -> 95 px, scaleX 1 -> 0.923, steps 13.7, 23.5, 35.3, 45.1, 58.8, 73.5, 95.2 px per frame, 24 px smear at f50) and is replaced at f51 (1.70 s), with 1-f empty gap at most (M929, M936); words vanish in hard steps 2 f apart (M964); exit words 1 f apart (3-4 f each) overlapping the next entrance ~2 f (M938); per-glyph flip with old glyph squashing to a hairline and the new growing from a baseline hairline (2-2.4 f per slot at 60 fps), fixed left anchor (M973); service/name swaps with logo and name on the same frame, 0.36 s apart, only the pill width easing 2-3 f (M955); a one-frame identity switch (scramble +-12 deg -> 39 deg, hard switch to exactly six glyphs; muddy node -> red over 5 f after a 1-f step) (M947, M958).
- **Use when**: a statement is replaced by the next; a name changes; rows tick through variants.
- **Eye carried by**: the fixed anchor (left edge, centre, carrier dot).
- **Evidence**: M914, M920, M921, M929, M936, M938, M947, M955, M958, M964, M973.
