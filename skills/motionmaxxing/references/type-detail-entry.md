# type-detail-entry.md: measured entry, exit and reading-time evidence

Detail for `type.md`. Rules live in type.md (§§2, 3, 5, 10, 12); this file holds only the measured evidence behind them. Open with `muse.read` when you need exact per-moment numbers, kernels, offsets or holds.

Conventions as in type.md: time `s (f@30)`, sizes % of H, IDs M913-M974, PRACTICE = extrapolation.

## type.md §2.1 Onset cadence — evidence IDs

| Situation | Gap s (f@30) | Pattern | IDs |
|---|---|---|---|
| Fast hook, inside a phrase | 0.07-0.12 (2-4) | steady or accelerating | M947 (.03/.04/.06/.07, loosening), M956 (.06-.10), M920 (.13/.08/.09), M938 (.12/.08/.12) |
| Standard headline | 0.12-0.20 (4-6) | accelerating toward the end | M936 (.20/.20/.12/.12), M921 (.10-.12), M941 (.17), M929 (.17/.27/.27), M967 (.13/.20), M914 (.20/.16) |
| Voice-led, thoughtful | 0.25-0.40 (8-12) | irregular | M964 (.33-.38), M927 (.57 then .23), M958 (.27/.16/.17), M917 (first words .50/.42, later words .12) |
| Before the payoff/stinger word | 1.5-2x the base gap (e.g. 10 f@60 = 0.17 s vs 6-7 f = 0.10-0.12 s) | one longer gap | M921 |
| 1 word per 2 f when stacking identical-role words | 0.067 (2) | drum | M955 |
| Listed items one after another (rows tied to voice) | 0.7-1.0 | on the spoken word | M925 |

Evidence for type.md R2.1-R2.3: voice-led onsets M925 rows at 0.07/0.83/1.74/2.74 s, M967 words at .07/.33/.47 then 2.33/2.47/2.67; M926 wordmark reveal completes 0.16 s before the spoken name. Non-uniform gaps in M921/M936/M947. Constant 10 f = 0.333 s, four cuts in a row, M962.

## type.md §2.2 Entry offsets and curves — per-moment numbers

- Vertical rise: M941 .07 H, M967 .03-.04 H, M958 .10 -> .04 -> .03 H as the line speeds up; big rise M929: 173 px, shrinking per word 24/18/13/13% H; M938 .16/.13/.13/.07 H.
- Horizontal: 0.03 W to the entry side or 16-35 px (M920 +35/+12/+4/0 px over 3 f; M964 16 px; M936 pops right of slot then slides left).
- Curve: 59% of travel in 5 f (0.17 s), 80% by 10 f, 91% by 16 f, tail 0.4-1.2 s (M929), or decay 0.6-0.72 per frame = 90% in 5 f@24 (M964, M969).
- Re-centring sequence (R2.5): M921 extra gap 18 -> 13 -> 9 -> 5 -> -2 px; final stinger word +32 -> 21 -> 13 -> 9 over 25 f.

## type.md §3 Entry mechanics — measured examples

### 3.1 Rise with smear
- M929 @30: onset gaps 5/8/8 f; vertical smear kernel 20/14/15/10 px -> 4 -> 2 -> 0 in 3 f, plus gaussian 2 -> 0.7 -> 0.25 -> 0 over 6 f, down-trail copies at .22/.12/.06 opacity; RGB split (cyan/yellow/blue, +-10 px) on the first word only, f0-f9; flat rectangles step every 2 f for glitch (0-0.37 s).
- M938 @25: rise .16/.13/.13/.07 H, grey #BFBFBF -> #808180 -> #353635 in 2 f, settle ~15 f (0.6 s). M941: rise 0.67 s, grey #B8B8B8 + 1.5 px blur -> black in 0.33 s, 5 f stagger.

