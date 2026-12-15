# Cursor, click and typing — full numbers (§§2-4 of ui-demo.md)

Open when designing cursor art/entry/travel/parking/exits, click press physics and responses, or typing cadence/caret/camera-during-typing. Short rules: ui-demo.md §§2-4.

---

## 2. The cursor

**2.1 WHEN you choose cursor art** -> **DO** design it per ground and keep one family per film: white arrow or hand with a 3-4 px dark outline on dark; black arrow with a 1 px white edge on pale; or a custom bevelled arrowhead in the film's accent. Size at rest 0.04-0.06 W (0.11 H if the film is cursor-led). Never an OS cursor, never an emoji, never an I-beam. -- *because* the cursor is a character in the film's identity. (M914, M918, M919, M930, M931, M932, M933, M953, M956, M959)
- Two valid grammars, pick one per film: (a) **arrow-only**: the cursor never changes shape, the UI carries all response (M914, M919, M939, M942, M969); (b) **pose film**: the cursor swaps art in one frame (arrow -> pointing hand 3-5 f before the click, M928 at 5 f, M931, M935; press pose = finger bend, height 0.06 -> 0.04 H, M930; pointing -> thumbs-up with an 8 px bounce and no scale, M935). Do not mix.

**2.2 WHEN the cursor enters** -> **DO** make it oversized and scale about its TIP: 1.5-2.2x (multi-cursor), 0.36 W rotated 55 deg (glossy 3D), up to 5x blurred 5 px and mostly off-frame, shrinking 5.1 -> 3.45 -> 3.0 -> 2.7 -> 2.45 -> ... -> 1.0 over ~26 f. In the first frame step it covers ~60% of its travel (a 79 px/frame = 0.06 W first step on a 1280 stage; in the oversize case 37% of x and 60% of y), then a long `M.ease.snapSettle` tail; total travel 0.5-0.9 s, with 85% done in the first ~0.7 s and a 0.5 s creep. It shrinks 15-20% as it nears a close target. -- *because* it reads as thrown at the screen and the tip stays the anchor. (M953, M956, M959, M933, M939, M942)

**2.3 WHEN the cursor travels** -> **DO** curve it and rotate its heading with the travel (heading swinging -20 -> -195 deg over a ~0.7 s loop under the card; a 20 deg clockwise lean at peak speed; tip-anchored rotation toward the target). Arcs dip well below the start (0.23 H) on the way to a distant button at peak ~80 px/frame with a one-sided 20-25 px smear (only if the film uses smear). Straight lines are only for drags. In stepped films use 2-frame steps with each step ~0.72 of the previous and x converging faster than y so the path bends. -- *because* a straight constant-speed line is the mouse-macro tell. (M914, M919, M943, M969, M918)

