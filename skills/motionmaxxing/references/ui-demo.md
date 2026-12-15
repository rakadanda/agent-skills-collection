# UI demo: showing a product working

See also: idea.md (case/film shapes), judgment.md (consequence, not claim), brand.md (real UI/identity), world.md (ground), motion.md (eases/camera/press), layout.md (framing/chrome), type.md (cadence/counters), transitions.md (UI cuts), close.md (click endings), slop.md (U1-U12, N5). A UI demo is a magnified product fragment + persistent pointer + cause-and-effect chain readable in <1 s/link. Times @30 fps; sizes %H/%W. §0 decides *what*; §§1-3 grammar; §§4-11 mechanics; §12 recipes; §13 slop. Full numbers: Detail Files.

---

## 0. The case: what the demo is about

**0.1 One specific case with stakes.** WHEN you demonstrate the product -> DO follow one case trigger -> result (one trade to its alert; one lead to its message; one shop from one sentence), not three features in a row -- a case with stakes is a story, a feature tour is a slide deck.

**0.2 Real, specific content.** WHEN you fill the UI -> DO real, slightly odd, well-designed content (real sender/icon/name/time; a sentence in the product's voice; a real product the customer would sell/write), from the capture first (brand.md §3). No "Project Alpha"/lorem/stock names/round stats. Inventions kept: declared in NOTE.md, never on screen.

**0.3 Thinking = customer-world object.** WHEN the product "thinks"/"loads"/"works" -> DO show an object from the customer's world (wok tossing ingredients; real agent log; user-dots around a shrinking figure), never an AI symbol (no orbs/sparkles/neural nets/scrambled glyphs). §8 is mechanics; this decides the object.

**0.4 Consequence, not caption.** WHEN copy names a capability -> DO let the viewer watch the consequence (threshold crossed -> notification fires; misplaced word dragged into place), strongest when the product performs in the sentence (type.md §0.1). Claim + proof: run the flow, then say the line.

**0.5 Recipes are not a default film.** WHEN you reach for a recipe -> DO choose the film shape in idea.md (director.md §3a) first; use a recipe only for a beat that shape calls for. "Prompt box + send arrow + cursor click" as every film's structure is a cliche.

---

## 1. Framing real UI

**1.1 One object, magnified.** WHEN the UI is the proof -> DO crop to ONE object, magnify with the camera: card 0.76W x 0.44H (3.3x), prompt 1.6x, tab rail 1.5x, dashboard 1.7x, modal 1.4x, send button 4.4x (2.3x if cursor must stay in shot); top/bottom ~28% empty; readable text >= 4% H.

> **HARD GATE G1.** Text >= 0.04 H AND fragment >= 0.55 W (or frame-edge cropped), in a world not a void. Magnify with the camera, never by resizing type. A ~0.31 W card with ~0.03 H text on empty ground fails; that size only as a < 1 s establishing shot before an immediate push-in. Captured UI (12-14 px): scale 2-3x with camera or build bigger. Two objects: ONE per frame, cut/camera between (layout.md R3.5). Texture-size text only for volume claims. Detail §1.1.

**1.2 Pull-back reveal.** WHEN you pull back -> DO one-frame snap (0.56-0.77) + `softLand` tail 9-18 f, preceded by a slow creep with UI fading up behind; release ~12 f after the last completion beat; then 2-frame push, ~18 f hold, accelerating pan ending hard.

**1.3 One camera group.** WHEN anything on the UI moves with the camera -> DO every part under ONE camera group; scale the window, never bars/text separately. Backgrounds screen-fixed or own drift; parallax 2-2.4x.

**1.4 Pan/whip in two phases.** WHEN a pan or whip is needed -> DO two phases, not one ease: pan ~1.2 H/s falling to 0.18 H/s over 2 s; whip (`M.ease.whip`/`accelExit`; motion.md R6.4, R6.9) peak ~1.6 H/s + 1.4 W/s shrinking 20%.

**1.5 Open already moving.** WHEN a scene opens on UI -> DO arrive built and moving (prompt mid-slide frame 1; modal at 1.42x already zooming out). Product shot: carried element lit at frame 0, rest lifts from near-black 9-30 f via screen-blend sweep, not opacity.

**1.6 Backdrop by blur.** WHEN UI is a backdrop -> DO blur, not opacity: 4 px readable (cursor blurs too), 7-15 px non-hero, cap ~11 px under a headline (headline never blurred); refocus 4 -> 0 px over ~14 f.

**1.7 Flat surface, real identity.** WHEN you draw the surface -> DO flat with identity: no browser bar/URL/traffic lights/bezel/full screenshot; real icon/name/sender/time/sentence stay (generic white card + 3 toolbar circles + send arrow = slop.md N5). Greys #141414/#171717/#F8F8F8, 1-1.5 px hairline, prompt radius ~0.2 x card height, shadow <= ~12% soft; dot grid pitch 0.06-0.11 W or a real capture ground (world.md).

**1.8 Live output cards.** WHEN output cards appear -> DO live content playing inside (cover-fit, never stretched) + warm bloom ~20 px or neon flash decaying ~10 f. Output stats whole (M917); control-caused values animate (§11).

---

## 2. The cursor

**2.1 One custom family, one grammar.** WHEN you choose cursor art -> DO per-ground design, one family per film: white arrow/hand 3-4 px dark outline on dark; black arrow 1 px white edge on pale; or bevelled accent arrowhead. Rest 0.04-0.06 W. Never OS cursor/emoji/I-beam. Pick ONE grammar: (a) arrow-only, UI carries all response; (b) pose film, 1-frame swap to pointing hand 3-5 f before the click. Do not mix.

**2.2 Enter oversized about the tip.** WHEN the cursor enters -> DO 1.5-5x oversize about its TIP, ~60% of travel in step 1, shrinking to 1.0 over ~26 f; total 0.5-0.9 s.

**2.3 Curve, heading rotates.** WHEN the cursor travels -> DO curve it, heading rotating with travel (20 deg lean at peak; arcs dip below the start). Straight only for drags; stepped films: 2 f steps ~0.72x each, x converging faster than y.

**2.4 Park before pressing.** WHEN the cursor reaches a target -> DO park sized to the target: 2 f obvious button, 3-5 f switch, 5-15 f camera zoom. Finish the zoom BEFORE the press; hover acts early.

**2.5 Several cursors.** WHEN several cursors exist -> DO one job each, an event ~every 9 f, name pill; jump (don't interpolate) across a cut.

**2.6 Exit by acceleration.** WHEN the cursor leaves -> DO accelerate off-frame curved/tilting; or the zoomed view slides away with it (+ 3 empty frames); or shrink to nothing ~9 f; or park blurred 4 px behind.

**2.7 Own top layer.** WHEN you build layers -> DO cursor (+ dragged stack) on its OWN top layer outside the camera group, own scale; one instance; it rides a shrinking button in a contract.

**2.8 Cursor vs typing, by job.** WHEN the cursor enters relative to typing -> DO: focus-the-field job -> enter before typing, riding the zoom; send-only job -> enter ~0.4-0.7 s before the last character or just after.

---

## 3. The click

**3.1 Cause, then effect.** WHEN a click happens -> DO cursor press 2 f down to 0.71-0.90, 3 f back; target reacts 0-1 f after the cursor minimum to 0.63-0.81 (0.97 quiet close-up), glyph lagging 1 f; page responds on the press-minimum frame.

**3.2 Asymmetric weight.** WHEN the click needs weight -> DO fast squeeze (`M.ease.glide`), slower release (6 f down, 10 f up), hold minimum 2 f, release `softLand` OR one rebound to 1.05 (`popOver`). At most one rebound style per film.

**3.3 Response in the UI.** WHEN the response is shown -> DO put it in the UI, never a graphic on the cursor: hard colour step (no tween), tint plate ~0.25 at the press frame, sheen crossing 7-16 f, glow decaying ~0.3 s. "Sent" without a press: cross-colour over ~8 f, no scale.

**3.4 No ripple rings.** WHEN a ring is tempting -> DO use none (only M914 has one; six films forbid them) -- *because* the target's squash already says it. Rings only if the film already speaks in thin accent rings.

**3.5 Cut before the release.** WHEN you end a CTA click -> DO cut at maximum compression or before the release, or end 3 f after arrival and never show the send.

---

## 4. Typing prompts

*Runtime:* `M.type` types multi-line/highlighted code (runtime/README.md). Still >= 0.04 H (gate 1.1).

**4.1 Rate by the viewer's job.** WHEN text is typed -> DO: recognise a command ~82-85 chars/s in bursts (M914, M919); read the content 21-24 chars/s bursty (M931); short result burst ~84 chars/s + stall (M935); human authoring ~1 char/frame irregular (M928, M974); field fills fast 2-3 chars/frame (M956). Table: detail §4.1.

**4.2 Hand-authored rhythm.** WHEN you author the rhythm -> DO bursts, 6-10 f pauses after spaces, skipped states ("Th" never shown; two-letter words arrive whole), slower last word; keep deliberate typos. Metronomic typing is the clearest slop tell.

**4.3 Solid caret while typing.** WHEN the caret appears -> DO clear placeholder, lone accent caret 1 f before the first character, SOLID non-blinking while typing; blink only in a post-typing hold, own ~0.25 s clock.

**4.4 Anchor by role.** WHEN the line must stay framed -> DO: composed title re-centres every event, carrier follows its live right edge; field left-anchored; numeric grows LEFT around a stationary caret. Erase by clip-edge wipe, or backspace without re-centring.

**4.5 Newest glyph lives.** WHEN the newest glyph needs life -> DO leading 1-3 glyphs brighter/accent 1 f then settle. Wave typing: glyph lives ~0.23 s, accent -> ink; wider-than-frame container pans fastest mid-typing so controls arrive by pan.

**4.6 Camera steps.** WHEN the camera works during typing -> DO step it: drift, ONE-frame contraction ~0.77 mid-line, fast `softLand` return, regrow ~1.13x for the click. Text-only beat: hard-cut scale on the frame the copy jumps; never zoom-tween.

**4.7 Placeholder clears.** WHEN the placeholder exists -> DO grey, clipped or faded in whole; clear in one frame before the caret. Never type placeholder text.

---

## 5. Toggles, cascades, checklists

**5.1 Switch in 2 frames.** WHEN a switch flips -> DO 2 f: knob, one pale frame (#CED9DC), full colour; no glow/bounce/ring. Flip ~1 f after contact.

**5.2 Cascade.** WHEN one action propagates -> DO start ~5 f (0.17 s) after the master, 2-3 f/item uneven gaps, 5-7 items, wave <= 0.6 s, each its own 2-frame flip.

**5.3 Grid wave.** WHEN a wave crosses a 2D grid -> DO origin-first, orthogonal lattice (5-10 px jitter, never hex/random), centre rows leading 3-6 f, convex front; badge: avatar -> arc -> ring -> fill -> slash -> disc -> check in ~1.5 s on a 12 fps pose clock, camera 24 fps.

**5.4 Checklist three-state machine.** WHEN a checklist shows work -> DO pending = dashed ring + white; active = spinner + GREY (#808086); done = check + white. Icon swaps ONE frame; ~0.9 s/row. Baton: next spinner grows 2-3 f BEFORE the previous check -- never idles. Each step = verb + number.

---

## 6. Drag and drop

**6.1 Card into a field.** WHEN a card is dragged into a field -> DO a reaction stack, earliest first: target grows + hover rim (#73C8F2) ~0.4 s pre-drop; card rises (`softLand` ~11 f), hand pinned to top edge; drop in ONE frame (card -> attachment, hand -> arrow same frame, fill flash); tint fades ~0.6 s.

**6.2 Stack into an uploader.** WHEN a stack drags to an uploader -> DO own layer, hold, fan contracts ~11 f, travel together ~16 f (`softInOut`, no overshoot). Drop: cards shrink to nothing in place (3 f each, 1 f stagger) -- never fly to slots; cursor scales to nothing ~9 f.

**6.3 Collect into a folder.** WHEN items are collected into a folder -> DO four items from four edges ~3 f staggers, grab lifts 0.03 H no halo, curved drag shrinking, stack hidden by a glass folder lip, folder + cursor vanish ONE frame. Result may spring (+0.06 H): the film's single overshoot.

**6.4 Card over card.** WHEN a card is dragged over another -> DO press 0.72, slow-fast-slow, card painted over its neighbour sliding the other way underneath.

---

## 7. Cards, carousels, orbits, popups, selection

**7.1 Data cards stack in.** WHEN data cards stack in -> DO one repeatable birth: 1-frame pale slab growing to 0.5 H over ~14 f darkening to card colour; ~22 f apart; front ~0.8 s then rear peek. One live micro-proof. Labels above, not tabs.

**7.2 New item at top of a list.** WHEN a list receives an item at the top -> DO blank tinted card, text fills 2-4 f later whole; older cards shove piecewise-linear (first ~105 px in ONE frame, one 2 f hold). Move DOWN if the previous clip scrolled UP; exit bottom-up wash, hard cut.

**7.3 Row ends on a choice.** WHEN a row must end on a choice -> DO cards 0.26 W x 0.52 H, pitch 0.27 W; row slides ~36 f (`softInOut`, NO overshoot) -- the stop IS the selection; chosen grows 1.46x ending mid-ease.

**7.4 Selection reaches the form.** WHEN a selection must reach the form -> DO chosen SURFACE collapses inward around the orb (10 f, children cropped); siblings shrink IN PLACE, fade ~5 f, never slide off; orb flies curved ~24 f into the form slot; slot label becomes the choice.

**7.5 Orbit gather.** WHEN items gather around a mark -> DO 9-10 upright items, faces never rotate; `softLand` convergence; radius collapse ~8 f as rotation decelerates; swell travels AGAINST the orbit; exit clockwise stagger on expanding orbit.

**7.6 Rolodex (signature, rare).** WHEN you open with a card stack -> DO two perspective stacks mirrored about the logo on screen at frame 0; flip fast 3 f, advance slow ~1.5 s, spin as one rigid unit, cut while still large. Rarely.

**7.7 Popup opens staged.** WHEN a menu or popup opens -> DO height-wipe (~4 f), rows full opacity 1-2 f apart top-down, divider grows L -> R ~0.67 s. Exit sliding down with camera, fade only last 4 f. Never fade whole panel in.

**7.8 Card becomes a canvas.** WHEN a card must become a canvas -> DO zoom OUT: container grows, header shrinks (scale 1 -> 0.39), children step in whole 1-2 f apart shrunk only by the zoom, thin connector draws last.

---

## 8. Agent work beats

**8.1 Thinking.** WHEN the agent is "thinking" -> DO status per whole word (blur 12 px -> sharp 4-5 f, back-to-back, grey), then TWO shimmers (masked brighter copy, 13 f each, accent hue); no spinner/dots/per-character.

**8.2 One persistent marker.** WHEN you need an agent marker -> DO one mascot: sweep in from beyond the edge, decelerate hard, settle, scale with camera; later drop straight down leaving a green check; end shrink about fixed centre, no translation. Never from above, never bounce.

**8.3 Full agent step.** WHEN you show a full agent step -> DO in order: act -> 3 empty frames -> marker -> status words -> shimmer x2 -> prompt returns as right bubble (text NOT shrunk) -> wipe + check -> result status at half size -> result cards 2 f apart, footage playing -> scroll up -> next status unresolved.

**8.4 Colour.** WHEN colour is spent -> DO one hue for "machine acting" (typing/scan/sweep/shimmer/halo), green ONLY for "done", never both on one object.

**8.5 A lot of work.** WHEN you must show "a lot of work" -> DO >= 3 items in progress, ~0.9 s/step, verb + number per row, completion releasing the camera (§1.2).

---

## 9. Phone and device

**9.1 3D phone hero.** WHEN a 3D phone is the hero -> DO crop it (screen ~0.39 W), six held poses in 0.4 s under ~1870 px perspective, scale 0.79 -> 0.95; headline BEHIND device, sparkle IN FRONT of its corner; no drop shadow.

**9.2 No 3D.** WHEN you can't render 3D -> DO stepped 2D camera jumps + parallax star layer; or flat rim-lit phone (2-4 px accent edge) with a moving camera.

**9.3 No pointer: eye carrier.** WHEN there is no pointer -> DO a shaded bead riding the device rim, growing into the next scene, finally a disk 17x larger becoming the new ground. Light/dark flips from a growing object, never an opacity flash.

**9.4 Window lands, tips to titles.** WHEN the window must "land" then give way to titles -> DO open from a 0.10 W slit (cropped, never stretched), +0.22 W in ONE frame, logo disc docks, tip back ~34 f as a plinth under the headline, accelerating roll out, no settle.

**9.5 Rebuild when capture is impossible.** WHEN a phone/notification must be rebuilt -> DO `runtime/native-ui/` (`NativeUI.phone/lockScreen/notification/banner/list/tabBar/appScreen`; `arrive`, `macro`); physical device = `M.hero3d` kind `'phone'`. A real screenshot always wins (detail §9.5).

---

## 10. Dense scrolls and logs

**10.1 Accelerating scroll.** WHEN a long chat/log proves volume -> DO start populated and moving, no blur: ~6 px/frame accelerating to ~250 px/frame over ~55 f (1.84 s). Viewport EMPTY after last block. Decelerate ~9 f onto a short readable list, hold 0.8 s.

**10.2 Too fast to read: silhouettes.** WHEN content passes too fast to read -> DO distinct-silhouette blocks (table, tall diff card ~0.49 H, green chips) at 9-14 px; keep ONE landmark.

**10.3 Feathered wipe.** WHEN wiping between UI scenes -> DO feathered mask (0.31-0.42 of axis, 0.56-0.6 s) in the NEXT scene's ground, started 0.1-0.2 s before the voice line ends. Hard cut only when incoming scene is empty or a single UI frame.

---

## 11. Counters inside UI

**11.1 Numbers off one handle.** WHEN a control moves numbers -> DO several numbers off one handle, EVERY frame, `M.ease.softInOut`, no overshoot ($60 -> $193, 69 -> 100% in ~50 f @60).

**11.2 Real-looking values.** WHEN numbers must feel real -> DO product fields un-round ($194.67, 522.14, 112/500), hero claims round (100.00, 10%); skip values (omit 5), steps decaying to land (15-23 steps). Never tween digits.

**11.3 Finale counter.** WHEN a counter is the finale -> DO decelerate, park on 99 ~5 f, land 100 no flash, keep scaling the whole card through the last frame; hero number: defocus edge glyphs only, centre sharp.

**11.4 Sub-pixel creep.** WHEN a timecode/scrubber is on screen -> DO creep sub-pixel, never tick, so a 0.6 s hold stays alive.

---

## 12. Demo beat recipes (30 fps frame timelines)

Mechanics, not films (§0.5). Full timelines: `ui-demo-detail-recipes.md`.

- **A. Prompt -> send -> agent result** (~205 f, 6.8 s; M914, M919, M969): type ~68 chars, 1-frame contraction, press (no ring), marker sweep, status + shimmer x2, bubble return, wipe to check, live cards, cut unresolved. Only when typed into.
- **B. Toggle -> cascade -> claim** (~175 f, 5.8 s; M933, M935): 2 f flip, 7 rows uneven (17 f), claims glide in, badge ripple, end mid-fade.
- **C. Drag -> drop -> cascade -> headline** (~135 f, 4.5 s; M918, M931): cards shrink to nothing in place, 13 tiles pop, rack-focus zoom out, headline lands, cut mid-zoom.
- **D. Checklist -> reveal** (~165 f, 5.5 s; M913): baton-overlap checks, 1-frame snap 2.50 -> 1.41 ~12 f after last check, push-in, hard pan.
- **E. Carousel select -> form** (~270 f, 9 s, 2 clips; M942, M943): row stops on choice (= selection), surface collapses around orb, orb flies into form slot, 2.33x press, cut mid-burst.

---

## 13. Slop tells for this topic

Full table: `ui-demo-detail-slop.md`. Condensed tells: feature tour -> one case (§0.1); "Project Alpha"/lorem -> capture content (§0.2); orb thinking -> customer-world object (§0.3); captioned capability -> consequence shown (§0.4); prompt-box default film -> recipe only when typed into (§0.5); small card on void -> G1 (§1.1); whole window + chrome -> crop + pull-back (§§1.1-1.2); smooth zoom -> snap + tail (§1.2); OS cursor swaps -> one custom family (§2.1); ripple ring -> squash + colour step (§§3.1-3.4); metronome typing -> authored rhythm, solid caret (§§4.1-4.3); glowing toggle -> 2 f (§5.1); bouncy checklist -> three-state baton (§5.4); card flies to slot -> vanish in place (§§6.1-6.2); "Loading..." spinner -> status + shimmer x2 + check (§8.1); tilted phone -> cropped held poses (§9.1).

---

## Detail Files

Open with `muse.read` when needed.

- `ui-demo-detail-framing.md` -- §1 full. Open when framing/cropping UI.
- `ui-demo-detail-cursor-typing.md` -- §§2-4 full. Open for pointer, click, typed text.
- `ui-demo-detail-lists-drag.md` -- §§5-7 full. Open for lists, drags, cards, selections.
- `ui-demo-detail-agent-device-counters.md` -- §§8-11 full. Open for agent work, device, log scroll, counters.
- `ui-demo-detail-recipes.md` -- §12 full: timelines A-E. Open when timing a beat.
- `ui-demo-detail-slop.md` -- §13 full table. Open when reviewing a UI demo.
