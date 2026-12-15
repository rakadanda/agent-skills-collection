# transitions-detail-scale-ground.md: zoom-through, pull-back, scale cuts, ground flips, glitch, strobe

Detail file for `transitions.md` §2 (T11, T12, T14-T16, T20) and the full slop-tells table. Open with `muse.read` when the short rule in `transitions.md` is not enough: every measured number, example and ID behind the zoom-through dive, the pull-back reveal, the one-frame scale cut, act ground flips, localized glitch bridges, and strobe montages. `transitions.md` keeps the condensed catalogue, the decision table, the rules (R14.1, R15.1, R3.2.1-R3.2.6) and a short slop table.

Conventions as in `transitions.md`: time as `s (f@30)`; positions normalised frame coordinates (x, y in 0-1); sizes % of H (height) or W (width); source fps differ, noted where it matters.

### T11. Zoom-through / dive into a logo detail
- **What**: the camera scales into one detail of the logo until it becomes the next surface.
- **Mechanics**: scale 1 -> 21.9x in 0.533 s at a constant octave rate (see motion.md 6.6); translation follows the underscore, not the frame centre, so the logo's wordmark exits right (only its first letter at 0.40 s, gone 0.47) and the underscore's left end exits left after 0.40 s; the underscore becomes a white pill/mass (0.68 H tall at 0.73 s, 0.93 H at 1.08 s, full width, 11 px periwinkle band at the top); fade IN PLACE over 3 f (opacity 1/0.48/0.04/0), 3 blank frames (1.133-1.183 s), then a container zooms OUT from outside the frame (top/bottom 0.05/0.98 -> 0.16/0.88 -> 0.22/0.82 -> 0.25/0.78 over 0.62 s, stroke 10 -> 4 px), a 10 px outline band at the vanished pill's line (M974). Related: zoom onto a button to x4.39 before the click, then the zoomed group slides out left accelerating (button left edge 0.37 -> -0.16 W in 5 f, smear 20 -> 140 px) and 2-3 empty frames follow (M919).
- **Use when**: brand -> product ("the logo contains the product"), or a close-up zoom is the setup for a click.
- **Eye carried by**: the feature being dived into; the horizon line shared between pill and container.
- **Evidence**: M974, M919.

### T12. Pull-back reveal with snap
- **What**: the product is shown as one magnified fragment, then revealed by pulling back.
- **Mechanics**: a card at 3.3x (0.76 W x 0.44 H, text 36 px) shows a 3-step checklist; the editor fades up behind it over 0.48 s (2.52-3.00) while the pull-back starts slowly (3.31 -> 3.01 by 3.00 s); the last tick lands mid-pull (2.72); one-frame snap 3.12 -> 3.16 (scale 2.50 -> 1.41, ratio 0.56) and a 0.56 s decelerating settle to 1.0 at 3.72 (M913). Variants: grid pulled back in two surges, 2.5 -> 1.85 (0.28 s), near-stall (1.79 -> 1.73 over 0.28 s), -> 1.08 (0.32 s) -> 0.875, tiles popping 1 f apart as the pull reveals their cells (M937); a card expanding as a zoom-out, header content 1 -> 0.389 while the surface grows, width .63 -> 1.06 -> .82, children stepping in whole every 1-2 f (M939). The pull is released 0.40 s after completion so cause -> effect reads.
- **Use when**: "it was inside a real product" is the beat; the next scene is the whole interface.
- **Eye carried by**: the fragment that stays in frame while the camera retreats.
- **Evidence**: M913, M937, M939.

### T14. Scale cut
- **What**: scale changes in one frame, never by a zoom tween, ideally with a content change in the same frame.
- **Mechanics**: blocks 0.037 W -> 0.136 W (3.7x) in one frame at 4.38 s with the tile background keeping its own scale and drift (0.07 W/s), then back to 0.035 W at 5.29 (M964); prompt text hard-cut 1.00 -> 0.42x -> 1.57x of large, the cut at 1.17 coincides with the copy jump (a multi-word tail appears) so the eye reads one cut, and a second cut at 2.07 to a close-up 3.86x (M949); exactly ONE 50% double-exposed frame (both buttons grey, cursor at the old spot) then a 2.33x close-up as a hard state; cursor scales only 1.5x (M943); a discontinuous camera jump after an ease-in push, 0.04 W -> 0.27 W (M956); 1.0 -> 2.46x in one frame mid-typing with peripherals stepping to 0.65-1 px blur and 0.4-0.5 opacity in the same frame (M923); a hard change into a 2.5x-zoomed grid (M937).
- **Use when**: the scale change is the edit (a different distance), not a camera move.
- **Eye carried by**: the unchanged object at a new size (text line, caret, button); the background's own scale keeps the world stable.
- **Evidence**: M964, M949, M943, M956, M923, M937.

**R14.1** WHEN you change scale -> DO decide camera vs edit: a zoom tween says "camera", a one-frame cut says "different distance"; for the cut, change content in the same frame and keep the background at its own scale and drift -- *because* a zoom interpolation announces itself and a snap reads as editing (M949, M964).

