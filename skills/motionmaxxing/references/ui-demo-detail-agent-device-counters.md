# Agent work, phone/device, dense scrolls, counters — full numbers (§§8-11 of ui-demo.md)

Open when showing agent thinking/work, a phone or device, a dense chat/log scroll, or counters driven by a control. Short rules: ui-demo.md §§8-11.

---

## 8. Agent work beats

**8.1 WHEN the agent is "thinking"** -> **DO** status text per whole word: blur 12 px and opacity 0.1 -> sharp in 4-5 f, words back-to-back (3 words in 12-15 f), grey ink; then TWO shimmer passes: a masked brighter COPY of the text, band ~0.23 W, 13 f (0.42 s) each with a ~6 f gap, accent hue; no spinner, no dots, never per-character. -- *because* nothing types for the agent and it reads as inference. (M919, M920)

**8.2 WHEN you need an agent marker** -> **DO** one persistent mascot/character: sweep in from beyond the edge with ~25 px smear, decelerate hard, settle; scale with the camera; later drop straight down over ~15 f (slow start, ~100 px smear at burst) leaving a green check where it was; at the end shrink about its fixed centre (0.14 W -> 0.06 W over ~0.6 s), no translation. Never fly in from above, never bounce. -- *because* the viewer tracks the agent's position in the job. (M916, M917, M919, M920)

**8.3 WHEN you show a full agent step** -> **DO** this order: act (send) -> 3 empty frames -> marker arrives -> status words -> shimmer x2 -> the user's prompt returns as a right-aligned bubble (opacity 0.2 -> 1 in ~0.4 s, text NOT shrunk) -> L -> R wipe of the status (~5 f) + a check drawn on (~2-3 f) -> result status (smaller, 40 px vs 80 px as the camera pulls back) -> result cards at near full size 2 f apart with footage playing and a warm bloom -> layout scrolls up 0.04 H accelerating -> next status begins and stays unresolved at the cut. -- *because* every beat answers the previous one and the last never settles. (M919)

**8.4 WHEN colour is spent** -> **DO** one hue for "the machine is acting" (typing, scan, sweep, shimmer, halo) and a second signal (green) ONLY for "done"; never on the same object at once. (M913, M914, M916, M919, M920)

**8.5 WHEN you must show "a lot of work"** -> **DO** at least three items in progress at once, about 0.9 s per step, a concrete verb plus a number per row, completion releasing the camera (1.2). For logs: start fully populated and moving (frame 0), accelerate scroll (section 10), let new system events step in whole. -- *because* volume and specificity read as competence. (M913, M939)

---


## 9. Phone and device

**9.1 WHEN a 3D phone is the hero** -> **DO** crop it (top corners off-frame, bottom ~0.97 H, screen ~0.39 W), start at yaw -54 / x-tilt 29 / roll 11 and reach -9 / 24 / 2 in SIX held poses inside 0.4 s (0.03, 0.07, 0.10, 0.20, 0.30, 0.40 s, each reached in 1 f and held 1-2) under ~1870 px perspective, scale 0.79 -> 0.95, visible side thickness 0.05 W -> 0.01 W early, then a mild drift. All screen UI is one perspective plane. Headline BEHIND the device, a large sparkle IN FRONT of its corner; no drop shadow. -- *because* held poses with thickness look photographed; a CSS tilt looks flat. (M955)

**9.2 WHEN you can't render 3D** -> **DO** fake depth with stepped 2D camera jumps (jumps at 4, 6, 7 f, held 2 f each, a gentle enlarge to ~1.8x, a dive in held steps 3, 2, 2, 7 f long) plus a separate parallax star layer drifting ~0.07 H per frame; or keep the phone flat and rim-lit (a 2-4 px accent edge) and move the camera: cut in at 0.9 W with the lower half out of frame, pan, whip, zoom. -- *because* the camera, not the object, supplies the 3D. (M957, M922)

**9.3 WHEN there is no pointer** -> **DO** an eye carrier: a shaded 0.04 W bead riding the device rim during the camera move, growing x1.5-2.2 per 3 f into the next scene, finally a disk 17x larger that becomes the new (white) ground. Light/dark flips come from a growing object, never an opacity flash. (M922)

