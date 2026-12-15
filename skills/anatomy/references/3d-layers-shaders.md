# 3D static layers and following shaders

Detail for `3d.md`. Open when static items interleave live layers, or a shader must follow a turn.

## Static layers and a messy workshop around a turntable

Every static item carries `layer` (`R.put({…, layer:"back"})`); build proves constant relation with every live layer over all reachable states, by first rule that holds: **horizontal plane** (item wholly under/over layer's z range), **cylinder rule** (item wholly behind/in front of turn group's swept cylinder along view floor direction), **never overlap** on screen, or **swept-envelope plane**. Otherwise: `static S interleaves live layer Λ: split S at z = …, or move it`.

Authoring rules (`examples/turning-dial/stress.mjs` proves 450 relations: bench, turntable base, power unit, tool rack, cable reel, tray, wrench, three bench cables):

- Keep clutter outside swept cylinder or under turntable plane. Tall things (power units, racks, lamps) behind/in front of cylinder radius R (live reach from axis) along view floor direction (cos a, sin a). Things beside it, neither behind nor front, must be low.
- Anything under turntable's lowest live z is behind live layer, even sitting in front on bench. Belongs in layer under live one (`back`), not `front`: build says so.
- Cable reaching turning part: bench → stationary base (climb inside it) → slip ring/rotary joint at hub → terminal block on turning platter. Draw static run to port on base, start live cables from terminal block. No route spans static ground + turning group.
- Static cables flat on bench (bends in bench plane, R ≥ 8r) never fold; end on port/reel/free end marked `free`. Cable resting on bench (centre bench top + r) touches it — kit `clearance` fails (`close stand.feed × stand.bench clearance 0.00 < 0.40`) unless route says so: `R.route(name, route, r, { owner: name, limp: true, touch: ["stand.bench"] })`.
- `stress.mjs` is performance/layer-proof scene, not audit-clean: bench cables no `touch`, hand loose links, kit audit fails it. Copy patterns from `build.mjs`.

## Shaders that follow turn and groups

`kit/gl.mjs` gains (both opt-in; old fragments see nothing new):

- `GLSL_TURN`: `uGroupX/Y/Z/T`, `toGroup(p)`, `toWorld(g)`, `dirToGroup(d)`, `dirToWorld(d)`, cover masks `uCoverEdge[60]`, `uCoverCount[6]`, `coverOf(vb, soft)`.
- `glslPose(Name, prefix="uName")`: same four functions for any group (`toDial`, `fromDial`, `dirToDial`, `dirFromDial`), one shader follows several groups.
- `glLayer` sends arrays >4 to `vec2`/`vec3`/`vec4` uniform arrays by declared type (float arrays unchanged).

How shader follows motion:

1. **Content on moving part** (LED fingertip, flame from ruptured line end, oil jet pipe end): anchor every frame `controller.anchor(group, restPoint, restDir)`, pass `world`/`screen`/`direction` uniforms. Draw on **front canvas** (over live layer), occlude with parts painted after it: `const c = TURN.cover(controller, [partName]); layer.draw({…c,…})`, `ink *= 1. - coverOf(vb, .7*px)`. Every live part convex, hull = exact silhouette; cover pushed out 0.3vb so ink stops at occluder's stroke, never in it. Several targets share six polygons: `TURN.cover(controller, [["hand.f2.p3"],["hand.pod.socket"]])`.
2. **Content fixed to turning surface** (oil pooling turntable, texture revealed by light on dial): `TURN.poseUniforms(controller, "dial", "uDial")`, evaluate rest-world: `vec3 q = toDial(onFloor(vb, FACE_Z));` Pool turns with dial.
3. **Content in world space** (smoke rising, sparks after leaving source, oil on bench outside turntable): never touch group transform. Emit particles from anchor world at birth, integrate world (example sparks): turn doesn't drag them.
4. **Back canvas** (light on surface under covering parts): canvas between two live layers. Example splits dial into own live layer `dial` under `hand`, LED pool lands on dial face, hand covers with no masks.

Every `webgl.md` rule still holds: envelopes, windows to 0 before any bound, light-theme inks (saturated bodies, pale cores, tinted ground, ink only grows with light), dither, canvas edges 0, SVG fallback (`T.billboard` inside owning part, hidden under `[data-gl]`, handed over `(1−u)/(1−u·α)`). Cover chunk uses 70 uniform vectors: read `MAX_FRAGMENT_UNIFORM_VECTORS`, keep SVG fallback below 128. `GLSL_TURN` defines `toWorld`: don't prepend to fragment declaring its own.
