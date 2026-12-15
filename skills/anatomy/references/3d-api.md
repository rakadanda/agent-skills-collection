# 3D API — minimal page, constructors, details, runtime, materials

Detail for `3d.md`. Open this when writing a turning figure's build script.

## Reference scenes

`examples/turning-dial/` is the reference scene from the build session: a dial with knurl, ticks and numerals, a second turn group (index wheel under a window), a hinge pawl riding the knurl, a hand of about 80 parts with materials, a three-hinge finger that lifts, a hex pod breaking off as a free group, and a WebGL LED, light pool and sparks. `examples/turning-dial/stress.mjs` is the performance scene (dense hand on a turntable in a cluttered workshop); it is not audit-clean — take patterns from `build.mjs`.

## Minimal page skeleton

```js
import * as k from "../../kit/iso-kit.mjs";
import * as A from "../../kit/audit.mjs";
import { turning } from "../../kit/turn-build.mjs";
import * as TA from "../../kit/turn-audit.mjs";
import { turnScript, glScript } from "../../scripts/inline-kit.mjs";

export const P = k.fitProjection(points, W, H, { pad: 22, azimuth: 40, elevation: 31 });
export const R = A.recorder(P);
export const T = turning(P, { recorder: R });
const dial = T.group("dial", { turn: { pivot: [0, 0] } });
const lift = T.group("f2.mcp", { parent: dial, hinge: { point: C1, axis: w, range: [-22, 0] } });
const hand = T.layer("hand");
T.stack(["back", "hand", "front"]);
export const follow = (values) => ({ ...values, "f2.mcp": -22 * (values.lift ?? 0) });
export const poses = () => Array.from({ length: 720 }, (_, i) => follow({ dial: i * 0.5, lift: (i % 90) / 90 }));

T.round({ name: "dial.body", group: dial, layer: hand, F: VERT(0, 0), s0: 10, s1: 14.4, r: 50, material: "steel", details: { ribs: { s0: 10.9, s1: 13.7, count: 150, seams: true, tone: "lo" } } });
T.prism({ name: "hand.palm", group: dial, layer: hand, plan: PALM, z: 19.4, h: 8, bevel: 0.9, material: "gold" });
T.tube({ name: "cable.red", group: dial, layer: hand, route, r: 0.7, hue: "red", material: "rubber", gaps });
// … static kit art: R.put({ name, layer: "back", svg, shapes }) as usual …

const out = T.build({ statics: R.items, poses, verify: argv.includes("--verify") });
A.settle(R, P);
if (argv.includes("--audit")) {
  A.auditOrExit(R, P);
  TA.orbitOrExit(T, R, P, { sweep: { at: (x) => follow({ dial: x }), from: 0, to: 360, frame: 0.3 }, clips: [{ name: "tap", at: (t) => follow({ dial: 40 + 12 * t, lift: tapAt(t) }), from: 0, to: 4, frame: 1 / 60 }] });
}
const stage = `<div class="iso-stage iso-turn" tabindex="0" role="slider" …>${backSvg}${out.layerSvg("hand", { width: W, height: H })}${frontSvg}</div>`;
const page = k.pageHtml({ title, theme, body: k.plateHtml({ …, body: `<style>${out.css}</style>${stage}` }), script: turnScript() + LIVE });
```

`live.js` pattern:

```js
const controller = TURN.mount(stage, DATA.turn, { follow, onHold: () => (touring = false), onFrame: () => paint() });
function tick(now) {
  …
  controller.set({ dial: angle, lift });
  frame = visible && moving ? requestAnimationFrame(tick) : 0;
}
```

The figure owns the loop (`motion.md`); the controller never runs its own `requestAnimationFrame`. `out.css` is `TURN_CSS` (face band rules, materials, hue tubes, `.iso-turn` stacking): include it once.

### React / Next.js

See `references/react.md`. Summary: copy `turn.mjs`, `turn-build.mjs`, `turn-audit.mjs` beside the kit with imports rewritten (`./iso-kit.mjs` → `./kit`, etc.), and `TURN_CSS` as a `turn.css` imported once. The geometry module (server) runs `turning(…)` and `T.build(…)` and returns stage markup (`out.layerSvg(name, { width, height })` per live layer, in stack order between static SVGs/canvases) plus `out.data` in the figure's data. Client mount: `TURN.mount(stageElement, data.turn, { follow, onHold, onFrame })`, drive `controller.set(...)` from its own loop, return `controller.destroy` from effect cleanup. A verify build can put `out.verify` in data and have the mount assign `window.__isoVerify` for `turn-check --order`.

## Scene API

