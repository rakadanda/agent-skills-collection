# transitions-detail-wipe-blur.md: blur-matched cuts, wipes, masks, pixel dissolves, whips, occlusion

Detail file for `transitions.md` §2 (T6-T10, T13, T17). Open with `muse.read` when the short rule in `transitions.md` is not enough: every measured number, example and ID behind the blur-matched cut, the wipe that finishes in B, mask/clip-edge wipes, stair and pixel wipes, the whip with content changing inside it, and occlusion. `transitions.md` keeps the condensed catalogue and the rules (R6.1, R7.1, R8.1, R10.1, R3.2.1-R3.2.6).

Conventions as in `transitions.md`: time as `s (f@30)`; positions normalised frame coordinates (x, y in 0-1); sizes % of H (height) or W (width); source fps differ, noted where it matters.

### T6. Blur-matched cut
- **What**: the exit ends blurred and the entrance starts more blurred, so the cut disappears into defocus.
- **Mechanics**: (a) exit: scale shrinks slowly 1.0 -> 0.82 over 0.6 s then accelerates 0.74 -> 0.25 in 0.48 s, opacity 1 -> 0.42, blur 0.7 -> 18 px (0.84 -> 1.08 s) with an 8 px blurred copy at 0.4 opacity; (b) cut at 1.12 s into the zoomed state starting as an 80 px defocused pale smear; (c) a bottom -> top soft focus wipe, 4 f (lower line sharp at 1.20, upper at 1.28); no white frame (M937). (d) Whip version: last 3 f of A ramp text blur 8-20 px and a ~100 px horizontal smear; one-frame discontinuity into a view at ~2x already blurred (the button as a smeared pill); sharpens over ~8 f (M931 1.53 -> 1.80). (e) Heavy blur on both sides of a cut with a wipe crossing it (M930 -> M931). (f) First frame of a new word with 12 px smear continuing a whip vector (M916).
- **Use when**: the film's language includes blur (smear grammar). In a crisp film use T13 with content changing inside the whip, not blur.
- **Eye carried by**: blur level and direction; the viewer reads the cut as inertia.
- **Evidence**: M937, M931, M930, M916, M926, M944.

**R6.1** WHEN you cut between zoom levels with blur -> DO ramp the exit blur 3-8 f, start the entrance at >= the exit's blur (18 -> 80 px) and resolve over ~8 f (0.27 s), bottom-to-top or in place -- *because* equal-or-greater blur on the incoming side hides the discontinuity (M937, M931).

