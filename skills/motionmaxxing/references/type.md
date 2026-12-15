# type.md: kinetic typography

See also: layout.md §4 (sizes by role), §0 (no labels/kickers); motion.md (eases, smear, clocks); ui-demo.md (typing in UI); close.md (wordmark endings); sound-sync.md (words to voice); idea.md (metaphor bank); judgment.md (scale is intonation); slop.md (copy/type patterns).

How words enter, hold, change and leave, measured from 53 moments (M913-M974). Placement/sizes: layout.md. Endings: close.md. Exact per-moment numbers: detail files under Detail Files.

Conventions. Time `s (f@30)` (1 f = 0.033 s; 2 f = 0.067; 3 f = 0.10; 5 f = 0.167; 6 f = 0.20; 10 f = 0.33). Source fps differ (24/25/29.97/30/60), numbers converted. Sizes % of H. **WHEN** -> **DO** -- *because* effect. PRACTICE = extrapolation not in sample.

---

## 0. Meaning on the word, and voice of the copy

Mechanics (§§1-12) decide how words move; this section decides what a word should *do*.

### 0.1 Act out the meaning

**WHEN** a key word has physical meaning **DO** act it out on the type, so it is understood before it is finished reading **because** a word that does what it says needs no explanation and cannot be mistaken for a slide. Borrow the reasoning, not the look: a bar slices "splitting" in two; "with leverage" widens its letter-spacing; "more expensive" tightens; "heavier" sags; in "we draw attention to something important" every word leaves except "important"; a word too big for the frame, panned across; the product performs *inside* the sentence (toggle replaces "complete" and flips to DONE; prompt box opens between headline words; cursor drags a misplaced word home). Use the film's one grammar/clock (director.md §4), for the one or two words that matter (importance budget, director.md §0).

**WHEN** the line names an abstract thing (users, privacy, speed, "top 1%") **DO** make it countable/watchable (100 identical dots dimming to one; coin scanned into dots; grid flowing past) **because** a counted quantity is believed; a bigger number is not. Bank and use-each-once: idea.md.

**WHEN** the claim is a consequence **DO** show the consequence on/beside the type (threshold crossed, notification fires), not write the claim large (ui-demo.md).

### 0.2 Statement lines

**WHEN** centred on one line **DO** pace to speech, fix position (layout.md R1.1), keep a second visual voice (product/object/cursor) moving behind/beside it **because** a centred line works only as a spoken beat. Centred line after centred line on flat ground, each held, is a slide deck. Never title + sub-line + kicker (layout.md §0). Scale is intonation: smallest line can be the aside ("(this is a big one)"), biggest is the word said loudest; spend giant size once, end smaller.

### 0.3 Voice of the copy

**WHEN** writing any on-screen line **DO** write it as the brand speaks (brand.md §0.5 "voice"), then cut half **because** copy was often the best part of AI-made films; protect it. Sentence case + full stop reads as a person ("It's done."); Title Case Benefit Lists read as template. An aside, parenthesis or small joke is allowed in brand voice. Real UI text beats marketing text: introduce a feature *where the user meets it* (new tab typing itself into real nav; camera pushing into real "Share" until it is the headline). Use the brand's official line verbatim when one exists.

**Copy tells** (rewrite or delete): "Not just X. It's Y." / "More than X, it's Y."; one-word triplets ("Faster. Smarter. Yours.") and benefit trios; "Unlock your potential", "Meet X", "Introducing the future of", "superpowers", "seamless", "effortless", "reimagined", "all-in-one"; on-screen disclaimers/apologies ("illustrative", "fan-made"); pun chains on the brand name or its dictionary meaning as headline; invented numbers/users/testimonials; any line pasteable into another launch film unchanged.

### 0.4 Headline typing is banned

**WHEN** a headline/claim/opening appears **DO** use whole words on speech rhythm (§§2-3); letter-by-letter typing with caret is only for the product's **own input field**. No narrative exception: a test film typed its opening headline ("typed, because the film is about typing; the caret dies"), justified it in its storyboard, and was rejected as slop. If the product is typed into, type *its* field inside its UI (slop.md Part 1b; §7).

