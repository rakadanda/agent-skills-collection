# type-detail-checklist.md: typing evidence and slop tells for type

Detail for `type.md`. Rules live in type.md (§7 and the short slop list); this file holds the typing evidence and the full slop table. Open with `muse.read` before a typing/UI-text pass or a final slop check on type and copy.

## type.md §7 Headline typing versus prompt typing — speeds with IDs

| Typing class | Speed | Where | IDs |
|---|---|---|---|
| Content the viewer must read | 14-30 chars/s, 1 char/f with 1-f holds, irregular | prompt, ident title | M928 (30), M931 (21-24), M949 (about 20), M962 (14 with pauses), M969 headline (1 char per 2-4 f) |
| Long prompt / result / status where reading is not the point | 70-85 chars/s in bursts of 3-6 chars/f | UI field | M914 (3.4 chars/f, 85/s), M919 (3.4/f), M935 (84/s result), M956 (70/s), M969 UI (~37/s) |
| Wave typing | ~45/s start, slowing at the end | box wider than frame | M974 |

Evidence notes for type.md R7.1-R7.7:
- Ident signature (R7.1): brand name typed as an ident in M962, M968; headline examples for whole-word pops M920, M936, M964, M934.
- Hand-authored rhythm (R7.2): 6-10 f pause after a space — first word + space held 10 f, first three words + space held 6 f at 30 fps (M962); skipped states in M949, M965, M969; slower last word, letters every 3 f after fast whole words (M966, M969).
- Caret behaviour (R7.3): shown 0.04 s before first character, kept on last glyph (M914); M949 jumps with each glyph and exits in 1 f; M956 and M935 steady 2 px; M923 stationary with the value growing to its left; idle blink windows on their own clock (M914 [2.44-3.44), [3.76-3.96), [4.24-4.52); M969 UI caret); omitted for result fields (M928, M942).
- Centred typed lines (R7.4): M962 dot steps +0.10 W across 18 chars, even on space-only steps; M969 caret derives x from live text; M949 line slides left, accelerating .006 -> .027 W per step.
- Growing typed UI (R7.5): M914 camera 1.6x -> 1.5x drift, one-frame x0.77 contraction at 2.84 s, regrow to 1.13x for the click; M949 multi-word tail appears at once with hard-cut scale.
- Shipped typos (R7.6): kept from source in M917-M919, M949, M956, M959.
- Prompt ending (R7.7): no final period (M919); hold 1.38-2.1 s with blinking caret (M919); M935 steady caret 0.5 s then it vanishes.

## Slop tells for type — full table

| An AI default would | A designer does |
|---|---|
| Fade every word in (opacity 0 -> 1), then fade out | Hard step, rise with a 5 f head and long tail, or blur-resolve; exit by motion |
| Type the headline letter by letter with a blinking caret (and justify it as "the film is about typing") | Whole words in speech rhythm; letters appear one at a time only in the product's own input field, with authored bursts and pauses after spaces (type.md §0.4) |
| Set the word and nothing more | Act out the meaning on the one or two words that matter: slice, widen, tighten, leave all but one (type.md §0.1) |
| Write launch copy: "Not just X. It's Y.", one-word triplets, "Meet X", "seamless", "the future of" | Write the way the brand speaks, then cut half; a sentence with a full stop and one aside; the feature introduced where the user meets it (type.md §0.3) |
| Centre one line after another on flat grounds, each held | Centred lines only when paced to speech with a fixed position and a second visual voice moving; otherwise a split phrase or a line the product performs inside |
| A giant cropped word as the opening of every film | One arrival from oversize, once, with a cause; scale spent once and the ending smaller |
| Tracked small caps for brand names, kickers and taglines | Sentence case at role size; no labels (layout.md §0) |
| Constant 0.1 s per word | Gaps follow speech: 5,5,3,3 f; 10 f before the stinger; slower last word |
| Centre every line and hold it still | Lean/drift 1-2%/s, accelerate before the cut, something alive under it |
| Bounce/overshoot every pop | No overshoot; 80-90% in the first 8-10 f |
| Bold for emphasis | Size, one accent word, a second face, or one device (box/loop/reticle) |
| New accent colour per line | One accent, 0.13-0.28 s on arrival, decays to ink |
| Smooth count-up to a round number | Per-frame decaying steps, skipped values, round hero vs un-round data, growth + sharpen |
| Ease digits between values | Discrete frames; ease the cadence, not the digit |
| Crossfade one name to another | Per-glyph flip with hairline squash and fixed anchor, or two soft masks |
| Hold every phrase 2 s regardless | 0.45 s floor, 0.2 s per word, 1.7-2 s only for 6-8 words |
| Re-centre survivors after a delete | Survivors stay put; new words append (backspace-retype metaphor) |
| Mix smear on some lines and hard steps on others | One grammar per film, one clock per film |
| Leave typos as style | Proof the copy |
