# motion-detail-entry-exit.md: entry/exit examples and start-oversize table

Detail file for `motion.md` §3. Open with `muse.read` when you need the full channel/exit tables with M-IDs, or the start-oversize numbers per object. `motion.md` keeps the rules (R3.1-R3.7) in short form.

## 3. Entry and exit grammar

### 3.1 Entries

An entry spends **two or more decaying channels at once**, never opacity alone. Order of use in MEAS: transform moves 71% of entries, blur-in 8%, opacity-only 12%, hard cut 16%.

| Channel | Start state | Decays over | IDs |
|---|---|---|---|
| Offset, words/lines | 0.03-0.07 H below the slot (20-50 px) or 0.03 W beside it, +14-46 px to the entry side; hero first word 0.10-0.24 H, shrinking per word (24/18/13/13% H) | 12-15 f; tail 0.4-0.6 s | M941, M938, M958, M929, M920, M917, M955 |
| Offset, cards/panels | rise from below the frame 0.6 H; slide 0.14 W; already mid-open at frame 0 | 62-72% in the first 4 f | M916, M913, M933 |
| Scale | oversize start (see 3.3) or 0.46-0.75x of rest for identity-bearing objects | 8-30 f | M929, M947, M968, M967 |
| Blur | 3-6 px type, 8-12 px status words, 12-17 px hero counter, 18 px logo | 4-8 f | M919, M920, M954, M968 |
| Smear | directional, frame 0-1 only (see section 4) | 3-4 f | M916, M929 |
| Colour | accent tint -> ink | 4-17 f (6 f at 30 fps, 0.28 s at 60) | M967, M974, M966 |
| Opacity | 0.12-0.3 -> 1 | 4-6 f | M920, M919 |

**R3.1** WHEN anything enters -> DO start the beat already in progress on frame 0 (a card mid-open, a word half-risen, a hand at speed) and cut onto it -- *because* the first frame of the clip carries the momentum of the previous one (M933, M934, M938, M914, M918).
**R3.2** WHEN an item pops in whole -> DO give it a 1-f reveal of its final form with a small settle (3-10% over 7-14 f) rather than a morph -- *because* a hard cut into ~90% of the final state then a settle reads as engineered (M962, M964).
**R3.3** WHEN several entries share a beat -> DO give each a different offset size and ease tail (fan that closes), not one shared curve -- *because* different decays read as separate bodies (M937 words, M938).

### 3.2 Exits

| Exit type | Mechanics | Use when | IDs |
|---|---|---|---|
| Accelerate off-frame | ease-in 6-10 f, 17 -> 111 px/f; object stays sharp, only the label may smear | the element is "thrown away" | M920, M919, M914 |
| Shrink into the centre | scale to ~0.3 with ease-in 4 steps/0.24 s, strips jittered +-1 px for the last 0.4 s | the old act collapses before a hard cut | M947, M967 |
| Clip / mask wipe through glyphs | clip edge sweeps through the line in 5 f, accelerating, while the line slides the same way | text leaves | M962, M947 |
| Words out one frame apart | 1 f apart, 3-4 f each, up 0.07 H and grey; overlap the next entrance by ~2 f | phrase replaced | M938 |
| Dissolve to cells or strips | real cells, stepped coverage | the thing becomes the next scene | transitions.md |
| Hard cut off | 1 f; 25% of exits | state change | MEAS |
| Single-object fade | linear 10 f or stepped 4-5 f | one object only (a line, a last phrase), never between scenes | M920, M934, M938 |

**R3.4** WHEN an element is removed -> DO let it exit by moving (60% of exits) or by one hard frame, and give the exit ~3-4 f when it is a word (exits are faster than entrances) -- *because* a fade leaves a ghost that the eye has to wait out (MEAS; M938).
**R3.5** WHEN a drawn highlight or stroke leaves -> DO exit with NEW motion (the tail pushes out, curls to a smaller arc), not the entry reversed -- *because* reversed motion reads as an undo (M933).

### 3.3 Start oversized and come down

| Object | Start | Rest | Time and shape | IDs |
|---|---|---|---|---|
| Logo/wordmark sign-off | 3.5-3.75x (ink wider than the frame) | 1.0, then creep to 0.57-0.93 | 39% of drop in frame 1, 86% by 6 f, 1.0 at ~20 f (0.67 s) | M929, M932 |
| Brand mark (calm) | 1.86x | 1.0 | 48% in 0.13 s, 67% by 0.33 s, last 0.5% over 2 s | M959 |
| Logo plate | scaleX 1.46 | 1.0 | excess x0.72 per frame@24, 90% in 0.25 s | M965 |
| Logo emblem | 0.28 W, 18 px blur | 0.10 W | excess halves every 2 f, blur 18 -> 0 | M968 |
| Opening word | 0.39 H / 0.58 W ink | 0.09 H | 0.30 s strong ease-out; ~86% of the shrink in 0.13 s | M947 |
| Thesis word | 0.91 W ink, 0.33 H | slow shrink 18% in 0.6 s, then accelerate | then blur 0 -> 18 px | M937 |
| First kinetic word | 1.94x, accent tint | 1.0 | 1.94 -> 1.31 at 0.30 s -> 1.0 at 0.67 s | M917 |
| Cursor | 1.5-2.2x (name-pill cursors), 0.36 W (glossy), **5.1x** mostly off-frame and blurred | 1.0 | scaled about the TIP; 60% of travel in step 1, creep 0.5-0.9 s | M953, M956, M959 |
| Camera on a UI fragment | 3.3x (card), 1.4-1.6x (modal, card), 4.39x (button zoom), 2.5x (grid) | 1.0 | one-frame snaps + tail; or two surges | M913, M914, M918, M919, M937 |
| Logo grid / tiles | 2.5x, tiles are giant cropped squares | 0.875 | two surges, near-stall between | M937 |

**R3.6** WHEN an object with identity (logo, word, cursor, card, mark) enters -> DO start it at 1.4-5x and scale **down** to rest, never grow it from zero, never fade it up -- *because* "arrives from the camera" reads as authority and makes the hit without a bounce (M929, M932, M947, M959, M968).
**R3.6b** WHEN you apply R3.6 -> DO read it as a rule about *arrival* (the thing decelerates in from oversize, never grows from zero), not as a recipe for a giant cropped first word or a logo that crashes in at every end. Spend scale once per film and let the ending get smaller (director.md section 6); a calm brand's logo may arrive at 1.1x with a long ease (close.md C4) -- *because* "start big" repeated in every beat is a house style, and an arrival that is always the same size says nothing.
**R3.7** WHEN the rule seems to fail -> DO allow growth from small only in these cases: items in a 1-f-apart cascade (13 tiles 0 -> 1.12 -> 1.0 in place, M918), a growing object that IS the next scene (bead 0.04 W -> disk 17x, M922; dot -> disc 0.33 H, M962), a loader dot -> QR (M954), and identity objects that start no smaller than ~0.30-0.60x (cards 0.30, button 0.60, disc 0.46: M967, M959, M945) -- *because* in each the growth is the content.
