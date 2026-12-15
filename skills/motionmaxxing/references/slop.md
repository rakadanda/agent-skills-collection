# Slop: the review file

See also: judgment.md (what good is, with conditions), idea.md (cover-the-logo), world.md (grounds, light, surfaces), motion.md, type.md, layout.md §0 (page chrome), ui-demo.md, transitions.md, close.md (numbers behind each fix), director.md (what to change when a beat fails), sound-sync.md §6a (sound has an arc), tools.md (which script computes which gate).

Slop is not a style. It is what comes out when no decision was made. Used at every stage: **Part 0 on your PLAN** before building, **Part 1 as a lookup** (AI default vs pro decision, plus Part 1b conditions where a "tell" is right), **Part 2 on your RENDER** (gates G0-G5 + checklist), **Part 3** the six fixes in order. Times are @30 fps with seconds in brackets; sizes are % of frame height H or width W; evidence is moment IDs (M913...) or N1-N25 below. Full Part 1 tables: `slop-detail-tables.md`. Full Part 2 checklist: `slop-detail-checklist.md`. Full Part 1b: `slop-detail-conditions.md`.

**How to run it.** Build a draft; `render.mjs` writes `<out>.mp4.events.json`, `look.py` uses it for exact cut frames and prints G0, G2, G3, the audio audit and the motion note, `lint.mjs` computes G5. Look at the sheet, work Part 2 top to bottom marking PASS / FAIL / JUSTIFIED (a justified fail names the film-level decision that allows it; gates are never justified), fix the three highest-impact FAILs in Part 3 order, re-render and re-check once. Two passes is the budget. Never certify your own film as good: NOTE.md says what you looked at and quotes the numbers.

---

## Never ship

A film containing any of these is not finished. Delete the element; do not justify it. (Mirrors SKILL.md; if they differ, SKILL.md wins.)

1. **Page chrome / HUD:** brand or film name in a corner, tracked-caps labels, counters ("02 / SPEAK"), timecodes, BPM/FPS/resolution text, progress bars, corner brackets, scene labels over a shot (N1, N2, N13, N21; G5; layout.md §0).
2. **Deck layouts:** held left-aligned headline block, kicker above headline, title then content, header/body/footer, "headline left, device right" (N3).
3. **Generic web-component UI:** rounded card with status dot and "label - value", "Good morning" card, three-circle toolbars with send arrow, zinc greys, skeleton bars; invented names or numbers where the capture has real ones (N5, N17).
4. **The name's first association** as the idea (N19).
5. **Invented stats and proof**, stat walls, a stat slide (centred big number over small label), on-screen disclaimers (N7, N17).
6. **Slogan copy:** one-word-sentence triplets, "Not just X. It's Y.", "Unlock", "Meet X", "the future of" (type.md §0.3).
7. **House style as default:** giant cropped word, texture in the letters, colour flood or circle wipe between beats, dot that becomes the logo, motif lockup, transformation chain, caret-typed headline (N9, N12, N15; Part 0).
8. **Flat swatch grounds per scene, or a small card on a void** (0.3 W object, 1 s read, empty ground) (N4, N5).
9. **A pinned object:** pill or dock at same coordinates through 3+ shots (N8).
10. **Web-footer ending:** logo + tagline + button + URL, or any end card held past 1.4 s (N14; G3).
11. **Self-certification:** no NOTE.md, gates claimed without script numbers, "justified" fails (N25).
12. **A film you did not look at.** A 15 s black render was once certified "VERIFIED / CLEAN".

**Slide test (30 s, on `look/sheet.jpg`):** cover all text with your hand. If more than half the frames are "a flat colour with a card or a block on it", it is a deck. Fix the picture, not the type.

---

## Part 0. The default mind (run on the PLAN)

Root of every default: **no decision about what this one film is for.** None of the twelve reaches is banned; each is fine if chosen for a reason you can say in one sentence about this brand. Run on the storyboard before code (director.md §7 check 10) and again on the render.