| Call | What it does |
|---|---|
| `turning(P, { recorder, scale = 1 })` | Builder `T`. Pass kit recorder so live shapes are recorded for kit audit too. |
| `T.group(name, { parent?, turn: { pivot: [x, y] } })` | Rotation about vertical through `pivot`, degrees. |
| `T.group(name, { parent?, slide: { direction, travel } })` | Translation, value `0…travel` world units. |
| `T.group(name, { parent?, hinge: { point, axis, range: [lo, hi] } })` | Rotation about `axis` through `point`, degrees within `range`. |
| `T.group(name, { parent?, free: { origin } })` | Free rigid body (see `references/3d-motion.md`). Value `{ R: [9] \| q: [x,y,z,w] \| axis, angle, t: [3], world? }` or `null` for rest. |
| `T.layer(name)`, `T.stack([…])` | Live layers and full stack back→front. |
| `T.build({ statics, poses, verify = false, strict = true })` | Solves every pair, proves every static's layer, packs page data. `poses` = reachable states (list or function): every motion clip sampled. Throws readable error on any pair with no separating plane, any unprovable static, any non-convex part. `strict: false` keeps interlocked pairs so a planted fault reaches audit. |

`T.build` returns `out = { svg, data, css, report, layerSvg(name, {width,height}), verify }`. `out.data` → page (`DATA.turn`). `out.report`: `parts`, `layers` (per layer `planar`/`framed`/`dynamic`/`skip` counts), `tight`, `margins`, `proofs`, `seconds`.

## Constructors

Common options: `{ name, group, layer, tone = "hi", crease = "faint", lit = false, material, owner, details = {} }`.