### 3.2 Pop whole with x-decay
- M964 @24: whole word on one frame, offset 16 px to the entry side, x decays x0.6/frame, line slides left so the group stays centred.
- M936 @25: 1-frame pop right of slot, decelerates left on its own track (first step ~33 px/f for the biggest), colour ramp dark -> light across the line (#3A3A38 ... #969795) so later words fade "into the future".
- M920 @24: start +0.03 W right, 24-30 px horizontal smear on f1 (strongest on the longest word), row drifts left 1.1-1.5 px/f while held. M917: 10-20 px horizontal smear, slides 14-30 px left, sharp in ~5 f, earlier words shoved left.
- M921 @60: 1-frame hard cut with zero smear, +18/+32 px extra gap, the whole phrase leaning left (-88 px = 6.9% W over 1.1 s).

### 3.3 Start oversized, shrink
- M947: first word 0.39 H (ink .58 W), 6 px blur -> 0.09 H in 0.30 s (about 86% of the shrink in the first 8 f, tail 0.27 s); the second phrase lands at about 2x frame width (0.33 H ink), .90 W -> .66 -> .49 -> .45 W -> settled 0.09 H over ~0.4 s. M953: red words 1.44x converge to one line in 0.5 s, then keep shrinking -9% in 0.63 s. M917: first word 1.94x, pink -> white, 1.94 -> 1.31 (0.27 s) -> 1.025 (0.56 s) -> 1.0 (0.73 s). M968: typed word cap 0.49 H -> 0.33 H step by step. M937: thesis word .91 W then collapses (type.md §11.1).
- Reverse variant: M967 act-two words enter small (0.73 scale, accent colour) and grow to 1.0 white in 0.2-0.33 s (about each word's own slot centre), after an act-one squeeze and hard cut.

### 3.4 Blur-resolve in place
- M920 @24 (CTA): opacity .12 -> .3 -> .65 -> .9 -> 1, blur 8 -> 6 -> 4 -> 1.5 -> 0 px, 4 f each = 0.17 s per word, words back-to-back, no motion.
- M919 @24 (status): per word 12 px blur, 0.1 opacity -> sharp in 4 f, back-to-back. M916: subtitle words from dark blur, 0.09-0.13 s each. M936: second phrase 0.9 opacity, ~5 px blur, sharp within 4 f while sliding left; the unit label fades up from 0.12/5 px over 0.28 s with no slide. M956: header 0.08 -> 1 opacity, blur 5 -> 0 over 0.33 s while sliding down. M955/M958: pale coral + 2.5-4 px blur -> black in 0.10-0.20 s.

### 3.5 Per-glyph variety inside one line
- M930: first word glyph by glyph (about 1 glyph/f, blur 10 -> 1.2 px in 0.27 s, cold blue -> white in 0.30 s), each glyph on its own slide, lift or jump path; second word whole with 45 px blur; third as scattered fragments (not sequential) whole by 0.17 s later.
- M927: one word as a scrambled glyph flash (1 glyph per f in the accent, white in ~0.2 s). M916: letter roll (each glyph blurs-and-drops 0.03 H for 2 f, 0.08 s apart). M947: an 11-letter word assembles out of order in 0.23 s, letters contracting inward. M937: a 10-letter final word appears 4 letters at once, then +1 letter per 3 f, left-anchored in its final centred slot.

### 3.6 Hard step, zero ramp
- M921: 1-frame cuts, no opacity ramp, no smear, drift continues through the hold; energy comes from plates behind the type.

### 3.7 Wave typing per glyph
- M974 @60: each glyph lives 14 f (0.23 s): opacity 0 -> 1 in 0.05 s; vertical offset +25, +24, +21, +14, +7, -2, -12, -24 (peak at age 7 f = 0.117 s), then -18, -12, -6, 0 (age 11), +2, 0 (age 14); x slides in from +15 px over 12 f; colour #7655CE -> ink in 17 f; amplitude 0.035 H; no blur, no cursor; onsets ~45 chars/s for the first 27 glyphs, then slowing to 2-4 f per glyph.

### 3.8 Colour sweep through glyphs
- M967: recolour band of 4-5 glyphs, 2 glyphs per 2 f, repeating 1.27 s later while the line shrinks. M920: a 130 px band at 55 px/f, period 0.708 s. M919: two shimmer sweeps of a masked brighter copy, band .23 W, 0.42 s each, 0.21 s gap.

### 3.9 Fixed slots vs re-centring — evidence IDs

| Choose | When | IDs |
|---|---|---|
| Re-centre the line on every new word | 2-5 words, centred, the line is "being said"; baseline wave allowed (M947 first word walks .42 -> .24) | M921, M947, M962, M964 |
| Fixed slots, no re-centring | Later elements depend on geometry: selection boxes, loops, reticles, a gap that opens for a badge, survivor words after a drop-out, lines longer than 6 words | M914 (survivors stay put), M934 (6 words, 3 f apart), M956 line 2 starts at final x, M967 (each word scales about its slot centre), M937 |
| Left-anchored, grows rightward | Typed UI text | M937, M969 UI field |
| Right-aligned around a still caret | A numeric field | M923 |

## type.md §5 Phrase replacement — timings and exit table

Evidence for R5.1-R5.3: M938 in 0.00/.12/.20/.32 s, out 1.00/1.04/1.08/1.12 s, next phrase entering 1.16-1.60 s. M914 drops at .84 s and .88 s, new words at .92/1.08/1.24 s. Hard swaps: M920 at 1.67 s, M929 at f51 after a wind-up. Fade evidence (R5.4): M958 90% -> 5% over 9 f while phrases push out and badges grow.

| Exit | Numbers | When | IDs |
|---|---|---|---|
| Hard vanish in steps | words 2 f apart (1.42/1.50/1.58 s @24) | short phrase, crisp grammar | M964, M914 |
| Clip-edge wipe | a clip edge sweeps L->R through the glyphs (cutting mid-glyph) while the group slides the same way, 5 f, accelerating (clip fraction .94/.87/.76/.33/.23/0) | removing a typed line | M962 |
| Wind-up then hard replace | nudge right 0 -> 95 px (7.4% W), scaleX 1 -> .923, last 8 f accelerating 13.7 -> 95 px/f, 24 px smear, replace on f51; or lean-out 7 -> 14 px/f in the last 2 f | line pulled out before the cut | M929, M921 |
| Shrink into centre | .55 W -> .28 W -> gone in 0.24 s | oversize/central words | M947 |
| Centre-outward mask wipe | first word erases from its right, second word from its left | two-part phrase | M947 |
| Scramble + hard switch | glyphs rotate +-12 deg -> 39 deg, recolour grey, hard switch | letter ring becoming a title | M947 |
| Staged L->R fade | 4-5 f per word, blur up to 8 px on the last two, 0.56 s total | phrase before a number | M936 |
| Drift up + fade | line drifts up 26-42 px accelerating, line 1 fades #93958A, #C2C3B8, gone; line 2 stays black | claim line before a hard end | M934, M938 |
| Two soft masks | erase front L->R runs ahead of the reveal front by ~0.1 s; leading edge 25-45 px | question -> name | M926 |
| Backspace one letter per 2 f | R->L, remaining letters do not re-centre | brand name erased as a mark transforms | M968 |
| Fade to black (last phrase only) | linear 10 f, one fully black frame | before an avatar-built lockup | M920 |

## type.md §10 Reading time — observed holds

Fully assembled to departure, and total life:

| Words / chars | Assembly s | Full hold s | Life s | IDs |
|---|---|---|---|---|
| 3 w / 18 | 0.22 | 0.92 | 1.13 | M921 |
| 4 w / 15 | 0.36 | 0.48 | 0.84 | M914 phrase 1 |
| 3 w / 16 | 0.32 | 0.60 | 0.92 | M914 phrase 2 |
| 4 w / 19 | 0.70 | 0.50 | 1.70 (incl. 0.5 s wind-up) | M929 |
| 5 w / 26 | 0.30 | 1.00 | 1.34 | M920 phrase 1 |
| 4 w / 20 | 0.29 | 0.83 | ~1.1 (+0.42 s fade) | M920 phrase 2 |
| 3 w / 14 | 0.71 | 0.42-0.71 | 1.42 | M964 |
| 2 w / 14 | 0.44 | 1.00 | 1.44 | M938 |
| 3 w / 20 | 0.83 | 1.00 | 1.9 | M941 |
| 5 w / ~28 | 0.64 | ~0.45 | ~1.1 | M936 |
| 6 w, 2 lines | 0.75 | 1.66 | 2.4 | M934 |
| 8 w, 2 lines | n/a | ~2.0 | n/a | M933 |
| single number | 0.70 | 0.47-1.24 | n/a | M945, M936 |
| list of 8 lines | n/a | 0.8 | n/a | M939 |

Evidence for R10.2: M929 phrase A 1.7 s, phrase B 1.5 s, icon 0.8 s, wordmark 1.44 s; phrase B hold only 0.17 s where the same sentence continues.

## type.md §12 Decision table — full rows with evidence IDs

| If the line is... | Use | Timing | IDs |
|---|---|---|---|
| The first word of the film / the thesis noun | start oversized, shrink (3.3) | 33% H, .91 W, 0.30 s to land, then slow shrink | M937, M947 |
| A spoken hook sentence, 3-6 words | pop whole + x-decay (3.2), re-centred | 0.07-0.20 s gaps, accelerate | M920, M936, M964 |
| A calm 3-5 word headline | rise (3.1) | 0.12-0.27 s gaps, offsets shrink | M929, M938, M941 |
| A technical/fintech statement | hard step (3.6) with drifting phrase and busy background | 0.10-0.12 s gaps | M921 |
| A status/log line of an agent | blur-resolve per word (3.4) + shimmer (3.8) | 4 f per word | M919 |
| CTA words | blur-resolve in place (3.4) | 0.17 s per word | M920 |
| A second phrase meant as a reply | change axis: first rises, second slides in from the right with 3 f anticipation | peak 3.2% W/f | M929 |
| A claim with one key noun | accent colour or loop/box (6) | box 4-5 f; loop 0.75 s | M930, M933, M936 |
| A prompt in a UI | typing (7): content 14-30 cps, long/result 70-85 cps | caret 0.04 s early | M914, M919, M949 |
| A very long prompt in a wider-than-frame box | wave typing (3.7) + pan | ~45 cps | M974 |
| A hero number | per-frame decaying steps (8.1), growth + sharpen | 0.5-0.9 s, hold 1.24 s | M936, M954 |
| A huge number (1,000,000) | pixel/ASCII resolve L->R (8.6) | 0.70 s, hold 0.47 s | M945 |
| A name that changes | per-glyph flip with fixed anchor (9) | 0.033-0.04 s per glyph | M973 |
| A word that differs inside a line | per-glyph or scattered fragments (3.5) | ~1 glyph/f | M930, M927 |
| A two-act headline | squeeze old act (scale .98 -> .91 -> .74 -> .30 over 4 steps, +-1 px strip jitter 0.4 s), hard cut, new bigger words from 0.73 scale in accent | gaps 4 then 6 f | M967 |
| A line that must leave | exit faster than entry (5), overlap 2 f | 3-4 f per word | M938 |
| A list tied to voice | whole word + icon, 3 f slide 12 px, onset on the spoken word | 0.7-1.0 s apart | M925 |