| # | Default reach | Ask |
|---|---|---|
| 1 | Making a page instead of staging a picture (held left headline + phone right, heading-over-chart per beat). Time becomes pagination. | Would this frame work as a slide/hero? Then it is a page. |
| 2 | Showing everything: every feature, equal weight, nothing is *the* thing. | One true thing? What did I leave out on purpose? |
| 3 | States instead of events: fade/rise in and hold; end states, not happenings. | What *happens* (moves, causes), or only what is shown? |
| 4 | Premium pastiche: near-black, glow, gold spark, flare, serif-italic word, tracked caps. (6/10 AI films near-black; <1/3 of designer films, ~half bright.) | Dark because brand is dark, or dark feels expensive? |
| 5 | Production metadata as decoration: HUD corners, "120 BPM", "FILM 01", disclaimers. | Does the viewer need this text? |
| 6 | Invented proof: stat walls, unsourced counters, skeleton bars, redrawn logo, emoji icons. | Anything invented to look real? Opened `screens/`+`media/` first? |
| 7 | First association of the name (stars, rocket, shield). | First idea written down and looked past (idea.md)? |
| 8 | Effects for quality: new technique per beat. | Needed by the idea, or showing effort? |
| 9 | Script with illustrations: picture under each sentence. (Keep the writer; copy is often best.) | Picture's own job, or illustrates each noun? |
| 10 | Sound wallpaper: flat loop, no silence/build/hit on turn; or silence by default. | First big sound/silence tied to what visible event (§6a)? |
| 11 | Ending as web footer held for seconds. | Logo arrived by cause? Smaller than climax? 0.6-1.4 s? |
| 12 | Minimalism hiding place: small UI on void, long holds. User: "it should have more stuff than this". | >1/3 nearly still? Empty frame doing a job or undesigned? Screenshot frame where? |

**Second-order default — house style.** Told "be bold", a model overcorrects: giant cropped word every film; word marquee; texture-filled letters; flood/circle wipe every beat; dot→logo; motif lockup (all 21 directions); text between textures; everything moving, giant type everywhere; "X becomes Y becomes logo" (18/22). Eight brands read as one reel in eight colourways. Legitimate only when it *is* the idea. Skill defaults (law 7 oversize arrival, carrier, built-from-parts logo) are options, not style.

**Notice-it (plan).** Decided or reached for (shape/ground/type/ending/sound/transitions, one sentence each)? Swap logo/colours — competitor's film? First idea looked past? One thing, or everything? Anything invented to look real? Dark: brand or premium? Chain: best film or always-film? Sparse: silence or unbuilt world — screenshot frame where? Text covered: picture left?

**Mechanical compliance.** A checklist can pass a nonexistent film (15 s black render once certified "VERIFIED / CLEAN"); a renamed stat card is still a stat card. Gates are script-computed, numbers quoted in NOTE.md, the rest plain-word answers. Passing = floor, not verdict.

---

## Part 1. Lookup: AI default vs pro decision

Full tables with tests and evidence IDs: `slop-detail-tables.md`. Ranked N1-N25 by how hard the user rejects each, then frequency (three rejected AI films, a v1 test film, earlier A/B tests). Ranks 9, 22, 23, 24 are merged into T2, M4, M5/G4, X1 in the detail tables. `lint.mjs` computes the page-chrome/deck items (G5).

**Page/template patterns (condensed; tests in detail).** N1 corner chrome → nothing. N2 scene counter → ground change + carried object. N3 deck layout → centred line y .52-.54 or split phrase/object. N4 swatch/scene (>3 grounds = deck) → capture surface/act; flat only <1 s flood/dive. N5 generic card proof → magnified captured fragment, edge-cropped. N6 feature tour → one proof/object, uneven beats. N7 stat slide → number only tied to its control (M9), else show the thing. N8 pinned 3+ shots → carrier changes role each seam. N10 showreel effects → one idea, carried motif. N11 premium pastiche → flat, halo at event only, sourced light. N12 serif-italic accent → one family, scale emphasis. N13 tracked-caps tagline → none. N14 footer end → name on voice/slam 0.6-1.4 s. N15 giant word/flat → scale once, surface/cause. N16 3D tilt/orbits → held-pose device, stepped 2D, or real 3D if physical. N17 invented proof → captured copy; declare invented in NOTE. N18 hex+font only → build from capture. N19 name-literal → true feature/moment. N20 ghost decor → none (capture texture / born-in-place squares). N21 scene label chips → UI identity itself. N25 metronome+self-certify → hand hits + silence; NOTE quoting numbers.