**9.4 WHEN the window must "land" then give way to titles** -> **DO** open from a 0.10 W slit with top and bottom fixed and contents cropped, never stretched; hold, then +0.22 W in ONE frame; panel and gallery rise on two slightly different tracks (16 px smear); a logo disc docks 0.10 -> 0.04 W with 20 px smear at peak; then tip the window back over ~34 f (top 0.11 -> 0.46 H, sides splay, lower half off-frame) and drift ~4 px for 2 s as a plinth under the headline. End on an accelerating roll to -76 deg (22/18 px smear) with no settle. (M944)

**9.5 WHEN a phone or notification must be rebuilt** (the real UI cannot be captured) -> **DO** use `runtime/native-ui/` (`NativeUI.phone`, `lockScreen`, `notification`, `banner`, `list`, `tabBar`, `appScreen`; `NativeUI.arrive` for the roll-up and `NativeUI.macro` for the camera push that makes it readable; API in `runtime/README.md` "Phone UI", reference `examples/phone/index.html`); a physically rendered device is `M.hero3d` with `kind: 'phone'` (README "3D"). A real screenshot always wins over a rebuild. -- *because* true-proportion furniture with real identity (icon, sender, time, sentence) is what separates a phone UI from a mock-up.

---


## 10. Dense scrolls and logs

**10.1 WHEN a long chat or log proves volume** -> **DO** start fully populated and already moving, one group y, no blur: ~6 px/frame early accelerating continuously to ~250 px/frame (0.35 H per frame) over ~55 f (1.84 s). The first 0.4 s moves only ~0.07 H. Let the viewport run EMPTY after the last block; do not fill it. Decelerate over ~9 f onto a short, large, readable list (8 lines at y 0.14-0.45) and hold it still 0.8 s (24 f). New system events step in whole, then ride the scroll. -- *because* speed and mass read as competence and the single legible landing is the payoff. (M939)

**10.2 WHEN content passes too fast to read** -> **DO** make blocks of distinct silhouette (table card, one tall red/green diff card ~0.49 H, green chips) at 9-14 px text; keep ONE landmark. -- *because* shapes keep rhythm when words can't. (M939)

**10.3 WHEN wiping between UI scenes** -> **DO** a feathered mask (0.31-0.42 of the axis, 0.56-0.6 s) painted in the NEXT scene's ground, start it 0.1-0.2 s before the voice line ends, enter the next hero (6 px blur) 0.1 s before the wipe completes, rotate directions R -> L, B -> T. Hard cut only when the incoming scene is empty or a single UI frame. (M939, M940)

---


## 11. Counters inside UI

**11.1 WHEN a control moves numbers** -> **DO** drive several numbers off one handle, updating EVERY frame on `M.ease.softInOut` with no overshoot ($60 -> $193 limit, 161 -> 493 amount, 69 -> 100%, profit $9.6k -> $32.1k in ~50 f at 60 fps, all in the same ~0.83 s as a 1.69x -> 1.0 zoom). -- *because* four numbers off one handle shows causality without text. (M923)

**11.2 WHEN numbers have to feel real** -> **DO** end product fields on un-round values ($194.67, 522.14, 119, 112/500); end hero claims on round values (100.00, 10%). Skip values (a 2,3,4,6,7,8,9,10 percent sequence omits 5), hold 1-3 f per value, step sizes decaying toward ~0.07 so it lands rather than stops (15-23 steps in 0.5-0.9 s). Never tween digits. -- *because* uneven steps look measured; smooth rolls look like a preset. (M923, M954, M955, M958)

**11.3 WHEN a counter is the finale** -> **DO** decelerate (about 3 pts/frame at 60 fps to 0.5), park on 99 for ~5 f (~0.1 s), land 100 with no flash and keep scaling the whole card (0.43 -> 0.89 W) through the last frame. For a hero number, defocus only its edge glyphs (~12 px on "$" and the last digit) while the centre stays sharp. (M924, M954)

**11.4 WHEN a timecode or scrubber is on screen** -> **DO** let it creep sub-pixel (never tick), so a 0.6 s hold stays alive. (M913)