### T15. Ground flips by act (dark / light)
- **What**: the ground inverts at an act boundary, always caused by an object or hidden in motion.
- **Mechanics**: dark -> light via a growing object (T3: bead -> disk, M922), via a gradient wipe from the top edge (M930 -> M931), via a dark band sweep (M924); light -> dark by a hard cut at the sign-off with the name slammed from 3.5x (M932 at 2.54 s; M929 at 4.00 s to #0F1013 with a radial-streak crash) or hidden in a grey dip (M916, T5); a ground that tints to sage over 0.5 s while everything accelerates out, then a hard switch (M925 3.00-3.54 s, switch 3.50); a continuous sRGB ground ramp over 0.7 s timed to what is leaving (#ECEEEB -> #41977F as the cards vanish, never cut, M926); act-boundary hard cuts dark -> cream -> a one-step-darker cream (#1E1212 -> #ECEBE3 -> #C4C2B1, M967 -> M969); dark bookends with a light middle (M930-M932); a black stage at the product-reveal beat (M944).
- **Use when**: the film has acts with different semantics (user's data world vs brand claim; human vs AI part; product vs sign-off). A "ground" here is a surface (plate, screen, material, lit gradient), not a flat swatch per scene; the flip is carried by an object, and the act is never numbered or labelled on screen (layout.md section 0).
- **Eye carried by**: the object or band that changes the ground; the ramped colour timed to the leaving objects.
- **Evidence**: M922, M924, M925, M926, M929, M930, M931, M932, M938, M944, M967, M969, M916.

**R15.1** WHEN the ground must flip -> DO flip it with a growing object, a band/wipe crossing the frame, a cut hidden in fast motion, or a 0.5-0.7 s sRGB ramp timed to what is leaving; never a white flash or a crossfade -- *because* the flip then has a cause and a direction (M922, M924, M926).

### T16. Localized glitch rectangles (<= 6 frames) as a bridge
- **What**: a few black static rectangles over part of the frame bridge a UI -> logo hard cut.
- **Mechanics**: 6 frames (39-44 at 30 fps), all re-randomised every frame (dense 1 px static plus pale inner blocks): 1.30-1.33 s a 0.17 x 0.37 rect at (0.26, 0.27) over the left of the UI; 1.37-1.40 a 0.39 x 0.12 rect at (0.45, 0.35) with faint red lines (5 px pitch) and orange-red sparks (one rect only); 1.43-1.47 a 0.08 x 0.06 rect at (0.66, 0.61), gone by 1.50; the hard cut to the logo ground at 1.37, inside the middle rect; no full-frame scanline, no crossfade. It follows a UI contraction (+3-8% breath over 0.3 s then ease-in to 0.53x with 6 px blur and 12 px smear) and the logo size matches the contracting UI (0.16 W card -> 0.11 W mark at the same centre) (M932). Entry-burst variants: 0.07 W squares in packets of 1-3, each blinking 1 f, colour stepping every 1-2 f over ~90 events in 0.5 s (M930); five flat rectangles stepping every 2 f, never tweened (M929).
- **Use when**: UI -> sign-off, and a glitch aesthetic is on-brand. Keep to one rect per 2 frames, localized.
- **Eye carried by**: the matched size and centre of A's last object and B's mark.
- **Evidence**: M932, M930, M929.

### T20. Strobe / reel flip (montage bridge)
- **What**: many plates or card/badge pairs flip on a rhythm to read as range or volume.
- **Mechanics**: 14 full-bleed plates, first plate 2 f, then 4 f each (0.067 s, ~15 plates/s), 20 slots (14 + 6 repeats), hard switches, tiny internal drift only; entered on a peak-velocity cut (1.23 s) and exited by a hard cut (2.53 s) (M948); 13 card + badge pairs flipping instantly on a syncopated 4/2-f pattern (~9 swaps/s) over a 0.30 -> 1.0 scale track while outer words creep apart (M967); a 4-f ten-mockup stack (M947); services swapping every ~11 f (M955).
- **Use when**: you must show breadth without reading each item.
- **Eye carried by**: the fixed container; the rhythm.
- **Evidence**: M948, M967, M947, M955.

## Slop tells for this topic

| An AI default would | Do instead |
|---|---|
| Crossfade scene A to scene B for 0.5 s | Hard cut on motion; or feathered wipe in B's ground; or effect becomes B's ground (a fade only under the conditions in slop.md Part 1b) |
| Mark a chapter with a number, a title card or a corner label | A ground change plus a carried object; the viewer reads the break from the picture |
| Dissolve between cards or captions as the default join | A hard cut on a moving frame with a carried object (a dissolve that means something is the exception) |
| Cut when the last animation has settled | Cut at peak velocity or on an action peak; B opens mid-move |
| Fade to white (or black) to change the ground | Growing bead -> disk, a sweeping band, a 4-f grey dip, or a 0.5-0.7 s colour ramp timed to what leaves |
| Slide a generic wipe bar across | Wipe made of the film's own shape (stair wave, cell grid, ring, bead) |
| Zoom-tween into the next scene | One-frame scale cut + content jump in the same frame; or one-frame snap + tail |
| Fade the old headline out, fade a new one in | Hard replacement, backspace-style drop-outs without re-centring, or two soft masks with the erase front ahead |
| Dissolve a logo in over 20 f with opacity | Pixel/cell coverage 90 -> 0% over 0.33 s; or stems built over 7 f; or dive-through into a detail |
| Put a loading spinner between scenes | 1-f placeholder card/capsule, or the next container at full size in one step |
| Make each scene independent | Carry one object (caret, dot, card, headline, cursor spot, ground colour) and record it in a handoff table |
| Cut every 4 s on a pause | Cut every 0.3-2.3 s on a beat grid or on spoken words; last scene lingers |
| Add a glitch pass over the whole frame | Localized rectangles, <= 6 f, one hard cut inside, matched sizes of A's last and B's first object |
| Blur-cross-dissolve a zoom | Blur-matched cut: exit ends at 18 px, entrance starts at 80 px, resolves in ~8 f |