**Topic defaults (decisive numbers; full tables in detail).**
- **Sound (S):** shaped sections, music -6-10 dB under reading, 1-3 hand-picked hits, first big sound/silence tied to a visible event, score covers whole cut (no silent tail); no swell over a result is valid.
- **Type (T):** whole words, offset + blur clearing (never opacity ramp, never letter-typed headline; typing only in product input — justified exception still FAILs); gaps 2-5 f on speech; weight 400-550, hierarchy by scale 4-33% H; tracking -1.5% to -5% em; charcoal not pure #000; survivors never re-centre; one brand family; hero number from oversize once, with cause.
- **Motion (M):** curve per role, never one global ease (entrance 60-72% travel in 4-5 f + tail; exit accelerates; counters/typing stepped; drift linear); ≤1 visible spring/film (+4-6%); uneven staggers; no dead frame (payoff hold 0.5-1.0 s, breath 0.6-1.5 s stated); one blur grammar; hard switch to ~90% + settle, not morph; logo scales *down* from oversize, never from zero.
- **Camera (C):** 1-frame snap (0.56-0.77) + tail, never one ease-out zoom; crop UI 1.4-4.4x, never full window; camera never settles (parallax 2-2.4x); backdrop blur ≤~11 px behind headline; one camera group.
- **Transitions (X):** hard cut mid-motion with carried object (~0.03 pos.), never scene crossfade; no flash/dip; next scene starts moving; cut on beat or peak velocity.
- **UI/cursor (U):** one custom cursor family; 1.5-5x oversize about tip, park 2-15 f, press (target squash 0.63-0.81 next frame, no ripple); curved decaying path; authored typing cadence, solid caret; toggle 2 f; no spinner; phone cropped held poses, not tilted.
- **Colour (K):** one hue = one meaning + ≤1 signal (green = done); tints decay to ink in frames; halo only at an event (~35 px, decays ~0.3 s), never wallpaper glow; surface per act, not swatch per scene; monochrome until payoff.
- **Endings (E):** cut mid-motion, last 0.2 s accelerates, last frame visible — never fade to black; logo built/shrunk/slammed, hold 0.6-1.4 s alive; cut before click resolves; no tagline.
- **Timing (Tm):** beats shorten, last lingers; onsets on speech (~1.2 s per 20 chars); one clock per moment; holds only reading/payoff/number/breath (above); 3 empty frames after a click, then sweep.

### Part 1b. Works when (condensed; full table in `slop-detail-conditions.md`, argument in judgment.md)

Taste is conditional: almost every tell above was used well somewhere, under a condition. Where a row says "never", there is no condition.

