# Director: how a motion designer thinks before animating

See also: judgment.md (what good is, and when each default is right), idea.md (finding the idea; PAGE; metaphor bank), world.md (ground, light, depth, texture, 3D, finish), brand.md (inventory and system decisions from a URL), layout.md, type.md, motion.md, transitions.md, ui-demo.md, close.md (mechanics per topic), sound-sync.md (voice-led timing), slop.md (Part 0 on the plan, Part 2 on the render), tools.md (which script computes which gate). Evidence tables live in the four `director-*.md` files under Detail Files at the end.

Read this before opening any editor or writing any code. A film is a short chain of beats; each beat has a job, the jobs are ordered, and the seams between beats are planned before the beats are. The 53 reference moments (M913–M974) are the evidence. Rules are WHEN situation, DO decision with numbers, *because* what it buys the viewer. Units: frames at 30 fps, seconds in brackets (0.1 s = 3 f); positions as frame fractions (x right, y down); type as % of frame height H, widths as % of W. Source clips run at 24/25/29.97/30/60 fps; all numbers here are converted to 30 fps. Where films disagree, the condition that decides is named.

**Order of thinking.** Idea first (idea.md), then world and time (§3a, §4), then beats and seams (§1, §2, §5), then measured numbers (motion.md, type.md, layout.md). The 53 moments are short SaaS moments, so every skeleton is *one* shape among several (§3a). Judgment decides WHAT the film is; measured craft decides HOW each beat moves.

## 0. Start here: PAGE, script cues, importance budget

Write these at the top of `STORYBOARD.md` before any beat (~15 lines; they decide most of what follows).

**PAGE:** **P**roblem — what is true and annoying about the viewer's life that this product changes? (a situation, not a feature). **A**udience — who watches, where (muted feed, launch page, talk), how long they will give it. **G**oal — the one thing the viewer should do, think or repeat afterwards. **E**motion — what they should feel at the end that they did not at the start; the emotional change is the payload, features are the vehicle.

Lock decisions in this order: story, then frames, then style, then copy, then motion. A film styled before its story is a template.

**Script cues.** Read the script (or the claim list) once and mark every number, abstract noun, name and contrast word ("not", "instead", "before / after"). Number -> physical quantity; abstract noun -> object (idea.md metaphor bank); name -> real mark; contrast -> before/after cut or swap in place. The screen shows the one or two words that matter; the picture carries the rest. Test: mute the film and read the picture alone — same story?

**Importance budget.** Every beat and line is importance 1, 2 or 3. **At most 25% of beats are importance 3** — they get the scale, camera move, sound and hardest work; importance 1 is small and quick. Animating every line as important is the most common AI tell, because then nothing arrives. Two elements fighting: delete one before restyling either. A line with a number: the number is the hero, at least 2x the line's scale.

## 1. The four beat roles

Split: 13 hook, 9 turn, 25 proof, 6 cta. Proof is about half of all runtime; that is the point. Lengths, mechanic counts and all 53 moments: `director-moments.md`.

| Role | Viewer must come to believe | Typical content |
|---|---|---|
| hook | A specific, concrete promise was just made, and the people who made it are competent. | 3–6 words one at a time, or one oversized thesis word; credentials object; drafting flash; scene in motion at frame 0 |
| turn | The problem/question/claim just seen has an answer, and its name is this. | Question/pile resolving into mark and name; ground flip; mode switch; metaphor beat |
| proof | The claim is operable: a person types, clicks, drags, and the result appears in real-looking UI. | Cropped UI fragment, typed request, cursor, state change causing a second change, number moving, result |
| cta | The next action belongs to me, and this brand is where it ends. | Two-phrase offer, icon, lockup, button about to be pressed, prompt about to be sent |

**WHEN** choosing a role **DO** write the belief sentence first and cut anything that does not serve it **because** the viewer has ~5 s per beat and keeps one idea per beat; the film is a stack of single beliefs. **WHEN** a beat could be hook or proof **DO** call it by its belief: claim by type = hook, claim by operation = proof **because** hooks spend on type rhythm, proofs on cause and effect (M914 vs M921).

## 2. "What does this beat buy?"