### T7. Wipe that starts in A and finishes in B
- **What**: a gradient or band begun at the end of A is completed in B's first frames, so the cut hides inside the wipe.
- **Mechanics**: A's last frames: a grey-to-white gradient sweeps down from the top edge (<10 px strip at 2.87 s, #F4F4F4 to y 0.10 and grey to y 0.21 by 3.07, max ~0.43 H) while the card sits at the same position; B's frames 0-2 hold a blurred remnant of exactly that (dark lower gradient from y 0.63, blurred sticker blobs cut by the bottom edge, same card bobbing down to y 0.76) and the white finishes wiping the dark away by 0.10 s (M930 -> M931). Variants: a dark band sweeping down over the hero with a 25 px blurred edge, the cut inside it (M924); a bottom-up wash (mask opaque .72 -> .07 over 0.28 s) then a hard cut to an empty field (M940 at 1.28); a teal band top -> bottom with 0.22 H falloff covering to y 0.58 at 3.67 s and the scene vanishing exactly as the next headline word lands (M927).
- **Feathered scene wipe in the next scene's ground**: feather 0.31-0.42 of the wiped axis, 0.56-0.6 s long (a short wash 0.28-0.32 s), painted in the NEXT scene's ground colour (#F1F7F9); under-wipe text stays sharp and static; the next hero starts 0.1-0.12 s before the wipe completes; rotate direction across the film (R -> L, B -> T, B -> T, R -> L); the wipe starts 0.1-0.2 s before the voice line ends (the wipe leads the voice by 0.16 s) (M939 chat -> diagram 3.12-3.68 s; diagram -> card 5.68-6.28 s; M940).
- **Use when**: both scenes are content-heavy (chat -> diagram, list -> trace) and a cut alone would be abrupt; use the plain hard cut (T1) when the incoming scene is empty or one frame of UI.
- **Eye carried by**: the edge of the wipe; the overlap with the incoming hero.
- **Evidence**: M930, M931, M924, M939, M940, M927.

**R7.1** WHEN two content-heavy scenes meet -> DO start the wipe in A (0.1-0.2 s before the voice ends), let it finish inside B's first 3 frames over a blurred remnant of A, and paint it in B's ground colour with a 0.31-0.42 feather -- *because* overlap kills dead time and the wipe reveals rather than erases (M930, M931, M939, M940).

### T8. Mask / clip-edge wipe through glyphs
- **What**: a clip edge or soft mask sweeps through text (or a logo) so lines erase and reveal mid-glyph; no crossfade.
- **Mechanics**:
  - *Erase*: clip-path inset-left 0 -> 100% across a line in 5 f, cutting mid-glyph (fractions 0.94/0.87/0.76/0.33/0.23/0), accelerating, while the line slides the same way and its carrier dot shifts 0.59 -> 0.51; the visible text shrinks to its last fragment (a trailing number), then nothing; the dot then eases to exact centre in 0.07-0.13 s and holds 0.17 s (M962).
  - *Two independent soft masks swap a question for a name*: erase front keep-right, x 0.44 at 2.34 s -> 0.52 (2.47) -> 0.57 -> 0.61 -> 0.63, gone at 2.60; reveal front unmasks the wordmark behind the dots with a 25-45 px mint leading edge, x 0.35 (2.24) -> 0.40 (2.47) -> 0.48 (2.54) -> 0.60 (2.67), peak ~60 px/f, done 2.74; the erase front leads the reveal front (a ~0.1 s empty breath); the wordmark is revealed in place (left edge creeps 0.35 -> 0.32) while the mark slides back across the text as its tail (M926).
  - *Centre-outward erase*: the first word erases from its right and the second from its left, fragments still visible over the next word's first letters for 2-4 f (M947).
  - *Soft L -> R wipe of a status line* 0.16 s followed by a green check drawn on 0.08 s (M919).
  - *Clip-edge reveal/collapse of a surface*: a window opens from a 0.10 W slit with top/bottom fixed and content cropped never stretched, jump +0.22 W in one frame (M944); a surface collapses around an orb while children stay full size and are cropped by the shrinking rounded mask over 10 f (M943).
- **Use when**: text or a label must be replaced in place, or an element is replaced by another that is its continuation.
- **Eye carried by**: the moving mask edge (mint 25-45 px leading edge in M926).
- **Evidence**: M962, M926, M947, M919, M944, M943.

**R8.1** WHEN a line is replaced by another thing -> DO sweep a clip edge through it (5 f, accelerating) or run two soft masks with the erase front ~0.1 s ahead of the reveal front, never crossfade -- *because* mid-glyph cuts feel physical and the gap is a breath (M962, M926).

### T9. Stair / block wipe in screen-grid steps
- **What**: a wipe whose front advances in whole screen-grid jumps, no interpolation.
- **Mechanics**: 80 px (0.06 W) jumps; 3 stacked brand-colour rects at 0.68/0.30/0.20 opacity (core ~0.8, bands ~0.44, ~0.2); glyphs inside the core white, in the bands grey, outside charcoal; the front travels right and up in discrete positions (core x -0.06-0.31, y 0.74-1.00 at 2.64 s -> x 0.38-0.56, y 0.63-0.84 at 2.72 -> x 0.69-0.75, y 0.53-0.69 at 2.80 -> two 80 px columns 2.84-2.96 -> gone 3.00); the new text reveals behind the front (the first word at 2.64, then +1 glyph/frame, whole by 2.92) (M937). The stair-edged white wave of a brand motif floods left with the world jerking left by accelerating offsets, one repeated frame (M946, offsets in T3).
- **Use when**: the film's world is a grid of tiles or a stepped brand shape; the wipe takes the grid as its unit.
- **Eye carried by**: the stepped front; the text revealed behind it.
- **Evidence**: M937, M946.

### T10. Pixel / mosaic dissolve with stepped coverage
- **What**: a field of real hard-edged cells dissolves or resolves; opacity is not used.
- **Mechanics**:
  - *Field -> logo (A to B)*: cell 0.025 -> 0.02 W; coverage 90% (0.00 s) -> 60% (0.08) -> 35% (0.13) -> 10% (0.21) -> 0 (0.33), opening bottom-up; the stripe band resolves from white/magenta residue by 0.42 (M965).
  - *Mosaic bridge*: a 12 x 12 hard-cell grid (cell 106.7 x 60 px) at peak for 2 f, retreating to the corners in 3 steps (85.3 x 48 at 1.07 s, 75.3 x 42 at 1.13, 64 x 36 at 1.20, none at 1.27), over blurred lavender blobs; the ground ramps near-white -> cool -> cream by 1.60 (M968).
  - *Number or logo resolve*: final value present from the first frame, resolves L -> R through 12-15 px squares and ASCII to real glyphs while scaling 96 -> 176 px, hold 0.47 s, dissolve from both outer digits toward the centre in 0.33 s (M945); a flame fills inside its silhouette with 2-3 px dots on a 6 px grid, dense dots, then solid rising from the base (0.6 s), the word with a solid front L -> R over ~13 f with paired frames (M946).
  - *Field -> object*: dots from the ground dissolve at ~50% fill, then drop out in place 25% -> 10% -> 2.5% -> 0 over 0.27 s (M927); 190 -> 120 -> 60 -> 15 random dots fading over 0.2 s (M963).
- **Use when**: the brand has a pixel/dot/ASCII texture (the cells carry brand colour); a logo or number needs a "digital" reveal.
- **Eye carried by**: the cell grid and the front.
- **Evidence**: M965, M968, M945, M946, M927, M963.

**R10.1** WHEN you dissolve a field -> DO use real cells 1.5-2.5% W with stepped coverage (90 -> 60 -> 35 -> 10 -> 0 over ~0.33 s, from the bottom, or a grid retreating to the corners in 3 steps over 0.27 s) -- *because* pixel occlusion reads as craft and opacity reads as default (M965, M968).

### T13. Whip pan with content changing during the whip
- **What**: a fast pan (median 8 f, peak ~13% W per frame, peak speed at t 0.25) in which the old content exits and the new content arrives inside the move.
- **Mechanics**: crisp-film version: world x 0 -> -1000 px over 0.79-2.00 s: 27% of travel in the first 10 f (ease-in), 31% in 2 f, 49% in the 4 f around the peak (12.9% W/f at 1.25-1.29), 24% over a final 15-f tail; no blur; panel gone 1.21, wordmark 1.38, link lines retract during the pan (right line to 0.09 W by 1.25, gone 1.29); badge size constant, so it is a pan not a zoom (M934). Smear-film version: pan accelerates 0.73-1.50 s with blur building, then whip: last 3 f blur and ~100 px smear, one-frame discontinuity (T6) (M931); whip up-left 2.42-2.75 with smear 3 -> 65 px, hard cut mid-whip at 2.79, 3 empty frames (M916); a form jumps ~260 px in one frame at 4.47 with 9 px blur and a duplicate frame, easing to rest by 4.64 while a screen-fixed headline lands (M958).
- **Use when**: moving between regions of one UI or between two UIs on the same ground.
- **Eye carried by**: a constant-size anchor (bead, cursor, card) or the continuing vector.
- **Evidence**: M934, M931, M916, M919, M922 (whip 2.47-2.80, peak 0.027 H/f + 0.024 W/f), M958.

### T17. Occlusion (a rising card covers the old content)
- **What**: a surface rises or slides over the previous content; nothing fades.
- **Mechanics**: card top edge y 0.96 (0.08 s) -> 0.58 (0.21) -> 0.41 (0.42) -> 0.36 (0.58) -> 0.35 (0.71): 62% of the 0.61 H travel in the first 0.13 s (peak 0.22 H/f), no overshoot; it hides a headline (gone by 0.38 s) and an object (gone by 0.63 s) bottom-up; a brand mark rides the card with a vertical smear 0.05 H at 0.13 s, gone 0.54 (M916). Related: new card inserted at the TOP as a blank tinted card, text popping in 2-4 f later, the stack shoved down in piecewise-linear jumps (first jump ~105 px in one frame, one 2-f hold, 0.02 W lateral drift) (M940); cards paint above a headline with right cards overlapping its last letters (M941); a black band expanding vertically y .02-1.0 in 0.20 s and page strips sliding up (M944).
- **Use when**: the new scene is "on top of" the old (a UI surface rising over a teaser); the old content can be hidden by position.
- **Eye carried by**: the surface edge.
- **Evidence**: M916, M940, M941, M944.