| Usually a tell | Works when |
|---|---|
| Typewriter + caret | Product is typed into and typing is inside its input field, or caret becomes something. Never a film headline, never every line's reveal. |
| Centred still end card | After sustained motion, echoes opening, logo arrived by cause; held 0.6-1.4 s. |
| Soft gradient / glow orb | Brand's own material, named object with a job, or one mood-changing light. Never wallpaper. |
| Serif in a sans film | Brand's heading face (then everywhere in that role), rare large second voice, or partner's real type. Never lone italic accent. |
| Dissolve / blur | Blur copies a real gesture with direction; dissolve *is* the meaning; calm voice; single-object fade. Never every scene join. |
| Hard colour flips | Change is the story beat, one element carries across, grounds are surfaces. |
| Slide grammar | Speech-paced, type fixed, second visual voice adds wit. Never a page (no label/counter/kicker). |
| Mostly empty frame, tiny text | One subject, eye led, emptiness does a job, <~1.5 s, not phone size. |
| Number counting up | Number is the real offer, size is the point, tied to its control. Proof-texture numbers appear whole. |
| Ending in motion | Default energetic. ~22/51 human films end calmly (quiet brand, mark arrived). |
| Template moves | Deliberate quotation/satire: bland visuals against loaded copy is the joke. |
| Low frame rate, no blur | Consistent chosen texture (on-twos film). |
| Monospace headline | Doing a job (bill/log), gives way to brand font when product arrives. |
| Giant cropped/first word | Idea wants it huge, once with cause (pan/surface), scale not respent. |
| Dot→logo / motif lockup / chain | It *is* this brand's idea, each link true; else logo arrives by cause. |
| Held frame | Breath 0.6-1.5 s, stated reason, before payoff/after matched cut, one living thing. |
| Carrier object | Film shape is a chain of handoffs; moves/scales/changes role at every seam. |
| 3D / tilted flat UI | Idea is physical, or cropped held-pose device. Never tilted card as "depth". |
| Page chrome | **Never.** No condition (G5). |

---

## Part 2. Frame review: look honestly, then run the gates