**2.4 WHEN the cursor reaches a target** -> **DO** park, and size the park to what the viewer must find: 2 f (0.07 s) for an obvious button, 3-5 f (0.1-0.17 s) for a switch, 0.16-0.5 s (5-15 f) when the camera must zoom onto the target, 0.3 s hover before a pose swap. Finish any camera zoom BEFORE the press. Hover states act early: a hover rim (#73C8F2) about 0.4 s before a drop; a hover square behind a trigger 5 f BEFORE the hand lands, then popup opens 6-7 f after landing. -- *because* the park gives the eye time to find the target, and early hover states prove the UI is live. (M914, M919, M931, M933, M935, M939)

**2.5 WHEN several cursors exist** -> **DO** one job each, started on different frames, with an event about every 9 f (0.3 s): one presses and drags a card, one recolours a bar twice, one clicks a heading; give each a name pill (~0.06 W x 0.04 H) and let them jump (not interpolate) across a cut. -- *because* collaboration reads as simultaneous cause and effect, and each pointer can be followed. (M953)

**2.6 WHEN the cursor leaves** -> **DO** one of: accelerate off-frame (0.04-0.06 W per frame at peak, curved, tilting 10-45 deg, edge-cropped by f+3); the whole zoomed view slides away with it (smear 20 -> 140 px, 10 f, then 3 empty frames); shrink to nothing in place in ~9 f (0.29 s); or park blurred in a layer behind (4 px) until the next beat. -- *because* an exit by acceleration clears the frame without dead time. (M914, M918, M919, M939, M942, M943)

**2.7 WHEN you build the layers** -> **DO** put the cursor (and a dragged stack) on its OWN top layer outside the camera group, scaling by its own factor (1.5x when the UI zooms 2.33x; follows camera scale in M914). Exactly one instance at a time. It rides a shrinking button during a contract. -- *because* cursor continuity keeps the "real recording" illusion and its scale stays believable. (M914, M918, M943, M969)

**2.8 WHEN the cursor enters relative to typing** -> **DO** decide by its job. If it must focus the field, enter before typing (M914: in at 1.84, typing at 2.48 s source; it rides the zoom). If its job is only "send", enter ~0.4-0.7 s (12-21 f) before the last character lands (pointer appears at 3.20 s while typing ends 3.60 s, M969) or just after (M919). -- *because* a pointer waiting around for 2 s has nothing to do and breaks the pace.

---


## 3. The click

**3.1 WHEN a click happens** -> **DO** cause then effect. Cursor press: 2 f down to 0.71-0.90 (0.81 -> 0.71), tip pushed down ~0.03 H, 3 f back to 1.0 (a 13% compression with the tip down is enough in a hero CTA; 0.75 over ~7 f for a slow one). Target reaction: 0-1 frame after the cursor minimum, to 0.63-0.81 (button 0.63 in M914; 0.76 M922; 0.80 M919/M928; 0.71 M956 held 2 f; 0.97 for a quiet close-up), the arrow glyph inside it lagging one frame. Reaction on the same frame the page responds (a card starts expanding on the press-minimum frame). -- *because* the tiny gap between cause and effect is what sells "real product". (M914, M919, M922, M928, M939, M943, M956, M959)

**3.2 WHEN the click needs weight** -> **DO** shape asymmetry on the target (the cursor itself is 2 f down, 3 f up, see 3.1): fast squeeze (`M.ease.glide`), slower release (6 f down, 10 f up at 30 fps), hold the minimum for 2 f (M956), release without overshoot (`M.ease.softLand`), OR a single small rebound to 1.05 over ~10 f (`M.ease.popOver`). At most one rebound style per film. -- *because* an asymmetric curve feels like a spring-loaded button without cartoon bounce. (M922, M956, M914)

**3.3 WHEN the response is shown** -> **DO** put it in the UI, never in a graphic on the cursor: a hard colour step on the target (green -> coral, no tween), a tint plate at ~0.25 opacity peaking at the press frame, a bar dipping 15% and recovering in ~4 f, a sheen band (25-45 px) crossing the button in 7-16 f, a glow that peaks at 35 px blur @40% about 7 f after press and decays over ~0.3 s. Variant for a "sent" state without a press: cross-colour the button over ~8 f (disc black -> #969696 -> white while the arrow goes white -> same grey, invisible at the midpoint -> black), no scale. -- *because* the click is felt in the object, not announced by decoration. (M930, M931, M953, M956, M928, M974)

**3.4 WHEN a ring is tempting** -> **DO** use none. Ripple rings appear in exactly one film (M914: a ring born ON the press frame at 0.7x button radius, outer to 1.6x then 2.4x, transparent in ~14 f). Six other films explicitly forbid them. Use rings only if the film already speaks in thin accent rings elsewhere. -- *because* a ripple is the stock "click" icon; the target's squash already says it. (M914 vs M930, M931, M939, M942, M953, M956, M959)

**3.5 WHEN you end a CTA-style click** -> **DO** cut at maximum compression or before the release: the last 7 f accelerate (button 0.947 -> 0.74, biggest step on the final frame), one frame of label smear (0.44 W wide) at the press, then cut to the next scene at max velocity; or end 0.11 s (3 f) after the pointer arrives and never show the send. -- *because* the release never happens on screen, so the action transfers to the viewer. (M931, M959, M949, M943)

---


## 4. Typing prompts

*Runtime:* `M.type` also types multi-line and syntax-highlighted code: give the host `<span class>` children and real line breaks and the caret follows the last glyph in 2D (runtime/README.md, Typing). Typed code must still be magnified to >= 0.04 H (hard gate in 1.1).

**4.1 WHEN text is typed in a UI** -> **DO** pick the rate by what the viewer must do with it:

| The viewer must... | Rate | Evidence |
|---|---|---|
| recognise "a person typed a command" | 2.8-3.4 chars/frame at 24-25 fps = ~82-85 chars/s; 68 chars in ~0.8 s, per grapheme in bursts (3/3/4/3) | M914, M919 |
| read the content | 21-24 chars/s, bursty (22 chars in 0.93 s, pauses while something else moves) | M931 |
| see a short result land | burst ~84 chars/s (21 chars in 0.25 s), ~0.5 s stall, second burst | M935 |
| watch a human author a line | ~1 char per frame (30 chars/s) with irregular 1-frame holds, ~40-45 chars/s for 40 chars in ~1 s | M928, M942, M949, M974 |
| see a field fill fast | 2-3 chars/frame (~70 chars/s) | M956 |

-- *because* too slow is boring and too regular reads as a script.

**4.2 WHEN you author the rhythm** -> **DO** write the cadence by hand: 1-frame letter bursts, 6-10 frame pauses after spaces (hold 10 f after the first word, 6 f after the second), skipped intermediate states ("Th" never shown, a two-letter word arriving as 2 letters at once, no lone letter before a pair), gaps of 0.02-0.07 s inside words, ~0.10 s before an ending letter, ~0.20 s before a space, a slower last word (a glyph every 3 f). Keep any deliberate typo. -- *because* metronomic one-character-per-frame typing is the clearest slop tell. (M949, M962, M966, M969)

**4.3 WHEN the caret appears** -> **DO** clear the placeholder, show a lone accent caret 1 f (0.04 s) before the first character, and keep it SOLID and non-blinking while typing and during result bursts. Blink only in a hold after typing, on its own clock (~0.25 s phases, independent of the typing clock; e.g. on 1.4 s, off 0.26 s, on 0.2 s). A big caret (0.008 W x 0.25 H, or a 0.06 W x 0.67 H bar that shrinks every step) may die in 1 frame instead of blinking. -- *because* the cadence tells who is typing; a blink during typing is a UI default. (M914, M919, M923, M935, M956, M968, M969)

**4.4 WHEN the line must stay framed** -> **DO** choose the anchor by text role: composed title text re-centres on every event and the carrier (dot, caret, emblem) follows its live right edge (dot +0.1 W across 18 chars, moving even on space steps); a field's text is left-anchored and the caret follows the last glyph; a numeric field grows LEFT around a stationary caret ($1, $19, $194 ... in gaps of 2-3 f). When erasing, wipe with a clip edge through the glyphs while the line slides (5 f, accelerating) or backspace one letter per step without re-centring survivors. -- *because* it reads as composing now rather than a pre-laid line being revealed. (M962, M969, M923, M968)

**4.5 WHEN the newest glyph needs life** -> **DO** show the leading 1-3 glyphs brighter or in the accent for 1 f then settle (fresh #F5E8FF -> accent, plus ~2 faint ghost glyphs at the leading edge; red for 1 f; violet -> ink over ~17 f). Wave typing: each glyph lives 14 f at 60 fps (~0.23 s), path +25 -> -24 -> 0 px (0.035 H), x slide from +15 px, colour accent -> ink; in a container wider than the frame (1.78 W) whose whole group pans (eased, fastest mid-typing) so controls arrive by pan, not by pop. -- *because* it marks the newest thing without a cursor or a wrap. (M914, M956, M974)

**4.6 WHEN the camera works during typing** -> **DO** step it: drift 1.6 -> 1.5x, then ONE-frame contraction ~0.77 mid-line so the whole input is visible, a fast `M.ease.softLand` return to canonical, then regrow ~1.13x so the send button is big for the click. For a text-only beat, hard-cut the scale (x0.42, then x1.57 of large) on the same frame the copy jumps ahead (a phrase appears at once); never zoom-tween. -- *because* stepping scale converts overflow into a committed line and the eye reads one cut, not two events. (M914, M923, M949)

**4.7 WHEN the placeholder exists** -> **DO** show it grey, clipped by the frame edge or fading in as a whole string (0.15 -> 1.0 over ~6 f); clear it in one frame before the caret appears. Never type placeholder text. (M914, M948, M974)

---
