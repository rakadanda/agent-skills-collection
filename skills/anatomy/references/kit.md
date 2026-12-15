# Kit API

Everything is in `kit/iso-kit.ts`, with the same API in `kit/iso-kit.mjs`. World `[x, y, z]`: x/y on the floor, z up, ~1 px units. Screen `[sx, sy]` in the viewBox. Paths return as SVG `d` strings, rounded to 0.1.

§1–§15 below keep the rules you apply on every figure (numbers are stable — `craft.md`/`verify.md` cite §§10–12). Complete signature tables live in the detail files under [Detail Files](#detail-files); open one with `muse.read` for an exact signature.

| File | Use it for |
|---|---|
| `kit/iso-kit.ts` / `.mjs`, `kit/iso.css` | Core: camera, solids, parts, SVG renderer, card/page, `ISO_CSS`. |
| `kit/lathe.mjs` / `kit/tube.mjs` | Round parts on any axis (§10); pipes and cables (§11). |
| `kit/audit.mjs` | Recorder, depth settling, geometry audit (§12). |
| `kit/gl.mjs` | WebGL shaders inside the drawing (§13). |
| `kit/turn*.mjs` | Optional turning-groups 3D mode (§15). |
| `kit/react/draw.tsx`, `live.tsx` | React components and live hooks (§9). |

## 1. Types
```ts
type Flat = [number, number];            // screen point
type Point3 = [number, number, number];  // world point
type Plane = [number, number];           // floor point (x, y)
interface Plan { x: number; y: number; w: number; d: number; r: number }   // rounded rectangle on the floor
interface Projection { origin: Flat; scale: number; azimuth?: number; elevation?: number }
interface SolidPaths { fill; outline; crease; top; shades: string[4]; bevel?; seamless? }
type Tone = "hi" | "mid" | "lo" | "faint";
type LineTone = Tone | "lit" | "red" | "green" | "blue";
```

## 2. Camera
- `fitProjection(points, width, height, { pad = 24, headroom = 0, azimuth = 45, elevation = 30 })` centres and fits the points in the viewBox. Pass every extreme point — `boxCorners(plan, z0, z1)` and the tallest tip — or the figure is cropped.
- `depthOf(point, P)`: larger = nearer the viewer; sort ascending to paint back to front. Also `iso(point, P)`, `towardViewer(P)`, `screenRise(h, P)`, `cameraOf(P)`. Full table: `kit-core.md` §2.

## 3. Solids
All solids are prisms: a floor outline extruded straight up.

- `slabOf(plan, z, h, P, steps = 8, bevel = 0)` — a rounded box (`steps` = points per corner: 2–4 small, 8–10 large; `bevel` 0.3–1.6 adds a highlight inset on the top along the visible edges).
- `extrude(ring, z, h, P, { convex = true, bevel })` — any floor outline; `convex: false` for concave (fill becomes faces, not a hull).
- `cylinder(cx, cy, r, z, h, P, steps = 32, bevel = 0)` — round post/puck/knob. Plus `ringOf`/`roundedPlan`, `circleRing`, `insetPlan`, `corners`, `boxCorners`, `haloOf`. Full table: `kit-core.md` §3.

A `SolidPaths` holds `fill` (paper-coloured, hides what is behind), `shades[0..3]` (sides by facing to the light), `top` (lighter), `crease`, optional `bevel`, `outline`. `solidSvg`/`<Solid>` paint in that order.

## 4. Lines on faces
On horizontal faces: `onTop`, `lineOnTop`, `planOutline` (grooves/inlays), `ring` (screw rings, bezels). Anywhere: `segment`, `rise` (vertical), `pointsAt` (dots), `dotGrid` (perforations). Text on a face: `topMatrix` / `sideMatrix`, for `faceTextSvg` / `FaceText`. Full table: `kit-core.md` §4.

## 5. Parts library
- `knurl(cx, cy, r, z0, z1, count, P, inset = 0.4)` — vertical lines on the visible half of a cylinder. `coil(from, to, [cy, cz], r, turns, "x" | "y", P)` returns `{ back, front }` spring halves: paint back → rod → front.
- Seams and bands on a box go through `sideSeam(plan, z, P, steps = 8)`: the near half of the rounded plan at height `z`, wrapping the corners and ending exactly on the slab's vertical silhouette edges. Pass the slab's own `steps` and draw it as the slab's `inner`. Never a `segment` inset from the corners. `ringSeam(ring, z, P)` is the same for any outline; `sideArc` for a cylinder side; `sideRing(center, r, "x" | "y", P)` for a circle on a vertical face.
- Ticks: `topTicks` / `sideTicks` (ruler ticks growing from an edge, minor/major lengths), `radialTicks` (dial ticks; angle 0 points to −y, increasing clockwise from above). Full table: `kit-core.md` §5.

## 6. Moving things
- `translateAlong(P, [dx, dy, dz])` — a `"translate(x y)"` string that moves a pre-built group by a world offset. Use it for carriages, drawers, plungers and lifts.
- `holdStill(element, [dx, dy])` — gives every `[data-hold]` element inside `element` the opposite translate, so a clip stays put while its group moves. Call it with the same offset whenever you move an item that holds a `G.rodOut` clip.
- `axisVector(P, [1, 0, 0])` — the screen vector of one world unit; use it to turn pointer movement into world movement.
- Rotations about z cannot be done with a screen transform: rebuild the rotating paths for each frame or step. That is cheap for a needle, a pointer or a small part.

## 7. SVG strings (framework-free)
- `solidSvg(paths, { tone = "hi", crease = "faint", halo, lit, flat, className, inner })`. With `paths.seamless` (smooth lathe shading, `sphereOf`) the group gets `data-seamless` and per-tone 0.4 strokes, so abutting tone sheets show no hairlines. `inner` is line markup placed just before the outline — seams and weld lines that must sit under the silhouette stroke (the React `Solid` takes it too).
- `lineSvg(d, { tone = "lo", dotted, dashed, flow, className, free })`. `flow` animates dashes. `free` writes `data-free`, telling `scripts/lines.mjs` an end may stop on a bare face — only for printed-text rules, a needle's tail, a pointer's tip. Every other end must land on something.
- `dotsSvg(points, …)` — a point may carry opacity as a third value (how `dotsOf` fades a bolt circle). `fadedSvg(list, style)` draws alpha-carrying lines (from `ribsOf(..., { fade })`) for any texture fading toward a limb.
- `fadeLineSvg(points, { fade = [start, end], … })` — one line fading out over its first/last px instead of stopping, for a texture ending mid-face (a groove running out, a weld stopping short of a corner). Keep a ramp shorter than a quarter turn.
- Also `wireSvg` (connector with terminal dots), `faceTextSvg`, `groupSvg`, `figureSvg` (the `<svg>`; `label` is the accessible description — say what the object is and what it shows). Full table: `kit-core.md` §7.

## 8. Card and page
- `plateHtml({ fig, title, hint, readout, keys: [{ mark, label }], caption, body })` — the card. `mark` is one of `raised`, `flat`, `lit`, `edge`, `dim`, `dotted`, `dashed`, `red`, `green`, `blue`. The readout element carries `data-readout`, so live code writes to it.
- `pageHtml({ title, theme = "dark", body, script, width = 650 })` — a standalone document with `ISO_CSS` inlined. `ISO_CSS` is all the styles; `kit/iso.css` is the same text.
- Inline scripts from `scripts/inline-kit.mjs` (`export` stripped): `kitScript()` (prepend to `script` so live code can call kit functions), `glScript()` (`kit/gl.mjs`; after `kitScript()`, or alone if live code calls no kit function), `turnScript()` (3D runtime, internals prefixed `t3`/`T3_`), `fixedScript()` (`turn-fixed.mjs` + `canvas-painter.mjs`), `glSharedScript()` (`gl-shared.mjs`; its `glLayer` takes `untransformed`).
- One module script per page: live code must not redeclare `smooth`, `burst` or `settle` after `glScript()` — a second `const smooth` is a SyntaxError that kills the page.

## 9. React components
From `kit/react/draw.tsx` (server-safe): `<Solid paths tone crease halo lit flat className inner />`, `<Line d tone dotted dashed flow free />`, `<Wire from to via tone dotted dashed flow ends size />`, `<Dots points size tone pulse />` (a point may carry opacity), `<FaceText transform size tone anchor>`, `<IsoFigure width height label>`, `<Plate fig title hint readout keys caption>`.

From `kit/react/live.tsx` (`"use client"`): `useReadout()` → `{ anchor, say }`; `useLoop(tick, running)` → `kick()`; `follow(...)` exponential easing; `spring(...)` sub-stepped, true when settled; `useEased(target, seconds)`; `useInView`, `useStillness`, `asksForStillness`; `Stage` (adds `data-inview`). Full props: `kit-core.md` §9.

## 10. Round parts on any axis (`kit/lathe.mjs`)
`kit/iso-kit.mjs` builds prisms that stand on the floor. `kit/lathe.mjs` turns a profile around **any** axis — bells, chambers, flanges, valve bodies, pump volutes, pipe fittings, actuators at an angle, connectors on a vertical face. It returns the same `SolidPaths` as `slabOf`, so `solidSvg` paints it. Import it as `import * as G from "../../kit/lathe.mjs"`.

**Frames and meridians.** A frame is `{ o, a, u, v }` (origin, unit axis, two radial directions); a point is `(s, r, angle)` along/from/around the axis. `frameAlong(o, a)` picks `u`/`v`; `frameOf(o, a, u, v)` makes angles mean something. A meridian is `[s, r]` points; a third element `1` marks a smooth ring. `solidOf(profile, F, P, options)` closes a profile to the axis — the usual turned part. `disc`/`ringBand` make cylinders/annuli; `sphereOf(centre, r, P)` makes a seamless ball — use it for balls, not a smoothed lathe.

**Smooth shading.** Without it a curved profile shows a staircase of flat tone blocks. Any smooth vertex switches it on (`smooth` defaults to `"auto"`; one monotone Hermite curve drives normals, tones, silhouette and hull). Two rules:

- **Hand-typed knots are not a curve.** The Hermite is only C1: its slope plateaus at every knot and overshoots between them, so tone bands stall and lurch. Any curved body larger than a fitting gets an analytic profile with `smooth: { slope }` (or `{ slope, radius }`, which `bandsOf` passes to every band). The audit's `wobble` lists profiles smoothed without a `slope` whose slope turns between its ends.
- **Cut a long curved body with `bandsOf`**, never from separate `bandOfProfile` chords (own end slopes, tone steps at joints, kinked outlines). `bandsOf(profile, cuts, F, P, { slope, radius, ... })` shares one normal field, surface and facet count across bands; draw the outline once from `sidesOf(...)` with a small depth bias, each band's `seam` in its `inner`. Smooth shading is heavier (small ball ≈9 KB vs `sphereOf` <3 KB) — keep `rows` low on small parts. Raptor bell pattern: `kit-lathe.md` §10.

**Lines on round surfaces** draw only what faces the viewer, and seams go *under* the outline (`solidSvg(paths, { inner: lineSvg(arcOf(…), …) })`); appended after the solid, a seam cap notches the silhouette. `ribsOf`/`dotsOf` take `fade` so rows fade toward the turn instead of stopping mid-surface; `ribsOf(..., { seams: true })` ends a row on its seam arcs. A rod sliding out of a gland is one `rodOut(F, from, to, r, P, { stroke })`: clip with `data-hold`, move, `holdStill`, record `A.slide(F, from, to, r)`. Seat a flange on a curved body with `saddleOf`, or it leaves a rim gap. Full table: `kit-lathe.md` §10.

## 11. Pipes, tubes and cables (`kit/tube.mjs`)
```js
import { tubePieces, tubeSvg, ringsSvg, runsOf, crossingsOf } from "../../kit/tube.mjs";
```
`tubePieces(points3, radius, P, { maxLength = 30, spacing = 2.2, closed = false, breaks = [], gaps = [], caps = true, stripes = "auto", rings })` splits a 3D route into chunks of at most `maxLength`, each a 2D ribbon (paper body, shine, shade, two edge lines; neighbours overlap so no seam shows; shine/shade run onto the elliptical end caps). `radius` is a number or a function of `t`. `wide` is decided once per route, so a taper never drops its stripes at a joint. Full options: `kit-tubes.md` §11.

- **Anything that wraps a pipe splits it.** A collar wider than the pipe makes one chunk both behind and in front of it — no key can order that. Gap the pipe at the collar (`gaps: [[at - t/2, at + t/2]]`): far piece ends at its back face, near piece starts at its front face. `crossingsOf(points, centre, axis, radius)` gives where a route crosses a clamp disc.
- **Depth-sort each piece at its own depth:** key `G.dot3(piece.mid, G.viewOf(P))` among the solids it passes; short pieces (`maxLength` 6–18) where a pipe weaves, long ones for a flat ring. In a dense figure, record the pieces and let `orderKeys` (§12) settle them — don't tune keys by eye.
- **Textures follow the cross-section:** `rings: { pitch, twist, cross, fade, ... }` gives a braid/corrugation/wrap continuous through every joint, fading toward both limbs — never a dashed centreline. `ringsSvg(rings, tone)` draws a piece's rings alone.
- **The `pipe()` pattern:** 1) `fillet` the control points (bend ≈ 2.6 × r, ≥3; a valve/bellows needs a straight leg ≥ its body plus both fillet cuts); 2) collars first, their spans as `gaps`; 3) `tubePieces`, recording each chunk and each drawn run for the audit; 4) collars owned by the pipe (`owner`). `cable()` ends in a terminal dot or connector shell so it still lands on something apart. `.tb-*` fills are in `ISO_CSS`.

