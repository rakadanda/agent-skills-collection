# type-detail-measured.md: exact type-system, accent, counter and morph measurements

Detail for `type.md`. Rules live in type.md (§§1, 4, 6, 8, 9, 11); this file holds only the exact measurements and evidence IDs behind them. Open with `muse.read` when setting exact weights, tracking, ink, accent durations, counter step sequences, name-morph timings or hold-drift numbers.

## type.md §1 The type system — measurements with IDs

| Property | Rule | IDs |
|---|---|---|
| Family | One family for everything: the brand's own face when its site loads one (grotesk, humanist or serif); a neutral grotesque (Inter-class) is the measured default when the brand has none (the corpus is all Inter-class) | all films; brand.md §2 |
| Weight | 400 default; 350-450 on pale grounds; 450-550 headlines/names; 600 only on a wordmark; 650 only on a single word, pill or UI label; 900 only as a blurred hero-counter entrance (signature) | M930-M938 (400/450/480), M956 (650 headline), M968 (650 name), M967 (550) |
| Case | Sentence case or lowercase; keep proper nouns/abbreviations; wordmarks lowercase. No tracked-caps labels, kickers or taglines (layout.md §0) | M964, M920, M929 |
| Tracking | display -1.5% to -5.5% em (e.g. -3 px at 54 px; -2 px at 54-62 px; -1.7 px at 82 px; -6 px at 154 px); small UI normal; ident small -0.4 px | M930, M927, M967, M968, M962 |
| Ink colour | charcoal (#383837, #20201E, #5D5E5C, #171719), not pure black; pure black only on the hero figure or wordmark; white on dark | M936-M938, M947, M953, M973 |
| Secondary words | dim grey for connectives ("and" #A6A09E never turns white), light grey (#8B8F90) for subtitles | M967, M916 |
| Second face | at most one per film, as a deliberate second voice (a serif against a sans UI for one emotional line, a pixel/stepped face for a name); never a lone serif-italic accent word dropped into a sans line (a 2023 reel habit, slop.md N12). If the brand's own heading face is a serif it is the headline voice everywhere, not a second face | M914, M916, M920, M933, M953 |
| Mixed weight in a line | one signature only: heavy numeral next to regular words (N% at 16% H vs words at 7.5% H) | M955 |
| Glow | dark grounds only: soft grey glow beneath words (16 px on bright rows); stronger on the key word | M913, M917, M920 |

Evidence for type.md R1.3 (emphasis without bold): M930-M938, M962-M969.

## type.md §4 Accent colour on arrival — durations by frame clock

| Frame clock | Duration | IDs |
|---|---|---|
| 24 fps stepped | 1-2 f flash, cycling colours (each word a different flash; single-film signature, use rarely) | M966 |
| 30 fps 2-f holds | 6 f (0.20 s) accent -> white; the connective word goes grey, never white | M967 |
| 60 fps smooth | 0.28 s linear violet -> ink; per glyph | M973, M974 |
| 25-30 fps smooth | 0.13-0.33 s: grey -> black (M941 .33 s), red -> charcoal (M958 .13-.20 s), cold blue -> white (M930 .30 s), 2 f dark -> light (M938), mint 4-6 f -> white (M927) | M927, M930, M938, M941, M958 |
| Slow tint tied to a long tail | accent -> ink over 1.2 s on the last word only | M929 (last word: #177253 -> #12513D at f26 -> ink f36) |
| Luminance instead of hue | 4 stepped opacities 30/50/75/100% (grey #A9AAA0 -> #10110B), 3 f apart | M934 |

Evidence for type.md R4.2-R4.3: single-accent meaning in M913-M920, M929, M967. Typed-glyph tint examples: M956 red, M914 bright #F5E8FF with 1-2 ghosts, M966 each glyph for 1 f.

## type.md §6 Key-word emphasis — device measurements

| Device | Numbers | Metaphor/film | IDs |
|---|---|---|---|
| Selection boxes | solid rect behind a word 4-5 f each (0.13-0.17 s), one empty frame between boxes, word dims (not inverts), hard cut in and out, fired the instant the line is complete | prompt/text-selection (product mechanic) | M930 |
| Hand-drawn loop | 5 px stroke, round caps, ~9 held poses at 2-f holds on a 12 fps clock over 0.75 s, drawn from under an object, held ~0.7 s, exits as a new curl, behind text and card | editorial/hand-made | M933 |
| Reticle box | 4 thin lines drawn by travelling dashes in sequence over ~0.37 s, locked to the line's drift | technical/lock-on | M927 |
| Accent word | accent colour on the argument noun; rest in ink; or a larger size (10-40%); a different face only as the film's one deliberate second voice (§1) | any | M914, M932, M936-M938, M953 |
| Size jump | the key words enter 1.44-2x larger and converge to the line (or numerals 2x the words) | any | M947, M953, M955 |
| Gradient clipped to the glyphs | one word only | "AI" moment | M947 |

Evidence for type.md R6.2: loop starts 0.6 s after the words are readable (M933); selection boxes fire at completion (M930).

## type.md §8 Counters and numbers — step sequences and evidence

Hero-counter sequences (R8.1):
- M954: 16 values in 0.5 s, steps .75 .81 .85 1.78 1.84 .90 .88 .85 1.56 .69 .61 .95 .32 .20 .07 -> lands $100.00; edge glyphs ($ and last 0) stay ~12 px blurred while centre digits sharpen; pull back .91 -> .63 W in 0.20 s.
- M958: 2.71 -> 522.14 over 0.93 s in 23 events (3.8, 6.0, 8.8, 12.6, 18, 26, 40, 65, 94, then decaying 77, 33, 49, 23, 16, 13, 8 ... .45).
- M936: 29:08, 29:17, 29:25, 29:34, 29:42, 29:51, 30:00 in 7 f (+8.6 s per step, reads as time-lapse); size grows 0.12 -> 0.22 H over 0.4 s while colour/blur resolve (#E4E4E4 + 5 px blur -> #5C sharp -> #000 one beat after landing); hold 1.24 s; label fades up 0.2 s after it lands. 1 -> 5 counter: 1 f per digit (40 ms), size +12%/f, last digit reaches size one beat later.

Evidence notes for R8.2-R8.9:
- Skipped values (R8.2): M955 skips 2, 3, 4, 6, 7, 8, 9, 10%, 5%; ticks +1/+2 every 1-3 f for the token counter.
- Finale deceleration (R8.3): 3.1 pts/f -> 0.5 pts/f, park on 99 for 5 f, keep scaling the card through the last frame (M924).
- Round vs un-round landings (R8.4): M954, M955, M958, M923, M936.
- Proof texture shown complete (R8.5): M917, M919.
- Huge number (R8.6): final value from frame 0, size 96 -> 176 px, crisp in 0.70 s (M945).
- Comparison motion (R8.7): second figure slides left at -11, -12, -19, -30 px/f while the unit enters at -70, -62, -54 px/f (M936).
- One control, several numbers (R8.8): M923 four numbers over 50 f@60 off one handle, no overshoot.

## type.md §9 Identity and name morphs — extra timings

All rule numbers are in type.md §9. Evidence timings not repeated there: second flip outgoing word squashes away at 0.83-1.02 s (M973, R9.2); in-line identity swap letters at 3.42/3.46/3.54/3.63 s (M916, R9.3).

## type.md §11 No dead frame — drift numbers

- Lateral drift: -88 px = 6.9% W over 1.1 s (M921), 0.01 W per 0.44 s (M914), ~0.02 W over a 1 s hold (M920), 1.1-1.5 px/f@24 (M920).
- Shrink: -9% in 0.63 s (M953), 0.55 -> 0.53 W in 1 s (M947), 5-10% per second as a default; big word slow shrink 18% in 0.6 s, then accelerate (M937).
- Vertical creep: 0.02 H over a 1.24 s hold (M936); parallax drift 0.07 W/s on a ground (M964).
- Last frames before a cut: accelerate 2-5x (7 -> 14 px/f in the last 2 f, M921; 13.7 -> 95 px/f over the last 8 f, M929).
- Alive under a hold (R11.2): token counter 69 -> 119 across 1.87 s (M955), rotating dial ~14 deg/s (M936).
- Static holds after payoff (R11.3): 0.67 s on a name lockup (M968), headline 0.67 s with a solid caret (M969).
