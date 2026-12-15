# Director detail: film-level system decisions (full tables)

Evidence tables for `director.md` §4. Open this file with `muse.read` when setting the film-level system before any beat: clock, motion grammar, type scale, ground strategy, accent meanings, carrier and cursor examples. The main file keeps the decisions and the hard rules; this file keeps the evidence tables.

## 1. One clock

Pick a frame rhythm and keep every layer on it.

| Clock | Use when | Evidence |
|---|---|---|
| Smooth (24–30 fps interpolation), stepped only for counters and glitches | product explainer, UI-heavy, premium feel | M913, M939–M940, M964–M966 |
| On twos (every pose held 2 frames, 15 fps look) | indie/technical, hand-posed or typographic sets | M947–M949, M967–M969, M945 |
| Split: drawn/posed items on 12 fps, camera and type on 24 fps | one film wants both mechanical and hand-drawn | M933–M934 |
| 60 fps smooth | brand morphs and extreme zooms where smear would show | M921–M924, M973–M974 |

## 2. One motion grammar

Smear/blur on fast moves, crisp hard steps, or camera shutter blur: one of the three per film, never mixed.

- Smear film: directional smear along the travel vector for 1–6 f (3 to 65 px) on every fast move (M916–M920, M926, M929, M931, M937). Implementation: motion.md R4.1, R4.2.
- Crisp film: flat vector, no motion blur, camera snaps in one frame then a 0.3–0.6 s tail (M913, M914, M921, M934, M939, M962–M969).
- Shutter blur: render with `scripts/render.mjs --shutter 180 --subframes 8` so every moving thing gets real motion blur from the camera model (smooth, continuous films only; it replaces per-element smear, motion.md R4.8).

## 3. Type family and role scale (evidence note)

Type rule and role-scale table: `director.md` §4 item 3. Evidence basis: M921–M974; the full table with weights and tracking is layout.md §4. A serif against a sans UI as a deliberate second voice is acceptable for one emotional line per film (M933–M935).

## 4. Ground strategy (between-act grammar)

Ground rule: `director.md` §4 item 4. Between acts the measured grammar still holds: light to dark to light (M921–M924, hard cut or growing object between), dark bookends around a light middle (M930–M932), light world / claim colour / near-black sign-off (M925–M929). The ground only changes at a hard cut or by a growing object; never by a flash or crossfade (M922 bead to disc, M924 sweeping band). Where a ground must change inside a scene, ramp one straight colour track over 0.5–0.7 s (15–21 f) timed to what leaves (M926).

## 5. One accent, one meaning (meanings seen)

Greys plus one hue spent only where that meaning is true.

| Accent meaning | Evidence |
|---|---|
| "the AI is acting" (typing, scan, sweep, shimmer, halo) | M913, M914, M916–M920 |
| "this is arriving" (new word tints, decays to ink in 6 f to 0.3 s) | M966, M967, M973, M974 |
| "ON" (switches) with a second hue for "result/authorised" | M933–M935 |
| "the argument noun" | M936–M938 |
| "event marker" (drag, drop, one word) | M930–M932 |
| "done" in green, separate from the acting hue | M916–M920 |
| "gain" in green, semantic only | M921–M924 |

## 6. Recurring carrier object (examples)

One object that survives cuts: a dot (M962–M963), a disc (M942–M944), a card (M930–M931), a caret (M948–M949), a headline string (M918–M919), a five-dot ring (M926–M927), a mascot that marks the agent's position in the job (M916–M920), a bead (M922). Choose it at the system stage if the film shape is a chain of handoffs, so every seam has something to carry.

## 7. Cursor art (examples)

One designed cursor per film, vector, never the OS arrow: custom arrowhead (M914), white glove on dark / black arrow on pale, switched by ground (M930–M933), paper-plane (M959), glossy 3D arrow (M956), flat arrow with name pill (M953). Hand vs arrow evidence: hand-swap-before-click suits playful hand-posed films (M928, M930, M931); a single persistent arrow, never a hand, suits product-demo films (M914, M942, M969).

## 8. The world per act (template)

World-per-act rule: `director.md` §4 item 8. The hero-moment toolbox (real 3D, a generated surface plate, a physical sim, a dense composition) is in world.md.

| Act | Ground (a surface from the capture or a made one) | Light (one source, direction, falloff) | Depth (what is near / far, what is defocused) | Texture (grain, paper, glass, none on purpose) | Sound (bed, silence, the first big hit) |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