**WHEN** designing any beat **DO** write *"Buys X: the viewer …"* before layout, keep it in the storyboard row **because** a beat with no purchase is decoration — a deck of animated slides. Delete test: viewer loses no belief -> delete the beat. Needs "and" -> split it or drop half. Name a viewer state change, not an effect ("buys visual interest" and "buys a smooth transition" are bad; "buys the belief that …" and "buys the moment where the viewer …" are good). Twelve buys with evidence: `director-moments.md`. **WHEN** two beats share a sentence **DO** merge them or escalate one's purchase (URL -> full brief, M919) **because** repetition without escalation is padding.

## 3. Film architecture

Corpus skeleton: **claim in type, hard cut, product performing the claim**, then one resolving brand close. Treat **claim -> cut -> proof -> cta as ONE shape**, not the structure of every film (§3a; chosen in idea.md before any beat). Patterns and length skeletons: `director-skeletons.md`.

- **WHEN** building **DO** open on motion at frame 0 (card mid-open, word half-risen, log scrolling), never on a logo or empty frame **because** beat one should already carry momentum (M933, M938, M939).
- **WHEN** hook is type only **DO** 2–3 s (60–90 f) **because** the voice finishes in ~1.6 s and a longer type-only hold is the emptiest stretch. Product-motion hooks keep 3–6 s. (Corpus hooks: 3.1–6.3 s, median 5.0 s, one 1.05 s sting M973 — condition, not contradiction.)
- **WHEN** setting lengths **DO** keep every beat 3–7 s (90–210 f); add beats, never stretch **because** the corpus never holds a beat over 7.5 s; the hold lives at the end of a beat.
- **WHEN** counting proofs **DO** ~one proof per 8–10 s, never zero, max three in a row unless one object runs through them **because** unconnected demos read as a feature list (M921–M924 works via one carried value; ratio is practice).
- **WHEN** the film needs a problem **DO** spend it in hook/hook-turn and land the brand at the **turn**, mid-curve **because** the name is then the payoff (M938, M965, M968).

Hard gate, every skeleton: cta ≤25% of the film, resolved end hold 0.6–1.4 s (close.md R2.0). Short sum -> add a proof, never logo time. (Corpus cta median 4.9 s is an observation; ≤25% is our rule. Do not average them.)

### 3a. Film shapes (choose one on purpose, in idea.md)

Write the first idea, find at least two more of *different kinds*, pick the one that could only be this brand and that you can make well. Cover the logo: if it could advertise a competitor, it is not an idea yet. Full table: `director-skeletons.md`.

Claim->cut->proof->cta (corpus skeleton; reaching for it unconsidered is the tell) · Held shot (one continuous shot; needs a world, no tour) · Joke with a character (product as punchline, still literal/visible, no name puns) · UI documentary of one real task (ui-demo.md; no feature tour) · Typographic essay (words act their meaning, type.md §0; empty flat field is the failure) · Montage of real output (capture only, never invented thumbnails) · Stillness that breaks (held part is a designed breath) · Transformation chain (rarely; **most over-used** — dot-becomes-logo-dot is a house style, slop.md Part 0).

Whichever wins, beat table, handoffs, importance budget and honest look (§2, §5, §7) still apply; a held shot has handoffs inside the shot, each change caused by the last. **Know when to stop:** one ending; if it already felt like the end, it is.

## 4. Film-level SYSTEM decisions (made once, before any beat)

Write into the storyboard top; one decision held whole-film — mixing them is the strongest AI tell. #4 and #8 are what frames are *made of* (world.md); #6 is optional. Full tables: `director-system.md`.

**1. One clock.** Smooth (24–30 fps interpolation; stepped only for counters/glitches), on twos (15 fps look), split (drawn 12 fps, camera/type 24 fps), or 60 fps smooth (morphs, extreme zooms). Mixed step rates in one moment read as a bug, not a style (M962–M974).

**2. One motion grammar.** Smear, crisp steps, or shutter blur — never mixed. Smear: directional smear along travel on every fast move (motion.md R4.1–R4.2). Crisp: flat vector, camera snaps in 1 f, 0.3–0.6 s tail. Shutter: `scripts/render.mjs --shutter 180 --subframes 8`, smooth films only, replaces smear (motion.md R4.8), wrong for on-twos. Hand-made/fast/energetic -> smear; dense legible UI -> crisp.

**3. One type family and role scale.** Brand's own face (`brand/fonts/`); else neo-grotesk 400–550 (600 wordmark, 650 one word; corpus is all Inter-class). Sentence case, tracking −1.5 to −5% em at display. Bold only on wordmark or one numeral. Scale is the hierarchy, not weight:

| Role | em % of H |
|---|---|
| Annotation / unreadable UI texture | 1.3–1.9 |
| Menu, UI card text, UI prompt | 2.2–5 |
| Supporting phrase | 5–7 |
| Headline / statement line | 7–11 (9 typical) |
| Act-two / emphasis word | 16 (after 11 in act one) |
| Hero figure | 22–29 (opening thesis word 33) |
| Wordmark | 9–14 (ink 0.22–0.38 W) |

Brand serif heading = the film's voice in that role everywhere (serif as one accent word in a sans line is a 2023 reel habit, slop.md N12); serif vs sans UI as a deliberate second voice is fine for one emotional line per film.

**4. Ground: a surface per act, not a swatch per scene.** Ground = plate from capture, product screen, material, sourced light, or brand gradient — lit and textured unless the brand is flat. Flat per scene is slop (slop.md N4); flat allowed for flood/dive under ~1 s. Ground changes only at hard cut or by growing object, never flash/crossfade. Light is as premium as dark — pick the brand's own surface. Between-act grammar: `director-system.md`.

**5. One accent, one meaning.** Greys plus one hue spent only where that meaning is true ("AI acting", "arriving", "ON", "argument noun", "event marker", "done", "gain" — `director-system.md`). Never two meanings in one hue; never accent on more than one element per scene.

**6. Carrier object (optional).** One object surviving cuts (dot/disc/card/caret/string/ring/mascot/bead — `director-system.md`). Choose at system stage for handoff chains. Must move, scale or change role at every seam (never pinned: slop.md N8). **Warning:** dot-becomes-logo-dot lockups are one over-used generation's signature (slop.md Part 0) — use only when the idea is exactly that; otherwise logo arrives by cause (click, result, camera), not default.

**7. Cursor art.** One designed vector cursor, never the OS arrow. Hand-swap-before-click for playful hand-posed films; one persistent arrow, never a hand, for product demos.

**8. World per act.** Per act (not beat): ground, light, depth, texture, sound — five words. Most-skipped decision; its absence is "a small card on a void" (world.md; template `director-system.md`). Restraint = one focal point *inside* a built world. Empty only when it does a job (breath, isolation; ~1.5 s max).

**9. Hero moment.** Name the screenshot-worthy frame and its beat (strongest frame, §6); it gets the hardest work. Cannot name it -> no centre; back to idea.md.

## 5. Continuity: last frame of beat N = first frame of beat N+1

**WHEN** beats meet **DO** plan the seam as its own task: carried element's state at last frame of A (position, size, velocity, blur, ground, text) = frame 0 of B **because** the cut disappears and beats read as one take. Devices, strongest first: carried object; same pose and velocity; same layout geometry; transition starts in A, finishes in B; blur-matched cut; running voice-over; effect becomes environment. Evidence table: `director-worksheet.md`.

Per seam: (1) name carried element + device; (2) write A's exit state, last 1–3 f (x, y, size %H, velocity, blur px, ground hex, text); (3) B's frame 0 equals it, plus ≥1 other object already moving; (4) ground flip via growing object/band, not flash; (5) cut at max velocity or just before a hold, never after a settle; (6) VO spanning the seam: mark the word on the cut.

**WHEN** chapter/act changes **DO** ground change + carried object (transitions.md T1+T15), never title/number/label **because** numbered chapters are page furniture (page chrome is never part of the film). **WHEN** a beat ends **DO** end mid-motion (line sliding, lockup contracting, cursor arriving) **because** the next beat inherits momentum. Exception: brand close with living hold 0.6–1.4 s (gate G3). Calm endings are valid for calm brands (~22/51 human films end quietly; slop.md Part 1b).

## 6. Energy and attention curve

Plan the curve whole-film, place one peak. Inside a beat, the strongest frame is the one the eye waits for — first full assembled line (hook), brand pop (turn), cause–effect frame (proof), sign-off slam or cut before release (cta); positions per role in `director-moments.md`.

