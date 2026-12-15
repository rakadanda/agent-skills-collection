# 3D motion, order and shading — free groups, hinges, painter, fades

Detail for `3d.md`. Open when a part breaks off, flexes, or shading/order misbehaves.

## Free groups: parts that break off

`T.group("pod", { parent: dial, free: { origin } })` — rigid body whose pose figure sets every frame. At rest (`null`) sits exactly where built, attached: parent carries it. To break off, start setting pose relative to parent: no single-frame change because first value is identity.

- **Falling onto turntable:** keep parent as turntable group, piece lands then turns with it. Flight as pure function of time (`breakAt(t)`: somersault about centroid, ballistic arc, flush landing via `TURN.floorOf`, decaying slide+yaw). Pure function sampleable by build/audit, playable backwards.
- **Falling off onto bench:** switch to world with `controller.detach(name)` → `{world:true,R,t}` continuing current pose, integrate from there.
- **Order:** free parts paired at runtime with every part of their layer (screen box, then GJK plane cached per relative pose); intra-group pairs planar. Cycles among free parts possible in principle; audit samples clips and reports.
- **Proof:** build gets clips in `poses()` (every frame of break at several turn angles); audit gets same clips (`clips`). Audit poses every shape in every clip frame, checks clearances vs live+static (`posed`), order, cycles, continuity.

## Hinge chains: hands and fingers

Each link is hinge group parented to previous (`T.group("f0.j1", { parent: f0j0, hinge: { point: J1, axis: w, range } })`). Wrist = hinge carrying palm; thumb base = hinge (vertical axis) carrying thumb chain. Drive chain from one figure value via `follow` (`lift` → three angles).

- Pairs on different links solved at build where possible: pair whose swept volumes over build's `poses()` have plane in common ancestor's frame with margin ≥0.1 becomes **framed** plane (no runtime GJK). Only near-joint pairs stay dynamic (GJK, warm-started, cached while relative pose unchanged). So `poses()` must cover motion: gesture outside sampled range → audit `unseparated` names pair ("framed plane: … add it to poses()").
- Keep ranges physical/small: three-link finger ±5°/joint already reads as hand moving; 20°/joint needs every route/contact re-proved.
- Route on hinged link carries link's pitch range (see Binding part rules in `references/3d.md`): `endon` and bend bound use reachable tilt, not rest tilt. Horizontal 90° bend R=8.6r on ±12° hinge fails `folds`/`self` (needs 21r at 12°). Straight into junction box, or move bend to parent.

## Painter's order and why it is correct

Every pair that can overlap gets one relation: plane fixed in shared group (planar), plane fixed in common ancestor frame (framed), GJK plane each frame (dynamic, different groups moving relative), or skip (neighbouring chunks of one route). B in front of A when `n·V > 0` in that frame. Order = stable Kahn sort keyed by previous frame's order; on stall, edges between parts whose exact screen hulls are apart (or touch within 0.1px) dropped; remaining stall = forced pick, counted, fatal by audit.

Correct because two disjoint convex solids whose projections overlap are both hit by some view ray, and a separating plane crosses that ray once. Flicker-free because plane relation flips only when plane edge-on, then footprints lie opposite sides of a line: swapping changes no pixel. Edge-on relations (`|n·V| < 1e-7`) add no edge.

## Shading and fades

- Flat faces (prism sides/caps, ball flats) use kit thresholds (`EB` upright prisms, `LB` otherwise) via smoothed staircase: face holds kit tone except within ±0.035 of threshold, crossfades 64 steps/band (`data-q`, 0…256). Fine step keeps chrome high-contrast bands smooth.
- Continuity line measures unrounded geometry. Page writes paths rounded 0.01px (edge moves ≤0.005px, below device pixel), but on rounded paths long edge rounding steps never shrink, halving test once read large flat faces (example palm, desk fan 21-tall prism arms) as jumps not there. `orbit` switches runtime exact (`TURN.exact(true)`) for continuity line, back afterwards; large flat faces fine on turning groups.
- Curved surfaces always analytic iso-light bands (`labelledArcs`), never facets. Capsule domes nested hulls; balls with flats clipped caps. Bands born at zero width.
- Faded-line slots hold ribs/bevels: alphas quantised 1/32, as many slots as build's orbit sweep shows a set needs.
- `lit: true` uses lit tokens; with material, material's lit set.
