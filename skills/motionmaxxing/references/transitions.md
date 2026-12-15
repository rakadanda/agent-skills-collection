# transitions.md: how beat A becomes beat B

See also: motion.md (eases, whips, camera, shutter), ui-demo.md, type.md (line replacement), close.md (endings), director.md (continuity/handoffs), world.md (grounds are surfaces), slop.md Part 1b (when a fade is right), layout.md §0 (a chapter break is never a label).

53 measured moments (M913-M974): nearly every join is a hard cut made invisible by motion, a carried object, a wipe crossing the cut, matched blur, or an effect becoming the next scene. Scene crossfades do not occur in this corpus; default, not law: a calm brand voice, a dissolve that *is* the meaning, or a focus-pull blur may fade (slop.md Part 1b). Eases/durations: motion.md. Line type: type.md. Full mechanics/evidence: Detail Files.

Conventions. Time as `s (f@30)`; 1 f = 0.033 s, 3 f = 0.10, 6 f = 0.20, 10 f = 0.33. Positions normalised (x, y in 0-1), sizes % of H or W. Rules: **WHEN** -> **DO** -- *because* effect (IDs).

---

## 1. Anatomy of a cut

1. **A accelerates into the cut** (last 3-8 f): growing exit steps, biggest shrink step on the final frame, blur/smear ramping, action peak (M959, M938, M944, M920).
2. **The cut**: one frame, zero fade. 96% of moments have hard visibility switches (median ~20 cut-frames/moment), 25% of exits are hard steps (MEAS).
3. **B's first frame is already moving or built**: card sliding 105 px in frame 1 (M914), modal at 1.42x zooming out (M918), word half-risen (M938), hero mid-open (M933), layout pre-built then moved (M940).
4. **Optional 0-3 empty frames**, vector continuing (M916, M919, M936).
5. **B's entrance continues A's vector**: new word drifts up-left after the up-left whip (M916); the smear that ends A starts B (M925 -> M926).

**R1.1** WHEN you plan a cut -> DO author it as a pair: spec A's last 6 f and B's first 6 f together (object, position within ~0.02, scale, colour, blur, ground, velocity), then draw both -- *because* something concrete is identical across every handoff in the sample.
**R1.2** WHEN a clip ends -> DO end on a peak (peak velocity, maximum compression, still-shrinking lockup, half-faded field) -- *because* the next clip inherits momentum; settled endings only in M946 (3.66 s living hold) and M968 (0.67 s static lockup).

Step numbers in full: `transitions-detail-cut-carry.md` §1.

## 2. Catalogue (condensed)

**T1. Hard cut on motion.** Cut mid-move at peak velocity, never on a settled frame. A accelerates, cut lands on its fastest frame (button edge 0.37 -> -0.16 W in 5 f, M919; whip cut mid-smear at 65 px, M916); B opens in motion (M914, M918, M913); an empty B arrives built, then moves (M940). Default at any boundary. Eye: velocity/direction. Full: detail-cut-carry T1.

**T2. Carried-object match cut.** Same object/layout, same screen position and pose both sides: match position within ~0.02, scale, colour, velocity; start B mid-motion. Dot (0.28, 0.50) -> (0.27, 0.50) (M962 -> M963); empty #0B0B0B card -> same card (M914 -> M913); caret x 0.50 -> typed-prompt scene (M948 -> M949); smeared orbit, 35 px tangential smear (M925 -> M926); typed value through four clips (M921-M924). Use when two clips must read as one take. Eye: the unchanged object. Full ~14 matches: detail-cut-carry T2.
**R2.1** WHEN a film has several moments -> DO choose one carried object per boundary (caret, dot, card, headline, cursor spot, ground colour, text string) and record it in a handoff table -- *because* 15 different looks still read as one piece (M947-M959, M913-M920).
**R2.2** WHEN the recurring character exists -> DO dock it into a UI slot each time, scale changing up to 6x (disc 0.25 W -> 0.22 W -> 0.036 W -> 0.10 W -> 0.04 W) -- *because* the viewer follows one object (M942-M944).

**T3. Effect becomes the next scene.** What finishes A is B's ground/surface. Burst -> ground: 0.37 -> 0.81 W, blur 3 -> 25 px/5 f, B frame 0 is the burst as a black band with lavender strips, full frame by 0.30-0.33 s (M943 -> M944). Bead -> disk: 0.04 W bead x1.5-2.2 per 0.05 s, 0.58 W disk, white by 4.23 (17x) (M922). Centre dot -> surface (M935, M962, M954); dark band, cut inside it (M924); feathered wash -> pale gradient, never solid (M938). Eye: the effect's growth/direction.
**R3.1** WHEN the ground must change -> DO make A's last effect fill the frame and become B's ground -- *because* the change has a cause and a direction; never a white flash (M922, M924, M943, M938). Full: detail-cut-carry T3.

