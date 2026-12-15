# Toggles, drag, cards, carousels, orbits, popups, selection — full numbers (§§5-7 of ui-demo.md)

Open when building a toggle/cascade/checklist, a drag-and-drop, stacked/list/carousel cards, an orbit, a popup/menu, or a selection-into-form beat. Short rules: ui-demo.md §§5-7.

---

## 5. Toggles, cascades, checklists

**5.1 WHEN a switch flips** -> **DO** 2 frames: knob moves, one pale in-between frame (#CED9DC), full colour; no glow, no bounce, no ring. The flip starts ~1 f after contact, before the press bottoms out; the cursor recoils to 0.92 over 3-5 f and returns to 1.0 in ~10 f. -- *because* sparse cleanliness lets the cascade after it carry the drama. (M933, M935)

**5.2 WHEN one action propagates to a list** -> **DO** start the cascade ~5 f (0.17 s) after the master, 2-3 f per item with uneven gaps (3,2,2,2,2,2 or 3,3,2,2,2,4), 5-7 items, whole wave <= 0.6 s (17 f for 7 rows), each item its own 2-frame flip; or, when the pointer glides over without clicking, begin ~2 f after its peak speed and finish as it stops. -- *because* a wave short enough to hold in working memory reads as one gesture; slower reads as a loading list. (M933, M935)

**5.3 WHEN a wave crosses a 2D grid** -> **DO** origin-first on an orthogonal lattice (5-10 px jitter, never hex/random): the centre rows lead outer rows by 3-6 f (adjacent rows +0.25 s, outer +0.5 s at 24 fps), ~5 f (0.21 s) per column early so the front is convex; the wave's starts span ~1 s; each badge runs avatar -> arc -> ring (about 270 deg, closes, wiggles) -> fill -> slash -> solid disc -> check in ~1.5 s on a 12 fps pose clock while the camera runs 24 fps. -- *because* spreading becomes geometry, and posed items against a smooth camera give craft without noise. (M934)

**5.4 WHEN a checklist shows work** -> **DO** a three-state machine: pending = dashed ring + white text; active = rotating spinner (ring dim, arc bright, 34 px) + GREY text (#808086); done = check + white text. Swap the icon in ONE frame (no scale pop) while the row nudges 14-18 px right and returns over 6-8 f. Cadence ~0.9 s per row (26/26/29 f). Baton: the NEXT row dims and its spinner grows 16 -> 33 px 2-3 f BEFORE the previous check, text brightens ~2 f before its own check, so the list never idles. Rows enter bottom-to-top 2 f apart, whole, sliding ~37 px in ~10 f; each step is a concrete verb plus a number. -- *because* it shows labour in discrete, believable steps. (M913)

---


## 6. Drag and drop

**6.1 WHEN a card is dragged into a field** -> **DO** a reaction stack, earliest first: target grows (box bottom 0.61 -> 0.69 H over ~14 f) and a hover rim (#73C8F2) appears ~0.4 s before the drop; the card rises (0.63 -> 0.37 H, `M.ease.softLand`, ~11 f) with the hand pinned to its top edge, a 2-frame hold at the crest, tilts -8 deg over ~8 f then back to 0 by the drop; the drop is ONE frame (card 0.18 x 0.28 -> a 0.12 square attachment, radius 0.04 -> 0.02, hand -> arrow swap on the same frame, fill flash #DBEBF6); a soft patch slides off by ~7 f; a bottom tint fades by ~0.6 s; the ground cools ~4% across the drag. -- *because* one-frame snap with stacked feedback feels physical. (M931)

**6.2 WHEN a stack drags and drops into an uploader** -> **DO** stack and cursor on their own layer, hold still, fan contracts ~11 f, then travel together ~16 f with a slow start, peak speed mid-way (`M.ease.softInOut`, no overshoot, smear 0.08 W along the travel, -30 deg). No press flash. The drop is cards shrinking to nothing about their own centres in 3 f each with 1-frame stagger and blur up to 10 px; they do not fly to slots; the cursor scales to nothing in place over ~9 f. The next beat (a tile cascade) starts in the same frame range. -- *because* disappearing in place makes the result appear to have been consumed by the target. (M918)

**6.3 WHEN items are collected into a folder** -> **DO** four items from four different edges on ~3 f staggers (one as a huge ~20 px-blurred foreground square), a grab that lifts 0.03 H with no halo, a curved drag while scaling 0.14 -> 0.09 W, the stack hidden by a glass folder lip, folder + cursor vanishing on ONE frame. Then the result may spring (+0.06 H overshoot, thumbnails on 2-frame staggers): this is the film's single overshoot. -- *because* overshoot saved for one payoff reads as reward. (M948)

**6.4 WHEN a card is dragged over another** -> **DO** press 0.72, drag slow-fast-slow with the card painted over its neighbour which slides the other way underneath. (M953)

---


## 7. Cards, carousels, orbits, popups, selection

**7.1 WHEN data cards stack in** -> **DO** one repeatable birth: a 1-frame pale slab with ~25-30 px horizontal blur that grows to 0.5 H over ~14 f (0.47 s) while darkening to the card colour; ~22 f (0.75 s) apart; each front card lasts ~0.8 s then retreats to a rear peek (left edge 0.50, 0.21 W). Give each card one live micro-proof (a gauge to 77% of the arc, only the last digit rolling in a masked slot, a waveform wiping L -> R). Labels sit above, not as tabs. -- *because* repetition becomes rhythm and the micro-proof says "live". (M927)

**7.2 WHEN a list receives a new item at the top** -> **DO** insert the newest as a blank tinted card, fill its text 2-4 f later (whole, one-frame pop), shove older cards in piecewise-linear jumps (the first ~105 px in ONE frame, one true 2-frame hold), add ~0.02 W lateral drift per card. Move DOWN if the previous clip scrolled UP. Exit with a bottom-up wash, then a hard cut. -- *because* jerky, hold-punctuated steps feel like events being processed. (M940)

**7.3 WHEN a row of cards must end on a choice** -> **DO** cards 0.26 W x 0.52 H, pitch 0.27 W; the hero shrinks into the first slot (~14 f); the row slides ~36 f (1.2 s) with peak ~85 px/frame and 25 px smear, `M.ease.softInOut` and NO overshoot; the stop IS the selection (travel of 5 pitches, ~1.35 W; the chosen card ends near centre); it then grows 1.46x over ~23 f, slow start accelerating near the end with a 1-frame 6 px blur, ending mid-ease. -- *because* the stopping point is the answer, so no highlight is needed. (M942)

**7.4 WHEN a selection must reach the form** -> **DO** collapse the chosen card's SURFACE inward around the orb (10 f, box and radius animated) while its children keep size and are cropped by the shrinking rounded mask; shrink the siblings IN PLACE and fade over ~5 f (never slide them off); pull focus on the form by blur 4 -> 0 over ~14 f; fly the orb on a curved path down, left, up for ~24 f (diameter 0.22 W -> 0.036 W, 5 px blur at peak speed, no overshoot) into the form's slot; change the slot's label to the choice. -- *because* one continuous object makes the choice a traceable state change. (M942, M943)

**7.5 WHEN items gather around a mark (orbit)** -> **DO** nine or ten upright items (faces never rotate): nine at 40 deg spacing, or ten of irregular size (0.08 x 0.29 to 0.21 x 0.21, tall ones further out); enter by `M.ease.softLand` convergence (radius 650-800 -> 330-450 px, smear halving every 0.1-0.2 s); radius collapse ~8 f while rotation decelerates 17 -> 10 -> 1 deg/frame; a swell (1.8x for ~4 f) travels AGAINST the orbit with gaps widening 0.07 -> 0.27 s; exit as a clockwise 2-3 f stagger on an expanding orbit; for a hook, fling 7x faster with the headline swelling 1 -> 1.3. A token ring on an ellipse (radii ~0.10 W x 0.15 H, upper tokens smaller) lights each token at its own slot 1-2 f apart. -- *because* irregularity and overlap look photographed, not generated; counter-motion keeps identity. (M941, M945, M956)

**7.6 WHEN you open with a card stack (rolodex)** -> **DO** (signature move, use rarely) two perspective stacks mirrored about the logo (3-5 sheets, outer wider, top photos inverted), on screen at frame 0; flip fast for 3 f, advance slowly ~1.5 s, then spin as one rigid unit (2 -> 4 -> 11 -> 29 -> 74 deg, scale 1 -> 2.0 over 0.7 s, blur to 10 px) and cut while still large. (M941)

**7.7 WHEN a menu or popup opens** -> **DO** height-wipe (0.29 -> 0.41 H in ~4 f), rows to full opacity 1-2 f apart top-down, a divider growing L -> R over ~0.67 s, hover square before the hand lands. Exit by sliding down with the camera and fading only the last 4 f. Never fade the whole panel in. -- *because* staged reveal reads as UI, a fade reads as a slide. (M935)

**7.8 WHEN a card must become a canvas** -> **DO** animate a zoom OUT, not in: the container grows while its header content shrinks (scale 1 -> 0.39, one width overshoot 0.63 -> 1.06 -> 0.82 W), children step in whole 1-2 f apart and are shrunk only by the zoom, and a thin connector draws last. -- *because* the viewer sees a camera, so the content feels spatial. (M939)