**WHEN** curving **DO** put the strongest frame at ~60–75% (brand slam/biggest push); before it, rise — beats shorten, entrances travel less, cadences tighten **because** acceleration reads as arrival. **WHEN** holding **DO** hold only after payoff, for read length; elsewhere micro-drift (1–2 px/f line drift, 0.4% shrink steps, ticking counters, dot-grid 0.02 W/3 s) **because** a static frame reads as a slide. Rule: **no dead frame**, not constant motion — a held frame keeps one living thing; a *designed breath* (0.6–1.5 s, stated reason, before a payoff) is wanted. (motion.md's 99%-of-frames figure is for 3–7 s moments, not a whole-film target. Corpus outlier M946 holds 3.7 s with life — not licence past the 1.4 s gate.)

**WHEN** spending scale **DO** spend once: 1–2 moments bigger than frame, rest small (most type <¼ frame height), ending usually smaller than climax **because** scale is intonation (law 7 is decelerating arrival, not a giant cropped first word). **WHEN** spending overshoot **DO** at most one springy payoff whole-film (few % to 12%, one object); decelerate the rest, no overshoot beyond motion.md R1.10 `popOver` leans **because** bounce everywhere is bounce nowhere. Most films: none or one. **WHEN** nearing the end **DO** shortest transition, longest lingering object — scenes shorten, lockup lingers within G3 **because** the sign-off is thrown, then left with the viewer.

## 7. Storyboard worksheet (fill before writing code)

Header once, one row per beat; blank = undecided. Full tables, example row, device evidence and check wording: `director-worksheet.md`.

**Header:** PAGE · one true thing · shape + two rejected (why) · length (frames @30/s) · clock · grammar · type family/weights/scale %H · world per act (ground+source file, light, depth, texture, sound) · importance budget (max 25% at 3) · accent hex + ONE meaning · second signal colour + meaning · carrier · cursor · hero moment (frame, beat, how) · overshoot spent on.

**Beat row:** # · Role · Importance · Buys: the viewer … · Picture with text covered · On-screen copy · VO line · What moves · Enters how · Exits how · Transition into next · Carried object · Frames (start–end, len). "Picture with the text covered" = what you see with words removed; "a flat colour", "a card on a flat colour", "a block of text" are rejected — no picture yet.

Checks: (1) lengths sum to target, 90–210 f each (type-only hook 60–90 f; cta-on-action 2–3 s); hard gates cta ≤25%, hold 0.6–1.4 s — short sum, add proof never logo. (2) Buys without "and". (3) Every seam carried + stated both ends. (4) One new thing per beat; accent ≤1 element/scene. (4b) Hard gate, proofs: readable object one per frame, ≥0.55 W, text ≥0.04 H, in a world — magnify by camera, not resizing UI; code-then-result = two shots or one camera move, not two panels. (5) Strongest at 60–75%; last beat lingers; no settle ending unless lockup alive. (6) VO one running sentence across seams; screen copy = next fragment only. (7) Chrome audit: delete every text that is not claim/UI words/logo (lint.mjs G5). (8) Picture audit: flat/card-on-flat/text-block -> redesign. (9) Carrier differs at every seam. (10) Decided or reached for? One sentence per choice why this brand/idea; unjustified = default. (11) Swap logo/colours: competitor still works -> category idea. (12) ≤25% importance 3; hero is one.

## Slop tells for this topic

Defaults to refuse (full 16-row table with evidence in `director-worksheet.md`): opening on logo/title/empty frame; five equal beats; isolated beats with crossfades; same easing/accent/cursor throughout; describing beats by effects; stretching beats to fill length; product in full browser chrome at frame 1; bouncing every pop and glowing everywhere; settled logo fading out; accent as decoration; numbered/labelled chapters and corner titles; claim-shape by default; flat swatch per act; every beat treated as important; logo-as-carrier-dot every time; dead holds for "reading time". Each is covered by a rule above — §0 importance, §3 opening/lengths/shape, §4 one-each system, §5 seams, §6 curve/overshoot, §7 audits.

## Detail Files

- `references/director-moments.md` — role lengths/mechanic counts, all 53 moments by role with seconds, the twelve buys, §5–§6 evidence (strongest-frame positions, holds, acceleration, micro-drift, overshoot, seam IDs). Open with `muse.read` for a precedent mechanic or buys/curve evidence.
- `references/director-skeletons.md` — corpus patterns, full eight-shape table, skeletons for 10 s / 15 s / 16–18 s / 20–30 s / 45–60 s with frames and evidence. Open with `muse.read` when choosing shape or length.
- `references/director-system.md` — §4 full tables: clocks, smear/crisp/shutter numbers, between-act ground grammar, seven accent meanings, carrier/cursor examples, world template. Open with `muse.read` when setting the film-level system.
- `references/director-worksheet.md` — full worksheet: header and beat tables, filled example row, continuity-device evidence table, checks 1–12/4b word-for-word, and the full slop-tells table. Open with `muse.read` when filling `STORYBOARD.md`.