## 12. The audit (`kit/audit.mjs`)
```js
import * as A from "../../kit/audit.mjs";
```
**The one-line hook.** Make a recorder, let every drawing helper put its items and record its shapes into it, settle the keys, and end the build with `auditOrExit`:
```js
const R = A.recorder(P, { order: STAGGER, spring: SPRING });
R.put({ piece: "base", at: centre, bias: 0.1, svg, shapes: [R.solid(A.slab(plan, 0, 6, { name: "base.plate" }))] });
R.route("base.cable", route, 0.6, { piece: "base", gaps, limp: true });
A.settle(R, P);
R.items.sort((a, b) => a.key - b.key);
A.auditOrExit(R, P, { crowd: [] });
```
`node build.mjs --audit` prints the report and exits non-zero on any failing line; without the flag it returns at once. No `order` (nothing comes apart) reduces every explode check to the rest pose. `A.settle(R, P)` runs on every build: ray-casts overlapping pairs for true depth at rest, apart and in the replayed explode, and writes the painter's keys.

The audit measures, from the real recorded geometry, what the eye misses until a reviewer zooms in: a pipe/cable passing through something at rest, apart or in any explode frame; a flange floating off its mount; a part hanging or sunk into its neighbour; a route doubling back or pinching on screen; a bend/end landing on another line's outline; a cable end dangling apart; a wobbling curved profile; a stand-in shape covering less than its drawing; two things drawn in the wrong order where they overlap. `audit` never sees line markup — run `scripts/lines.mjs` (§14). Record a shape for everything you draw, in world units, as you build: helpers record as they put, static stand geometry is recorded as `stand.frame` shapes, and the live page reads the same `STAGGER`/`SPRING`, so nothing escapes and audit and page can't drift. Constructors, `meta`, explode states and every check with its options: `kit-audit.md` §12. `node build.mjs --audit` must end `audit passed`, every failing line at 0; fix an interlock in the geometry, never with a key bias.