**T4. Container replacement.** Old container contracts ~9% (0.70 -> 0.64 W, 0.13 -> 0.12 H, biggest step last frame, pointer riding it), new container replaces it at full size (0.83 x 0.85, x 0.09, y 0.08) with 0.02 W halo; ground one step darker (#ECEBE3 -> #C4C2B1) (M969). One-frame placeholder capsule 0.30 x 0.06 W/H, x 0.35-0.65, y 0.74-0.80 (M966); one-frame empty card (M914 -> M913). Eye: container outline/position.
**R4.1** WHEN the next scene is a result in a box -> DO contract on `M.ease.gentleIn`, replace at full size + halo + one-step ground shift; 1-f placeholder if B needs a beat -- *because* the cut is the proof of the click; no frame spent loading (M969, M966). Full: detail-cut-carry T4.

**T5. Grey/flat dip hiding a theme flip.** 4-f dip (24 fps): wash 30% -> 65% -> ONE flat #7D7D7D frame -> dark under grey veil -> clear. Same object magnified ~1.5x and inverted across the dip; its motion carries over (pill 0.32 -> 0.56, peak 0.04 W/f, no overshoot) (M916). Intra-scene variant: hard plateaus 0.3-0.4 s, 1-f gaps (M944). Eye: continuing pill + same object at 1.5x.
**R5.1** WHEN a theme flip would show -> DO hide it in a 4-f flat grey dip, not a black cut, and carry the motion across (M916); intra-scene state changes: plateaus, never cross-fade (M944). Full: detail-cut-carry T5.

**T6. Blur-matched cut.** Exit ends blurred, entrance starts more blurred: shrink 1.0 -> 0.25, opacity 1 -> 0.42, blur 0.7 -> 18 px, cut into an 80 px smear, bottom -> top focus wipe 4 f, no white frame (M937). Whip version: last 3 f blur 8-20 px, ~100 px smear, 1-f discontinuity into ~2x blurred view, sharpens ~8 f (M931). Smear films only; crisp films use T13. Eye: blur level/direction.
**R6.1** WHEN you cut between zoom levels with blur -> DO ramp exit blur 3-8 f, start entrance at >= exit blur (18 -> 80 px), resolve ~8 f (0.27 s) -- *because* equal-or-greater incoming blur hides the discontinuity (M937, M931). Full: detail-wipe-blur T6.

**T7. Wipe that starts in A and finishes in B.** Grey-to-white gradient sweeps down in A's last frames (max ~0.43 H); B frames 0-2 hold a blurred remnant of A, white finishes by 0.10 s (M930 -> M931). Feathered wipe in B's ground: feather 0.31-0.42, 0.56-0.6 s (short wash 0.28-0.32 s), B ground colour (#F1F7F9), under-wipe text sharp/static, next hero starts 0.1-0.12 s before completion, direction rotated across the film, starts 0.1-0.2 s before the voice ends (M939, M940). Use for two content-heavy scenes; T1 when B is empty/one frame. Eye: wipe edge + incoming hero overlap.
**R7.1** WHEN two content-heavy scenes meet -> DO start the wipe in A, finish in B's first 3 f over a blurred remnant, paint it in B's ground, feather 0.31-0.42 -- *because* overlap kills dead time; the wipe reveals rather than erases (M930, M931, M939, M940). Full: detail-wipe-blur T7.

**T8. Mask / clip-edge wipe through glyphs.** Clip edge or soft mask sweeps through text/logo, erasing and revealing mid-glyph, no crossfade. Erase: clip inset-left 0 -> 100% in 5 f accelerating (M962). Two soft masks, question -> name: erase front ~0.1 s ahead of reveal front (a breath), reveal edge 25-45 px mint, peak ~60 px/f (M926). Centre-outward erase (M947); status-line wipe 0.16 s + check drawn 0.08 s (M919); surface reveal/collapse, content cropped never stretched (M944, M943). Eye: moving mask edge.
**R8.1** WHEN a line is replaced by another thing -> DO sweep a clip edge (5 f, accelerating) or two soft masks, erase ~0.1 s ahead, never crossfade -- *because* mid-glyph cuts feel physical (M962, M926). Full: detail-wipe-blur T8.

**T9. Stair / block wipe.** Front advances in whole grid jumps (80 px = 0.06 W), no interpolation: 3 stacked rects (core ~0.8, bands ~0.44/~0.2 opacity), glyphs white in core / grey in bands / charcoal outside; text reveals behind the front (+1 glyph/f) (M937). Brand-motif version: stair-edged white wave floods left, world jerks left by accelerating offsets (M946, T3). Use when the world is a tile grid or stepped brand shape. Eye: stepped front. Full: detail-wipe-blur T9.

**T10. Pixel / mosaic dissolve, stepped coverage.** Real hard-edged cells, no opacity. Field -> logo: cells 0.025 -> 0.02 W, coverage 90 -> 60 -> 35 -> 10 -> 0% over 0.33 s, bottom-up (M965). 12x12 grid peak 2 f, retreats to corners in 3 steps (M968). Logo/number resolves L -> R through 12-15 px squares and ASCII (M945); flame silhouette filled with 2-3 px dots on a 6 px grid (M946); ground dots ~50% then drop out in place (M927, M963). Eye: cell grid/front.
**R10.1** WHEN you dissolve a field -> DO use cells 1.5-2.5% W, stepped coverage 90 -> 0% over ~0.33 s (bottom-up, or grid to corners in 3 steps/0.27 s) -- *because* pixel occlusion reads as craft, opacity as default (M965, M968). Full: detail-wipe-blur T10.

**T11. Zoom-through / dive into a logo detail.** Scale 1 -> 21.9x in 0.533 s at constant octave rate (motion.md 6.6); translation follows the underscore, not centre: it becomes a white pill (0.68 H at 0.73 s, 0.93 H at 1.08 s); fade in place 3 f, 3 blank frames, container zooms OUT to rest over 0.62 s (M974). Related: zoom to button x4.39, slides out left (M919). Use brand -> product. Eye: the dived-into feature. Full: detail-scale-ground T11.

**T12. Pull-back reveal with snap.** Magnified fragment (card at 3.3x), editor fades up behind it over 0.48 s, pull-back starts slowly, 1-f snap (2.50 -> 1.41, ratio 0.56), 0.56 s settle to 1.0 (M913). Variants: two-surge pull, near-stall (M937); card expands, children whole (M939). Pull released 0.40 s after completion (cause -> effect). Eye: fragment staying in frame as camera retreats. Full: detail-scale-ground T12.

**T13. Whip pan, content changes during the whip.** Median 8 f, peak ~13% W/f at t 0.25. Crisp: world 0 -> -1000 px, 49% of travel in 4 f around the peak (12.9% W/f), no blur, badge constant = pan not zoom (M934). Smear: blur builds, ~100 px smear last 3 f, 1-f discontinuity (T6) (M931, M916); form jumps ~260 px/1 f, screen-fixed headline lands (M958). Use between regions of one UI or two UIs on one ground. Eye: constant-size anchor or continuing vector. Full: detail-wipe-blur T13.

**T14. Scale cut.** One-frame scale change, never a zoom tween, content change in the same frame: 0.037 -> 0.136 W (3.7x) in 1 f, background keeps its own drift 0.07 W/s (M964); text 1.00 -> 0.42x -> 1.57x with copy jump (M949); ONE 50% double-exposed frame then 2.33x (M943); 1.0 -> 2.46x mid-typing, peripherals step to blur/opacity same frame (M923). Eye: unchanged object at new size.
**R14.1** WHEN you change scale -> DO decide camera vs edit: tween = "camera", 1-f cut = "different distance"; for the cut change content same frame, background keeps own scale/drift -- *because* interpolation announces itself, a snap reads as editing (M949, M964). Full: detail-scale-ground T14.

**T15. Ground flips by act.** Ground inverts at an act boundary, always caused or hidden: growing object (T3, M922), gradient wipe (M930 -> M931), band sweep (M924); hard cut with name slammed from 3.5x (M932, M929); grey dip (M916, T5); 0.5-0.7 s sRGB ramp timed to what leaves (#ECEEEB -> #41977F, M926); act cuts dark -> cream -> one-step-darker cream (M967 -> M969). Ground = surface, not a swatch; act never numbered/labelled (layout.md §0).
**R15.1** WHEN the ground must flip -> DO flip with a growing object, band/wipe, cut hidden in fast motion, or 0.5-0.7 s ramp timed to what leaves; never flash/crossfade -- *because* the flip then has a cause and direction (M922, M924, M926). Full: detail-scale-ground T15.

**T16. Localized glitch rectangles (<= 6 f) as a bridge.** Black static rectangles over part of the frame bridge a UI -> logo cut: 6 f, re-randomised every frame, ~1 rect per 2 f, localized; the logo cut sits inside the middle rect; logo size/centre match the contracting UI (0.16 W card -> 0.11 W mark) (M932). Variants: 0.07 W squares in packets of 1-3 blinking 1 f (M930); 5 rects stepping every 2 f, never tweened (M929). Use UI -> sign-off, glitch on-brand only. Eye: matched size/centre. Full: detail-scale-ground T16.

**T17. Occlusion (rising card covers old content).** Surface rises/slides over previous content, nothing fades: top edge y 0.96 -> 0.35, 62% of travel in first 0.13 s (peak 0.22 H/f), no overshoot, hides headline/object bottom-up (M916). Blank card inserted at TOP, text 2-4 f later, stack shoved down in jumps (M940); cards overlap headline letters (M941); black band expands vertically, strips slide up (M944). Use when new scene is "on top of" old. Eye: surface edge. Full: detail-wipe-blur T17.

**T18. One-frame double exposure / ghosts.** 1-3 f where A and B coexist: ONE 50% frame (buttons grey, cursor old spot) then hard close-up (M943); 2-f ghost headline, thumbs shifted 30-60 px outward frame 1 (M942); 2-f ghost old word behind new hero (M947); 1-f word card at centre (0.46, 0.53) opening next scene (M957); 1 f of A then black (M959). Use when the cut should be felt, not seen. Eye: surviving ghost. Full: detail-cut-carry T18.

**T19. Hard replacement of a word or line.** No transition: drop leading words in single frames without re-centring, add new at 0.92/1.08/1.24 (M914); phrase hard cut (M920); wind-up 0 -> 95 px with 24 px smear, replaced at f51, max 1-f gap (M929, M936); words vanish 2 f apart (M964); exits 1 f apart, 3-4 f each, overlapping next entrance ~2 f (M938); per-glyph flip, old squashes to hairline, new grows from baseline hairline, fixed left anchor (M973); logo+name swap same frame (M955). Eye: fixed anchor (left edge, centre, carrier dot). Full: detail-cut-carry T19.

**T20. Strobe / reel flip (montage bridge).** Plates flip on a rhythm to read as range/volume: 14 plates, first 2 f then 4 f each (~15/s), hard switches, entered on peak-velocity cut, exited by hard cut (M948); 13 card+badge pairs, syncopated 4/2-f (~9/s), scale 0.30 -> 1.0 (M967); services every ~11 f (M955). Eye: fixed container + rhythm. Full: detail-scale-ground T20.

---

## 3. Choosing a transition

### 3.1 Decision table (by what changes)

| What changes | First choice | Alternatives | Numbers to start with |
|---|---|---|---|
| State only (same UI, new moment) | T1 + T2 carried object | T18 ghost | cut at peak velocity; B starts mid-move |
| Ground (dark <-> light) | T3 effect becomes ground | T15 band-hidden cut; T5 grey dip | bead x1.5-2.2/0.05 s, 17x; dip 30 -> 65 -> flat -> veil |
| Scale (different distance) | T14 scale cut + content jump | T12 pull-back snap | 3.7x in 1 f; snap 0.56-0.77 + 0.3-0.6 s tail |
| Subject (text/UI -> UI) | T7 wipe finishes in B | T4 container; T17 occlusion | feather 0.31-0.42, 0.56 s, B's ground |
| Text line -> text line | T19 hard replacement | T8 clip-edge wipe | 1-f replace; sweep 5 f |
| Act / chapter | T1 + T2 (ground change + carried object, never a number/label) | T15 flip; T16 glitch | claim 1.5-3.0 s; product same or longer |
| Brand -> product | T11 zoom-through | T12 pull-back | x21.9/0.53 s, 3 blank f, zoom-out 0.62 s |
| Product -> brand/sign-off | T4 + T16 + T1 | T14 slam from 3.5x | UI to 0.53x, mark built 7 f, name from 3.5x |
| Field/texture -> logo/number | T10 pixel dissolve | T9 stair wipe | 90 -> 0% in 0.33 s; 80 px steps |
| Words -> continuing icon | T19 + gap-matching | T3 | gap = badge width (M958) |
| Question -> answer/name | T8 two soft masks | T19 | erase leads reveal ~0.1 s |
| List/form -> result | T4 container replacement | T17 | 0.70 -> 0.64 W, then full-size replace |
| Montage of styles | T20 strobe | - | 4 f plates, first plate 2 f |

### 3.2 Rules

**R3.2.1 No crossfades between scenes.** WHEN you leave a scene -> DO hard-cut it, feather-wipe it in the next ground, or let an effect become the next scene; fade only a single object (headline 0.75 -> 0.18/4 f, last phrase linear 10 f, ghost) or a single identity swap on a shared centre (icon 8 f M973; dial/rings 8 f M936) -- *because* "no cross-fades anywhere" holds across the sample; the only whole-scene overlap is ONE 50% frame (M943). A fade is allowed where the object is the same and its motion continues across it.
**R3.2.2 Cut cadence.** WHEN you set scene lengths -> DO cut inside a beat every 0.3-2.3 s (0.33 beat grid, 0.36 item swaps, 0.7-1.3 stinger, 1.5-2.5 claim/product), claims 1.5-3.0 s with product same or longer, shorten toward the end, last scene lingers (1.70/1.50/0.80/1.44 s, M929) -- *because* rhythm is built from the pace of cuts (M947 beats 1.30/1.07/0.70/0.43 s; M962, M953-M959).
**R3.2.3 Beat grid.** Music-led: DO cut on a constant interval (10 f = 0.333 s x4), state complete at the cut, secondary detail echoes 1-3 f later in two waves (even +1 f, odd +2 f); ~11-f drum for list swaps; syncopated 4/2-f for reels (M962, M955, M967, M948). Voice-led: DO land onsets on the spoken word, wipe/reveal starts before it (wipe leads voice 0.16 s; reveal completes 0.16 s before spoken) (M925-M927, M939) -- *because* the viewer hears the cut as part of the line.
**R3.2.4 Both sides planned together.** WHEN you write a transition -> DO fill one handoff-table row before animating (R1.1 fields, plus carried element, cut type, cut frame) -- *because* the cut works only if A and B were drawn together (M921-M959).
**R3.2.5 Brand's own shapes.** WHEN you design a transition -> DO build it from a shape already in the film: logo wave (M946), brand-colour cell grid (M965, M968, M937), dot/ring (M926, M962), bead on device rim (M922), glitch rect only if glitchy (M932), stripe band (M965) -- *because* a generic wipe reads as template, the film's own geometry reads as authored.
**R3.2.6 One grammar.** Crisp steps (no smear): DO T1, T2, T4, T9, T10, T14, T19 + content-in-whip (T13 crisp). Smear: DO add T6 blur-matched whip -- *because* mixed grammars read as different authors (motion.md R4.1).

## Slop tells (short; full table in `transitions-detail-scale-ground.md`)

Crossfade A->B -> hard cut on motion / feathered wipe / effect-becomes-ground (fade only per slop.md 1b). Chapter number/label -> ground change + carried object. Dissolve cards by default -> hard cut on a moving frame. Cut on settle -> peak velocity, B opens mid-move. Fade white/black for ground change -> bead->disk, band, 4-f grey dip, 0.5-0.7 s ramp. Generic wipe bar -> film's own shape. Zoom-tween -> 1-f scale cut + content jump, or snap + tail. Fade headline out/in -> hard replacement or two soft masks. Logo dissolved over 20 f -> pixel coverage 90 -> 0%/0.33 s or dive-through. Spinner -> 1-f placeholder or full-size container. Independent scenes -> carry one object, handoff table. Cut every 4 s -> 0.3-2.3 s on beat grid/words, last lingers. Full-frame glitch -> localized rects <= 6 f. Blur-cross-dissolve a zoom -> blur-matched (18 -> 80 px, ~8 f).

## Detail Files

Open with `muse.read` when the short rule is not enough.

- `transitions-detail-cut-carry.md` -- §1 in full; T1-T5, T18, T19 in full: all measured matches, burst/bead/band, container, dip, ghost, word-replacement numbers with IDs. Open for hard-cut/carry/container/dip/ghost/word work.
- `transitions-detail-wipe-blur.md` -- T6-T10, T13, T17 in full: blur ramps, wipe/feather/voice-lead timing, mask fractions, stair/pixel steps, whip %, occlusion travel. Open for blur/wipe/mask/pixel/whip/occlusion work.
- `transitions-detail-scale-ground.md` -- T11, T12, T14-T16, T20 in full: dive/snap/scale-cut numbers, ground-flip ramps, glitch sizes/timing, strobe timings; plus full slop table. Open for dive/pull-back/scale-cut/ground-flip/glitch/montage work.