**How to see (first).** 1. Film in the file? (G0 numbers.) 2. One screenshot-worthy frame? Else hero moment missing (director.md §4.9). 3. One sentence per sheet frame (on screen/hero/slide?) into NOTE.md — indescribable = no hero; "card on flat colour" = deck. 4. Four looks: *thumbnail* (claim readable?), *cover* (logo off — another brand's? text off — picture left?), *mid-change* (`mid.jpg`/`strips.jpg`: blends, blanks, early settles?), *real speed* (reading, holds, breath/drag). 5. Fix order: untrue/broken → idea → beat connections → hierarchy/scale → timing → surface → sound. Don't tune easing while idea unclear. 6. Never certify: NOTE.md lists checks + quoted numbers, never "verified".

### Gates G0-G5 (run first; FAIL is fixed, never JUSTIFIED away)

`look.py` prints G0, G2, G3 (GATES block + `look/gates.json`; `--strict` exits 3 on FAIL); `lint.mjs` prints G5. G1 and G4 have no script — judge on sheet/stills, say so in NOTE.md; never estimate a number. Same table in SKILL.md and tools.md (flags there).

| Gate | Pass when | Computed by | Fix |
|---|---|---|---|
| **G0** Render exists | Non-blank, picture moves, length matches plan, audio present when planned and score covers whole cut (no silent tail) | `look.py --expect S --expect-audio` | No film to review: fix render first |
| **G1** Proof readable | Readable UI: text ≥0.04 H, fragment ≥0.55 W (or edge-cropped), lit in a world. ~0.3 W card on void FAILS unless wide establishing <1 s pre-push-in | By eye on sheet/stills, with your own measures; no script | Push in, crop to edge, or cut text. Never "brand-true to the capture" |
| **G2** No empty frame | Every frame has content; only allowed blank ≤3 f inside a dive/zoom-through | `look.py` empty-frame check | ~0.2 s plain ground post-dive FAILS: next object on screen before dive ends; overlap ~2 f |
| **G3** End card short | End hold ≤1.4 s (resolved 0.6-1.4 s; <0.6 s = NOTE, mid-motion fine if intended); CTA ≤25% of film | `look.py` (`--hold-warn 1.4`; final shot = last cut to end) | Cut hold; add proof beat, never logo time. Slow contraction does not excuse a long hold |
| **G4** One hero per frame | Two panels only if one ≥2× the other's area or camera moves between them; else one object/frame | By eye on sheet; no script | Cut, move camera between, or shrink second to texture |
| **G5** No page chrome | No corner labels (C1), tracked caps (C2), counters (C3), timecodes (C4), header/footer (C6), kicker (C7), left headline block (D1), progress bars (P1), typed headlines (T1), vibe UI (V1-V5); C5/V3/V4 warnings | `lint.mjs <index.html>` (FAIL = exit 1; text inside UI surfaces exempt) | Delete, never justify. Eye-check outer 12% of sheet frames (lint misses baked-in text) |

Inputs (@30 fps; scale fps/30): `sheet.jpg` (16f), `mid.jpg` (cut-2, max 12, +f0/last), cut±1 stills via `render.mjs --still` at `cuts.txt` times, `still.txt` (≥0.6 s = 18 f), source for grep, `look.py` notes. Full W1-W9/A-J checklist: `slop-detail-checklist.md`.

**Notice-it checks on the picture (questions, not gates — one sentence each in NOTE.md).** W1 slide? (text covered still picture; ≤3 flat grounds; shots >1 s have capture surface/world). W2 ground made of something named, with light/texture unless genuinely flat. W3 proof has identity (real icon/sender/time/sentence). W4 capture used (media+screens referenced; all unused = FAIL of capture). W5 swap logo/colours — film stops working? W6 screenshot frame named, hardest-worked. W7 decided or reached for (Part 0 justified in one sentence). W8 emptiness doing a job (<~1.5 s breath/isolation). W9 film breathes? (`look.py` motion note vs human band median 6.8, IQR 4.4-9.8; >~10 breath anywhere? <~3 does it exist? — a question, not a gate).

---

## Part 3. The six fixes that matter most

Gates first (Part 2 §0), then in this order (judged impact, practice not measured):

**0. Remove the page.** No chrome/counters/left block/kicker/swatch/pinned dock/stat slide/footer — hardest rejection, absent from corpus. `lint.mjs` (G5) + eye-check outer 12%.

**1. Hard cut on a moving frame with a carried object, not fade/crossfade** — unless Part 1b holds (fades only on single objects; calm/meaningful dissolves excepted). Beats N/N+1 share position/string/ground/caret/card, both mid-motion. (A1-A4.)

**2. Give each role its own curve; stop overshooting.** One global ease is the loudest AI signature. Entrances 60-72% of travel in first 4-5 f + 0.4-0.6 s tail; exits accelerate 6-13 f; counters/typing stepped; drift linear; one visible spring/film (+4-6%); camera = 1-frame snap + tail, not one tween. (B2-B4, E3.)

**3. Kill every dead frame; end in motion or on a designed stillness.** Holds only after a payoff (0.5-1.0 s; resolved end 0.6-1.4 s, G3) or as a stated breath (0.6-1.5 s); elsewhere drift/shrink/shimmer/scrubber creep. Never fade to black by default: last 0.2 s accelerates (or calm brand settles per 1b), last frame visible. (B1, H2, H3, E6.)

**4. Type directed, not defaulted.** Whole words on speech rhythm (longer gap pre-stinger), offset+blur, not opacity/letters; brand face 400-550 tight-tracked; scale hierarchy (headlines 7-11% H, figures 22-29% H); key word acts; no re-centring; hard box/drawn loop highlights. (C1-C8.)

**5. Spend colour/effects once; show UI as a fragment with identity and a believable pointer.** One hue for arriving/acting, one signal for done, no wallpaper glow; UI cropped to one object under one camera group, built from capture's real screen, backdrop blur 4-11 px; custom oversized cursor parks then presses, target squashes 0.63-0.81 one frame later, no ripple. (D1-D3, E1-E2, F1-F7, W3.)

---

## Detail Files

- `slop-detail-tables.md` — full Part 1 master tables (N1-N25 with tests/sources; S/T/M/C/X/U/K/E/Tm defaults vs pro decisions with evidence IDs). Open with `muse.read` when a specific row's test, numbers, or evidence is needed.
- `slop-detail-conditions.md` — full Part 1b "works when" table. Open when justifying a usually-tell move or a Part 1 default seems to fail.
- `slop-detail-checklist.md` — full Part 2 checklist: review inputs/thresholds, W1-W9, and A-J checks (cuts, motion, type, colour, camera/UI, cursor, counters, logos/endings, rhythm, sound) with pass/where/fix. Open when running the render review.