## 13. The WebGL layer (`kit/gl.mjs`)
- `GLSL_ISO` — the prelude `glLayer` prepends: camera uniforms (`uCanvas`, `uView`, `uOrigin`, `uK`, `uCam`, `uTime`) and `viewOf`, `project`, `towardViewer`, `rayOf`, `pixelOf`, `lightDir`, `onFloor`/`onWallX`/`onWallY`, `hash12/13`, `noise2/3`, `fbm2/3`, `window`, `tonemap`. Don't redefine any in your fragment: GLSL rejects a second `rayOf`.
- `glCamera(P)` → `{ origin, k, cam }` for a projection. Works in Node, so put it in the page `DATA`.
- `glLayer({ canvas, fragment, view, camera, uniforms = [], fixed = {}, extensions = [], maxRatio = 1.5, onError })` → `{ gl, extensions, set(values), draw(values, time), clear() }`, or `null` without WebGL or on a compile error. `uniforms` names the uniforms sent per frame; `fixed` is set once at creation.
- `smooth(a, b, x)`, `burst(age, rise, fall)`, `settle(state, target, dt, seconds, calm)` — plain JS envelopes, imported from `kit/gl.mjs` or free on a page that inlines `glScript()`. Live code must not redeclare them (§8).
- For 3D figures: `GLSL_TURN` (defines `toWorld` — don't prepend it to a fragment declaring its own) and `glslPose(Name, prefix)`, fed by `TURN.poseUniforms(...)` (§15). Full contract: `kit-gl-turn.md` §13, `webgl.md`.

## 14. Tools
| Script | Use it for |
|---|---|
| `scripts/capture.mjs` | One-shot screenshots: desktop, phone, hover, keys, timed shots, 4× zooms, reduced motion, console check. Chrome starts with WebGL on. |
| `scripts/drive.mjs` | Scripted sessions in headless Chrome: scroll, move, click, key, slow, until, eval, shots, contact sheets. `--no-webgl` checks the SVG fallback; `--preload file.js` runs a script first. |
| `scripts/lines.mjs` | The line-end check: every texture line must end on a stroke, a dot or an outline, or under a later fill. `--out` rings the failures; exits 1 on any. |
| `scripts/inline-kit.mjs` | `kitScript()`, `glScript()`, `turnScript()`, `fixedScript()`, `glSharedScript()` (§8). |
| `scripts/turn-check.mjs` | 3D figures: fidelity, z-buffer order, pixel pops, line ends at 24 angles, frame timing. |
| `scripts/turn-bench.mjs` | 3D figures: `emit`/`order` CPU time in Node over 360 angles, per part kind. |

Drive `["turn", …]`/`["orbit", …]` actions and turn-check flags: `kit-gl-turn.md` §14, `verify.md`.

## 15. Turning groups (`kit/turn.mjs`, `turn-build.mjs`, `turn-audit.mjs`)
The optional 3D mode. `3d.md` is the guide; `3d-api.md` the skeleton and constructor tables. This section is the API index.

```js
import { turning, separate, gjk } from "../../kit/turn-build.mjs";
import { TURN, TURN_CSS } from "../../kit/turn.mjs";
import * as TA from "../../kit/turn-audit.mjs";
```
- `turning(P, { recorder, scale = 1 })` → `T`. `T.group(name, { parent?, turn: { pivot } | slide: { direction, travel } | hinge: { point, axis, range } | free: { origin } })` (degrees for turn/hinge, world units for slide). Parts (`T.prism`, `T.round`, `T.lathe`, `T.ball`, `T.tube`, `T.fixed`, `T.plane`, `T.billboard`, `T.split`) take world coordinates at rest; `T.layer`/`T.stack` order live layers; `T.build({ statics, poses, verify, strict })` returns `{ svg, data, css, report, layerSvg, verify, planesByName }`.
- `TURN.mount(stage, data, { onHold, onFrame, follow })` — the controller (`set`, `render`, `pose`, `anchor`, `cover`, `order`, `destroy`, …); installs `window.__isoTurn`. `TURN.cover(controller, names, options)` and `TURN.poseUniforms(controller, group, prefix)` feed the shader masks in §13.
- Orbit audit: `TA.orbitOrExit(T, R, P, { sweep, clips, poses, quick, only, … })` runs `orbit` under `--audit`, exits 1 on any failure. Only a full run ends `turn audit passed` (`only` → `partial`, `quick` → `quick`); iterate with `--quick --only=…`.

Full tables (`details` subsets per constructor, materials, the `TURN` pipeline members, `separate`/`gjk`): `kit-gl-turn.md` §15.

## Detail Files
- `references/kit-core.md` — §§1–9 complete tables and signatures. Open with `muse.read` for an exact core-kit, SVG-string, card/page or React signature.
- `references/kit-lathe.md` — §10 complete: frames, fill modes, smooth-shading mechanics, `bandsOf`, arcs/ribs/`rodOut`/`fillet`, Raptor bell pattern. Open when building a round part on any axis.
- `references/kit-tubes.md` — §11 complete: every `tubePieces` option, `rings`, depth-sorting, `pipe()`/`cable()`. Open when routing a pipe or cable.
- `references/kit-audit.md` — §12 complete: recorder, shape constructors, `meta`, explode states, every check. Open when wiring the audit or chasing a failure.
- `references/kit-gl-turn.md` — §§13–15 complete: `gl.mjs` exports/uniform rules, tool details, turning/`TURN`/orbit-audit tables. Open for an exact WebGL, tool or 3D signature.
- `references/webgl.md` — shader craft (layer stack, camera contract, light theme, verification). Open before writing any shader.
- `references/3d.md`, `references/3d-api.md` — turning-groups guide and page skeleton. Open before building a turning figure.
- `references/verify.md` — capture/drive/lines commands and review checklist. Open when verifying a finished figure.