| Constructor | Part |
|---|---|
| `T.prism({ plan, z, h, steps, bevel })` | Upright kit slab (kit `extrude` rule). |
| `T.prism({ F, polygon, s0, s1, round = 0, steps = 4, bevel = 0 })` | Convex polygon in frame `F = {o,a,u,v}` extruded along `F.a` `s0→s1`, any axis (`prismOf` rule). |
| `T.round({ F, s0, s1, r \| [r0,r1], ends = ["flat","flat"], fixed })` | Cylinder/frustum; end `"flat"`, `"dome"` (radius = side's: capsule) or `"open"`. One dome + one flat = half-capsule, any length works even shorter than radius. Vertical round in upright group becomes `fixed` automatically (`fixed: false` stops it). |
| `T.lathe({ F, profile, slope, radius })` | General convex smooth body (r(s) concave). Costly; prefer rounds. |
| `T.ball({ c, r, flats: [{n,d}] })` | Sphere; flat keeps `n·(p−c) ≤ d`, rim drawn as cap, `n` = outward normal. Without flats: `fixed` picture, no `details`. Costliest kind (see `3d-performance.md`). |
| `T.tube({ route, r, chunk = 6, turn = 20, gaps, breaks, caps, rings, hue, material, bundle, owner, touch })` | Kit `tubePieces` semantics chunked; `hue` `"red"\|"green"\|"blue"`; records `R.route`. Route runs mount-surface to mount-surface. Port/gland/clamp at each end is separate part with `owner` = tube name, its span along route in `gaps`. Route starting at port's outer face fails `terminals`. |
| `T.fixed({ svg, anchor, shapes, hull, F })` | Any kit markup whose picture never changes under group's motion, moved by `translate`. |
| `T.plane({ part, o, u, v, svg, fade = [0.04,0.3], normal })` | Line/text markup in a plane of the part (ticks, numerals, plates), one matrix, faded by facing. |
| `T.billboard({ part, at, normal, svg, fade })` | Screen-aligned markup at projected point (SVG fallback for shader glow), faded by facing. `svg` in viewBox px centred on point, not world units: multiply world sizes by `G.scaleOf(P)` (`<circle r="${(1.1 * G.scaleOf(P)).toFixed(2)}"/>` fills a lens of radius 1.1). |
| `T.split(part, { n, d })` | Two parts cut by plane (prism: any plane along/across axis; round: across). Cut edges not stroked. Use to break a genuine cycle. |

## Details

In part frame: `s` along axis, `x`/`y` in `u`/`v`. Each constructor takes only its kinds; anything else ignored silently.

| Constructor | Frame `[s,x,y]` | Takes |
|---|---|---|
| `T.round`, `T.lathe` | `F`: s along `F.a`, x `F.u`, y `F.v` | `seams`, `ribs`, `bolts`, `dots`, `rings`, `rules` |
| `T.prism({F,polygon})` | `F` | `dots`, `seams`, `bevel` |
| `T.prism({plan,z,h})` | World: s=z, x/y world | `dots`, `seams` (z), `bevel` |
| `T.ball` with flats | Origin `c`, `a` = first flat's `n`, `u`/`v` from `G.frameAlong(c,n)`. Flat at `s=d`, far pole `s=−r` | `bolts`, `dots`, `rings`, `rules` |
| `T.ball` without flats | None (fixed picture) | Nothing |
| `T.fixed({F})` | `F` (no F: none) | `bolts`, `dots`, `rings`, `rules` |

Centre dot warning: on domed spinner `T.ball({c, r:4.5, flats:[{n:[-1,0,0], d:0}]})` (flat faces −x, dome +x), centre dot sits at `at:[-4.5,0,0], normal:[1,0,0]` — `s=−r` is pole. `[4.5,0,0]` lands 4.5 behind flat, inside mount. For ring/rule on prism face use `T.plane`.

```js
details: {
  seams: [s…],
  ribs: { s0, s1, count, phase, twist, fade: [0.1,0.55], seams: true, tone },
  bolts: [{ s, r, count, phase, size: 0.5, tone: "mid", fade: [0.04,0.42] }],
  dots: [{ at: [s,x,y], normal, size, tone }],
  rings: [{ at: [s,x,y], normal, r, tone }],
  rules: [{ points: [[s,x,y]…], tone, free }],
  bevel: 0.4…1.6,
}
```

Fades: dots/bolts by `smoothstep(0.04,0.42, n·V)`, ribs per rib, bevel per edge, planes on group opacity. No texture stops at full strength.

## Runtime (`kit/turn.mjs`, inlined with `turnScript()`)

| Call | What it does |
|---|---|
| `TURN.mount(stage, data, {onHold, onFrame, follow})` | Binds live layers, renders rest, installs `window.__isoTurn`. `follow` maps figure→group values every `set`. `onFrame(controller)` after each render (draw shaders). `onHold()` when tool calls hook. |
| `controller.set(values \| θ, {detail})` | Sets values (number = first turn group), renders synchronously, returns stats. `detail` 0…1 scales faded lines/ribs/dots. |
| `controller.angleAt(clientX, clientY, z, group)` | Pointer as unwrapped angle about pivot on plane at height `z` (drag dial). |
| `controller.pose(name)` | Group world pose `{R,t}`. |
| `controller.detach(name)` | `{world:true,R,t}` continuing free group's current pose in world (no jump). |
| `controller.anchor(group, restPoint, restDir?)` | Rest-world point/dir now: `{world, screen, direction}`. Spark/flame/LED sources. |
| `controller.cover(names, opts)`, `order(layer)`, `orderIndex(layer)`, `events()`, `stats()`, `frames()`, `cams()`, `scene()`, `values`, `destroy()` | Cover masks, paint order, order-change events, `{ms,writes,moved,forced,refined,unseparated,emitted}`. |
| `TURN.cover(controller, names \| [names,names…], {polygons=6, edges=10, pad=0.3, layers})` | `{uCoverEdge,uCoverCount,dropped,parts}` for `coverOf`. |
| `TURN.poseUniforms(controller, group, prefix="uGroup")` | `{prefixX/Y/Z/T}` so `toGroup(p)` gives rest-world coords. |
| `TURN.materials`, `TURN.materialCss()` | Material names; material CSS alone (already in `TURN_CSS`). |
| `TURN.exact(on)` | Unrounded path coords (6dp) vs 0.01px. Orbit audit uses it for continuity; page never needs it. |
| `TURN.rotation(axis,deg)`, `TURN.quat(q)`, `TURN.compose(A,B)` | 3×3 rotations, for free poses. |
| `TURN.floorOf(scene, group, R)` | Lowest z of group's parts under `R` (rel. origin): set piece down flush. |
| `window.__isoTurn` | `{controller,set,get,order,events,stats,layers}`; every call holds figure (`onHold`). `set` number or values object. |

## Materials

`material: "gold"` etc on constructor. Tones still from facing; material remaps ramp (four shades, top, paper, outline, line tones, dots, tube body, shine/shade), light + dark set each.

| Material | Look |
|---|---|
| `gold` | Champagne-gold anodised aluminium: warm pale top, bronze shadows, dark bronze outline. |
| `chrome` | Bright polished steel: light far band, dark reflection band (n·L 0.2–0.42) beside bright band + white highlight. Non-monotonic on purpose: bands move with facing, never jump. |
| `steel` | Satin steel, monotonic cool. |
| `gunmetal` | Dark blue-grey metal, light dots. |
| `rubber` | Black rubber/cable sheath, soft sheen. With `hue`, tube = coloured sheath (hue mixed into rubber ramp). |
| `brass`, `copper` | Warm metals for fittings/ports/valves. |

Static parts: wrap kit markup `<g data-mat="brass">…</g>`. Rules in `TURN_CSS`; static-only page can include `TURN.materialCss()`. Dark plate in light page picks dark set (`.iso[data-theme="dark"] [data-mat]` ordered last).

On light page material figure stronger than kit greys: ground (bench/base/plates) in kit tones, materials on subject.