---

## 1. The type system

- **Family:** one family: brand's own face if its site loads one; else neutral grotesque, Inter-class (corpus default).
- **Weight:** 400 default; 350-450 pale grounds; 450-550 headlines/names; 600 wordmark only; 650 single word/pill/UI label only; 900 blurred hero-counter signature only. Exact ID ranges: type-detail-measured.md.
- **Case:** sentence/lowercase; keep proper nouns/abbreviations; wordmarks lowercase. No tracked-caps labels/kickers/taglines.
- **Tracking:** display -1.5% to -5.5% em; small UI normal; ident -0.4 px. Exact px: type-detail-measured.md.
- **Ink:** charcoal (#383837, #20201E, #5D5E5C, #171719), not pure black; pure black only hero figure/wordmark; white on dark.
- **Secondary:** dim grey connectives ("and" #A6A09E never turns white); light grey (#8B8F90) subtitles.
- **Second face:** at most one, deliberate (serif vs sans UI for one emotional line; pixel/stepped for a name); never a lone serif-italic accent in a sans line (slop.md N12). A brand serif heading face is the headline voice everywhere, not a second face.
- **Mixed weight:** one signature only: heavy numeral beside regular words (N% 16% H vs words 7.5% H).
- **Glow:** dark grounds only, soft grey beneath words, stronger on key word.

**R1.1** One motion grammar per film (smear or crisp steps, §3.6), held -- mixed grammars look like different authors (motion.md R4.1/R4.2).
**R1.2** One clock per moment; type quantised with the rest (even frames in on-twos) -- mixed rates read as bug (motion.md R5.1/R5.2).
**R1.3** Emphasis without bold: size, colour on one word, or second face (§6) -- bold reads as template.

## 2. Whole-word builds

### 2.1 Onset cadence

| Situation | Gap s (f@30) | Pattern |
|---|---|---|
| Fast hook, inside a phrase | 0.07-0.12 (2-4) | steady/accelerating |
| Standard headline | 0.12-0.20 (4-6) | accelerating to end |
| Voice-led, thoughtful | 0.25-0.40 (8-12) | irregular |
| Before payoff/stinger word | 1.5-2x base gap | one longer gap |
| Stacking identical-role words, 1 word/2 f | 0.067 (2) | drum |
| Listed items tied to voice | 0.7-1.0 | on spoken word |

**R2.1** Set each onset on the spoken syllable; gaps like speech: accelerate (5,5,3,3 f@25) or slow on last word (4 then 6 f@30) -- viewer hears a list being formed.
**R2.2** No voice: base 0.07-0.12 s hook / 0.12-0.20 s standard, +-40% jitter, never constant -- metronome reads as template (PRACTICE).
**R2.3** Technical ident only: constant 10 f = 0.333 s, four cuts -- constant cadence is the music grid.

### 2.2 Entry offsets and curves

**R2.4** Word enters offset, decelerates (`M.ease.softLand`; hero first word `M.ease.snapSettle`), no overshoot, no opacity ramp: vertical rise 0.03-0.07 H (up to 24% H big rise), shrinking per word; horizontal 0.03 W or 16-35 px; curve 59% travel in 5 f, 80% by 10 f, 91% by 16 f, tail 0.4-1.2 s (or decay 0.6-0.72/frame) -- fast head gives energy, long tail keeps line alive. Per-moment numbers: type-detail-entry.md.
**R2.5** Word added to held line: either re-centre each time (+12 to +32 px extra gap closing 50% in ~7 f) or fixed final slots, never re-centre -- re-centring breathes; fixed slots keep boxes/loops/badges aligned (§3.9).
**R2.6** Fade only inside blur-resolve (§3.4), exit paired with motion (§5), or last phrase to black (10 f linear) -- plain opacity 0->1 is slideware. Not a ban: calm brand voice, dissolve that *is* the meaning (privacy/forgetting), or real focus-pull blur may fade (slop.md Part 1b).

## 3. Entry mechanics

Full kernels/smear/ramps: type-detail-entry.md. Selector: §12.

- **3.1 Rise with smear.** Rise 0.03-0.16 H, vertical smear, grey->ink ramp, settle ~0.6 s. For 3-5 distinct words, building/adding sense, light/neutral ground, smear or calm stepped grammar.
- **3.2 Pop whole, x-decay.** Whole word one frame, offset 16 px / +0.03 W, x decays ~0.6/frame, group slides left to stay centred; optional 10-30 px horizontal smear. For spoken sentences (voice-led hook, claims) -- pop is the speech beat. Smear only in smear grammar.
- **3.3 Oversized, shrink.** Runtime: `M.words(..., { words: (i, w) => (i === last ? { dist: 160, scale: 1.4 } : null) })` (runtime/README.md, Words). Thesis/first word enters oversized (1.44x-1.94x in M953/M917; M947 first word 0.39 H collapsing to 0.09 H in 0.30 s), converges 0.3-0.73 s, ~86% shrink in first 8 f, no bounce; reverse: small accent words (0.73) grow to 1.0 white in 0.2-0.33 s. For first word/thesis/payoff, once. Not a giant cropped word opening every film (slop.md N15); give it a cause/surface, spend scale once, end smaller.
- **3.4 Blur-resolve in place.** Opacity/blur resolve, no motion (e.g. .12->1, 8->0 px, 4 f/word = 0.17 s/word; variants 0.09-0.33 s). For fixed layout/camera-moving text, status/log lines, CTA, secondary text.
- **3.5 Per-glyph variety.** One word differs: glyph-by-glyph (~1/f), scrambled flash, letter roll (blur-drop 0.03 H, 2 f, 0.08 s apart), out-of-order assembly, scattered fragments. For the claim word/proper noun, or to break repeated word-pops in a long film. Rarely.
- **3.6 Hard step, zero ramp.** 1-frame cuts, no ramp/smear, drift continues; energy from plates behind. Crisp-step/fintech/technical, very short holds.
- **3.7 Wave typing.** Per glyph ~14 f (0.23 s) vertical wave (0.035 H, peak age 7 f), x slide-in, colour resolve, no blur/caret; ~45 chars/s slowing. Long prompt in wider-than-frame container, UI panning as one group. Curve: type-detail-entry.md.
- **3.8 Colour sweep.** Recolour band (4-5 glyphs or 130 px at 55 px/f) sweeps held line. "Alive while held" / agent thinking, no spinner.
- **3.9 Slots.** Re-centre every word: 2-5 word centred lines being said. Fixed slots: geometry-dependent later elements (boxes, loops, reticles, badge gap, survivors after drop-out, >6 words). Left-anchored rightward growth: typed UI. Right-aligned at still caret: numeric field.

## 4. Accent colour on arrival

**R4.1** New word deserving attention: film's one accent 0.04-0.33 s (sweet spot 0.13-0.28 s) from its first frame, decaying to ink; line monochrome at rest -- colour means "arriving". By-clock table: type-detail-measured.md.
**R4.2** Single accent only; second signal colour only for "done" (green) -- hue is meaning.
**R4.3** Typed glyph: tint newest 1-3 glyphs 1 f -- leading edge shows writing position.

## 5. Phrase replacement

**R5.1** Exits faster than entries, overlap ~2 f: exit 1 word/frame, each 3-4 f (up 0.07 H, fade to #CCC); entries 2-3 f apart, settle ~15 f -- momentum, no dead frames.
**R5.2** Prompt metaphor: drop leading words single frames, survivors do not re-centre; add new words right -- backspace-and-retype.
**R5.3** Thought ends: hard-swap one frame -- the cut is the beat.

Exit kinds (numbers: type-detail-entry.md): hard vanish in steps; clip-edge wipe mid-glyph; wind-up lean-out then hard replace; shrink into centre; centre-outward mask wipe; scramble + hard switch; staged L->R fade; drift up + fade; two soft masks (erase ahead of reveal ~0.1 s); backspace 1 letter/2 f, no re-centring; fade to black last phrase only (10 f linear, one black frame).

**R5.4** Fade only paired with outward motion or replacing icon -- eye tracks an object, not a gap.

## 6. Key-word emphasis

One device per line, by metaphor (timings: type-detail-measured.md): selection boxes 4-5 f (prompt/text-selection, fired at line completion, word dims); hand loop ~0.75 s drawn, held ~0.7 s, behind text (editorial); reticle ~0.37 s travelling dashes (technical); accent colour / size +10-40% / deliberate second face (§1); size jump 1.44-2x converging; gradient clipped to glyphs, one word only ("AI" moment).

**R6.1** One device by metaphor (boxes=product mechanic, loop=editorial, reticle=technical, accent/size=rest); never two on a line, never underline/glow.
**R6.2** Start highlight when line is readable (boxes at completion; loop +0.6 s) -- sentence read first, then marked.

## 7. Headline vs prompt typing

**R7.1** Headline/claim: whole words (§§2-3). Type only prompt/composing in product's own field (brand ident rare signature; never headline) -- typing reads as terminal, pops match speech. §0.4 applies.

Speeds: must-read content 14-30 chars/s, 1 char/f with holds, irregular; long/result/status 70-85 chars/s bursts of 3-6 chars/f; wave ~45/s slowing. IDs: type-detail-checklist.md.

**R7.2** Author rhythm by hand: bursts, 6-10 f pause after space, skipped states (2-letter prefix never shown; 2-letter word arrives whole; lone leading letter never shown; 2-letter ending lands together), slower last word -- metronomic char/frame is the clearest slop tell.
**R7.3** Caret: show 0.04 s before first char, keep on last glyph; never blink during typing; blink only idle waits, own clock; omit for result fields.
**R7.4** Centred typed line: re-centre every event, carrier object moves with right edge -- composing now.
**R7.5** Typed UI growing: step camera/scale during typing; hard-cut scale same frame as content jump -- reads as editing.
**R7.6** Proof user copy first. PRACTICE: a typo is not a style.
**R7.7** Prompt ends: no final period; hold ~0.5-0.6 s, blinking caret, before cursor moves.

## 8. Counters and numbers

**R8.1** Hero number: one value/frame, steps decaying to end, 15-23 steps in 0.5-0.9 s, never eased digit tween; last 3 frames barely move -- lands, does not stop. Sequences: type-detail-measured.md.
**R8.2** Step-based value: skip values, hold 1-3 f each -- smooth tweens look like presets.
**R8.3** Finale counter/ring: decelerate, park 99 for 5 f (0.083 s @60), land 100 no flash, keep scaling card -- last 1% is suspense.
**R8.4** Landing by role: hero claim round (100.00, 10%, 30:00); product data un-round (522.14, 119, 112/500, $194.67) -- round = claim, un-round = real.
**R8.5** Proof texture (view counts, metrics): complete at onset, no count-up.
**R8.6** Too-large number: resolve L->R through 12-15 px squares/ASCII, final value from frame 0, crisp 0.70 s, hold ~0.47 s, dissolve both ends to middle 0.33 s -- magnitude without ticking.
**R8.7** Comparison: same height (hero numerals 0.22 H), sentences 6.5-8% H, pure black for figure, second figure cropped/moving -- equal weight reads fair.
**R8.8** Several numbers, one control: all move every frame on `M.ease.softInOut`, no overshoot -- cause/effect without text.
**R8.9** Hero number: grow + sharpen while counting; hold solid 0.5-1.24 s (single vs figure+label).

## 9. Identity and name morphs

**R9.1** Name->name: per-glyph flip L->R 2-2.4 f@60 (0.033-0.04 s/glyph), fixed left anchor; outgoing squashes to hairline y .49 in 0.05 s, incoming grows from hairline y .54 in 0.10-0.13 s; colours black->#594390 out, dark violet->#7454D9->ink in.
**R9.2** Second flip: anticipation spread first (slots fan +26% over 0.19 s, `M.ease.softLand`); outgoing squashes in place at expanded slots, no slide/fade; incoming violet darkening L->R -- both names from one lockup.
**R9.3** Word identity in a line: per-letter swap, blur + drop 0.03 H for 2 f, new glyph arrives with roll -- mechanism visible, morph feels built.
**R9.4** Question->name: two soft masks, erase front ahead of reveal (mint edge 25-45 px, ~0.1 s gap), wordmark in place, mark slides back over tail. Never crossfade.
**R9.5** Letter ring->title: scramble, hard-switch to exact glyph count, two glyphs start +-90 deg, unwind 0.30 s on `M.ease.softLand`, no elastic.

## 10. Reading time

**R10.1** Hold after line complete: floor **0.45 s** (voice carrying it only); **0.2 s/word** for 2-5 words (3w 0.6-0.9, 4w 0.8, 5w 1.0); **1.7-2.0 s** for 6-8 words/2 lines (~0.25 s/word); single number **0.5-1.2 s**. Total life ~0.25-0.35 s/word (readers read along as words arrive). Observed table: type-detail-entry.md.
**R10.2** Several phrases: shorten, last lingers; continuation second phrase may hold 0.17 s.
**R10.3** UI texture (9-14 px): no reading time -- nobody is asked to read it.

## 11. No dead frame while holding

**R11.0** One thing alive on frame while a line holds (drift, caret, counter, camera creep, moving light). A designed breath 0.6-1.5 s with a stated reason (beat before payoff) may rest quietly -- rule is "no dead frame", not constant motion (director.md §6).

**R11.1** No new event: keep moving one axis/scale -- lateral drift ~0.02 W per 1 s hold (up to -88 px/6.9% W over 1.1 s); shrink 5-10%/s default; big word slow shrink then accelerate; vertical creep 0.02 H per 1.24 s; parallax 0.07 W/s; last frames before cut accelerate 2-5x (lean-out makes cut feel pulled). Numbers: type-detail-measured.md.
**R11.2** Something alive under a hold: ticking counter, mascot blink, dial ~14 deg/s, tile drift, orbiting rim highlight -- headline static, scene lives.
**R11.3** True static hold only after payoff lands (0.67 s name lockup / solid-caret headline), never mid-phrase.

## 12. Decision table: if the line is X, use mechanic Y

Full table with timings and evidence IDs: type-detail-entry.md. Core picks:

- First word/thesis: oversized shrink (§3.3)
- Spoken hook 3-6w: pop x-decay, re-centred (§3.2)
- Calm 3-5w headline: rise (§3.1)
- Technical/fintech: hard step + drift (§3.6)
- Agent status/CTA: blur-resolve (§3.4)
- Reply phrase: change axis, slide from right
- One key noun: accent/loop/box (§6)
- UI prompt: typing (§7); wider-than-frame prompt: wave typing (§3.7)
- Hero number: decaying steps (§8.1); huge number: ASCII resolve (§8.6)
- Name change: per-glyph flip (§9)
- Differing word in line: per-glyph/fragments (§3.5)
- Two-act headline: squeeze, hard cut, grow from 0.73 accent
- Must-leave line: exit faster than entry (§5)
- Voice-tied list: whole word + icon on spoken word

## Slop tells for type (short list)

Full table: type-detail-checklist.md. Hard bans: plain fade in/out per word; headline typed with blinking caret however justified; word set and nothing more; launch copy (§0.3 tells); centred held lines in a row on flat grounds; giant cropped word opening every film; tracked small caps/kickers; constant 0.1 s/word; bounce/overshoot pops; bold emphasis; new accent per line; smooth count-up to round number; eased digits; crossfaded names; every phrase held 2 s; re-centred survivors after delete; mixed grammar or clocks in one film; typos left as style.

## Detail Files

- `references/type-detail-entry.md` — onset IDs, §3 kernels/smear/ramps, §5 exit table, §10 holds table, §12 full decision table. Open with `muse.read` for exact entry/exit/hold numbers.
- `references/type-detail-measured.md` — §1 exact weights/tracking/ink/glow, §4 accent-by-clock table, §6 device timings, §8 counter sequences, §9 morph numbers/colours, §11 drift numbers. Open with `muse.read` when setting exact values.
- `references/type-detail-checklist.md` — §7 typing speeds/caret IDs and full slop-tells table. Open with `muse.read` before typing/UI passes or final slop checks.
