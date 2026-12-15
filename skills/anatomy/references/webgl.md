# WebGL inside the drawing

Put a shader effect (fire, water, light, glow) inside an isometric figure, through the same camera. Shipped local example: `examples/ripple-tank/` — read its `live.js` next to this page. Most rules were learned on the Raptor plume (`examples/raptor-engine/`), **not in this local copy** (see `../SKILL.md` adaptation note): Raptor mentions are historical source only.

The bar: **nothing pops, nothing is cut, everything in the drawing's perspective.**

## 1. When a shader earns its place

Use one for continuous fields lines can't draw: emitted light/glow, fire/exhaust, water, caustics, soft shadows from a real lamp, smoke/steam — subject or its action. Don't use one for solids (parts/edges/screws stay SVG), decoration (if deleting it leaves the explanation intact, delete it), or what SVG already shows (a glowing LED is a `lit` dot). The SVG must still read alone without WebGL.

## 2. The layer stack

A shader can't be depth-tested against SVG, so order layers in one `position: relative` stage, same viewBox: **back SVG** (effect covers it) / **canvas** (`position:absolute; inset:0; pointer-events:none`) / **front SVG** (covers effect, `aria-hidden`). For each part ask: covered by the effect, or covering it? If both: **split the art** into pieces per layer; **model it in the shader** as an occluder if it's a simple box/cylinder/torus (Raptor columns are opaque boxes: air starts at `max(tGround, tColumn)`; deluge ring is a torus occluder); or **split the effect** across a second canvas above the front SVG, each sample sent once (weight `1−f` back, `f` front) by an analytic proxy of the occluder — make the proxy generous, outside the silhouette both layers agree. Ripple needs two canvases (paper light under legs, water surface) with a middle SVG between. Full stacks/CSS: `webgl-detail/worked-cases.md`.

```css
.fx-stage { position: relative; touch-action: pan-y; }
.fx-stage > svg, .fx-stage > canvas { display: block; width: 100%; height: auto; }
.fx-stage > .fx-layer { position: absolute; inset: 0; height: 100% !important; pointer-events: none; }
.iso:not([data-theme="light"]) .fx-gl { mix-blend-mode: screen; }
```

Screen can only brighten: a canvas that also darkens (ripple water tints paper through it) stays normal premultiplied even in dark. Front SVG needing hover: `pointer-events: none` on it, `visiblePainted` on items.

## 3. The camera contract

`kit/gl.mjs` prepends `GLSL_ISO` to your fragment:

| Name | What it is |
|---|---|
| `uCanvas`, `uView`, `uOrigin`, `uK`, `uCam`, `uTime` | Canvas px size; viewBox size; projection origin; screen units/world unit (`glCamera(P).k`); `(sinA, cosA, sinE, cosE)`; time passed to `draw` |
| `viewOf(fragCoord)`, `project(p)` | Device px → viewBox (flips y); world → viewBox, identical to kit `iso()` |
| `towardViewer()` | Unit 3D view dir `(cosA·cosE, sinA·cosE, sinE)`; `p + t·towardViewer()` stays on one pixel. (JS `towardViewer(P)` is the 2D floor dir — different.) |
| `rayOf(vb)` | World point under `vb` on the vertical plane through the origin facing camera |
| `pixelOf()` | World units per canvas px, `(uView.x/uCanvas.x)/uK` |
| `lightDir()` | Kit light = `lightOf(P)` |
| `onFloor(vb,z)`, `onWallX/Y(vb,…)` | World point under pixel on plane `z=const` / `x=const` / `y=const`; round-trips exactly with `project` |
| `hash12/13`, `noise2/3`, `fbm2/3` | Hashes, value noise, 4-octave fbm |
| `window(x,a,b,soft)` | 1 inside `[a+soft,b−soft]`, 0 outside `[a−soft,b+soft]`, 0.5 at bounds |
| `tonemap(c,exp)` | `1−exp(−c·exp)` — use instead of `clamp` |

Build in **world space**, never screen space (screen ellipses/glow columns float, pierce the deck, and ignore camera changes); screen size = world × `uK` only. AA: `pixelOf()` across screen, ÷`uCam.z` on floor depth, ÷`uCam.w` up a wall; soften registered edges ~`0.7*px`. Under refraction widen by the `fwidth` footprint ratio (1 at rest) with `GL_OES_standard_derivatives` + `#ifdef` fallback.

## 4. Ray-marching in the iso camera

Orthographic, uniform scale, orthonormal rows. Every pixel is ray `p0 + t·towardViewer()` (`p0` = `onFloor`/`rayOf`; larger `t` nearer). Screen distance ÷`uK` = exact perpendicular distance to a world point (`tc = dot(C−p0, V)`), so spherical flashes/shocks stay world-correct. Behind a first opaque hit at `tLow`, a Gaussian at `tc` width `sigma` is visible by `1/(1+exp(2.41·(tLow−tc)/sigma))`.

March: (1) first opaque hit — floor + SVG heightfield (Raptor 28 steps + 7 bisections on `ground(r)` from the SVG lathe numbers; only `t>tLow` is air); (2) bound with a simple shape, window every term to zero before it (bound = optimisation only); (3) dither samples `t = ta + (i+hash12(fragCoord))·dt`; (4) normalise by chord — vertical-axis Gaussian σ integrates to `σ√π/cosE`, weight `dt·cosE/(σ·1.772)`; (5) a uniform cylinder looks soft (sqrt profile): dark gets a limb shell (Raptor orange at `0.9·Re`), light weights toward the axis (§8.4). No marching needed for a thin disc (exact ellipse; Raptor Mach disks) or a thin shell (limb-brightened ∝ `rs·w/sqrt(rs²−d²+2·rs·w)`; square the profile or it reads as milky bubble).

## 5. Registering shader content to the SVG

Content on a plane must line up with that plane's SVG lines: **same numbers** (plans/heights via `DATA`→`fixed` uniforms; same shapes, e.g. `sdRect` rounded rects), **same plane** (`onFloor`/`onWallX/Y`, never screen offsets), **heightfields match the lathe** (`ground(r)` from `solidOf` radii/heights — hard edges only at real silhouettes). Seen through an opening: mask **twice**, own plane × opening's plane multiplied (single-plane masking spilled a sight glass ~0.4 px), and draw recess inner walls in front SVG shaded by facing (`craft.md` §10). Displacing effects (refraction): apply **only the deviation** from rest (ripple: rippled-minus-flat sight line, faded near legs), so at rest it lines up with SVG. Check at 4× (§9).

## 6. API and a minimal page

```js
import { GLSL_ISO, glCamera, glLayer, smooth, burst, settle } from "../../kit/gl.mjs";
import { kitScript, glScript } from "../../scripts/inline-kit.mjs";
```

- `glCamera(P)` → `{origin, k, cam}`; put in page `DATA`.
- `glLayer({canvas, fragment, view, camera, uniforms=[], fixed={}, extensions=[], maxRatio=1.5, onError})` compiles `GLSL_ISO+fragment` (premultiplied WebGL1), enables available extensions, returns `{gl, extensions, set, draw, clear}` or `null` on missing WebGL/compile fail (`onError` default `console.error`). `set` sets uniforms without drawing. `draw` resizes to CSS box × `min(maxRatio, dpr)`, sets camera uniforms + `uTime`, draws one full-screen triangle. `clear` only if something was drawn.
- `smooth/burst/settle` are the JS envelopes (§7); `settle` returns true while moving. `glScript()` inlines `gl.mjs` (exports stripped) after `kitScript()`; live code must not redeclare those names.
- Uniform values: number, vec2–4 array, or longer array/`Float32Array` → `uniform1fv` (`uH[24]`). No ints/matrices/samplers via these calls — use a texture on unit 0 via `layer.gl` for more (ripple: 32×2 history, RGBA8 16-bit/value, one per layer). Unknown/optimised-away uniforms are skipped.
- Fragment declares its own uniforms, writes premultiplied `gl_FragColor`; canvas box/aspect must match the SVGs (`viewOf` assumes one scale).

Complete minimal page: `webgl-detail/worked-cases.md`. Pattern: guard `if (layer)`, mark `data-gl`, stop loop below 1e-3 unless the field animates.

## 7. Craft rules

**Nothing pops.** Every uniform rides a smooth attack/decay envelope; never 0→1 in a frame. One-shots use `burst(age, rise, fall)` (50–90 ms smoothstep attack, exponential decay — `t·e^(−t)` stays white too long; keep card flashes + veils low, veil now `flash×0.32`). Phase changes crossfade on the physical quantity (pressure spring → colour/brightness/raggedness/splash): a preburner term dying separately read as a colour cut. Colour gets its own slow `settle` hue envelope + separate monotonic `uGlow`; pressure spring critically damped (20, 2√20) — recheck neighbours after changing a spring (preburner needed its own 64). Fade-out brightness only falls (freeze glow at shutdown, scale by falling quantities only). One-shot flags belong to the event (per-burn `popped`). Changes travel through the medium with phase continuous (ripple history texture; `θ=kE·r−uPhase+Ψ(age)` — naive `k(age)·r−φ(t)` aliases far crests and blanked −17%). First light fades in over 0.9 s and in light only brightens (draw paper unlit-grey from frame one, mix by `uLight`, hide plain-water fill under WebGL).

**No hard spatial cut-offs.** Every term reaches zero before any boundary (`if`/bound/plane/canvas edge); `if` only where provably ~0. Seams came from: an `if`-cut bead term, plume `if` box/`s<.01`/`step` mask, a screen glow column ending in a straight line (alpha 11–19 in last rows — now world halo, last 10 rows/cols exactly 0), edge-visible flash/steam. Cell noise: keep `offset+wobble+radius+tail` < half cell or test 3×3. Radial `atan` noise seams — use `noise3(vec3(dir, r·k−t))`. CSS gradients: `circle closest-side`.

**World space.** Shock as real sphere (two roots, limb-weighted, proxy-split), not a 2D circle over deck/columns; splash over a torus occluder, not flat; columns opaque boxes so haze never paints over a front face.

**Blending.** Dark emitting canvases: `screen`, premultiplied, alpha = max channel. Darkening canvases: normal (screen would drop the tint). Light: all normal, ink solved (§8). Glow rims over a shader: own overlay SVG at the exact lip (normal-blend rim = brown collar/double arc); in light the rim is ink — saturated band, pale core.

**Tonemap + dither.** `tonemap`, never `clamp`. Dither ±1 LSB animated triangular noise after tonemap, gated so empty stays 0 (code: `worked-cases.md`) — else 8-bit staircases, worse under screen. Band-limit waves (`fine` term; <2.5–5 px projected → fade, else moiré).

**Render only while it matters.** Cap ratio 1.5; clear + stop below 1e-3; stop offscreen (`IntersectionObserver`); redraw on resize. Never-rest effects: split loop — SVG work only while it changes, effect alone (reduced rate if slow). Gate costly terms on uniforms (`if(uSmoke<.0004&&…) return vec3(0.)`).

**Reduced motion.** Jump to representative steady state, freeze `uTime` (Raptor 0.8), zero event envelopes, redraw only on uniform-JSON change; still respond to input.

**Fallback.** Guard every `glLayer` (null → SVG). `data-gl` on stage swaps fallback↔shader in CSS. Stub-test (§9).

## 8. Light theme

Light is the shipping theme: design for paper, don't convert dark glows (seven figures converted, three rounds each). Anti-pattern (Raptor light plume): hue × `vec3(.62,.34,.3)`, alpha = brightness → hottest gas darkest, "red ink smoke". Good non-glow model: ripple `uPale` tone curve; its water writes only change-from-flat.

### 8.1 Ink on paper

Over white: normal premultiplied, never `screen`. Nothing can exceed paper brightness, so light reads by **saturation + contrast**: glow = saturated body + pale near-white core + coloured rim (core reads hot only against saturated body and darker ground); lit surfaces take a capped-alpha tint, never brighten; the holding volume is darker for a physical reason (soot/refractory/deep water/shadow), never a black box.

**Design the seen colour, then solve the ink.** Ramp light-energy → colour-over-white, invert compositing (`rgb + (1−a)` over white):

```glsl
vec4 inkFor(vec3 seen,float cover){
  vec3 absorbed=1.-seen;
  float a=max(max(absorbed.r,max(absorbed.g,absorbed.b)),cover);
  return vec4(vec3(a)-absorbed,a);
}
```

Reactor `paperOf` (white→TINT→BODY→RIM→ICE) and afterburner (white→body→pale core) do this. `cover` floors alpha at the hot end (reactor WASH .52, afterburner COVER .94) or near-white cores go transparent and lines show through as holes. Alternative form `vec4(colour·a, a)` (tokamak `glowInk`) also works. **One ink per kind, composited in-shader** back-to-front via `over(top,under)=top+under·(1−top.a)`: emission (body+pale core, α≤.97), surface tint (α .5–.8), haze (α `1−exp(−density·k)`), sparks on top. Summing energies first loses the pale core in one hue. Finish: clamp `rgb≤a` after sums; dither final premultiplied rgb+α gated by `smoothstep(0.,1.5/255.,a)`; edges exactly 0; tonemap before ramps.

### 8.2 Ink grows with light

More light = more ink on paper; careless formulas invert that. **Fade the finished ink once** (×`u` = exact monotonic crossfade; per-term fading sent pale core before body → pale-then-dark first light; build inks unfaded, `litOf()=1` in light). **Fade glow by energy + alpha together** (α-only → milky grey; energy-only → runs down ramp; tokamak floor+α keeps hue). **Hue at steady brightness**: divide by local lit strength before hue, blend hues by energy share, α from energy `cap·(1−exp(−1.6·e/cap))`, ember-match at low cover (afterburner cavity +55% on fade-out → monotonic 1894→155). Hand-offs = plain premultiplied mixes, copies gated against each other's terms (cream-patch leak; `max(alpha)` doubled dry jet). Freeze first-light growth while effect falls (multiplying envelopes brighten fade-outs). Fallback handover exact (§8.5).

### 8.3 A ground for the light

Glow on bare white = stain. Cavity SVGs get darker token sets (group class redefines kit tokens; dark = `inherit`; values: `light-recipes.md`) so interiors read refractory/soot/deep water. Ground tint follows light live via `color-mix` loop variables (`--ab-flame`, `--tk-cold-mix`) — SVG warms even without WebGL. Shader ground = SVG token: read it (probe `getComputedStyle().fill` → `fixed` uniform, foundry `paintOf`), don't retype. Tint needs a long tail (tokamak wash; .1 still grey, .17 lit). No bloom in empty air in light (halo = smudge; keep rim inside body, tint on reached surfaces). Light only where source sees: true occluder geometry (reactor `RIMZ`; cutter `bayLight` by jet-column share).

### 8.4 Recipes by phenomenon

Blackbody order only: dull red → orange → yellow → near-white; never salmon (red→white). One stop table in the model → GLSL + fallback (foundry `INK_STOPS`, forge `STEEL_INK`); values: `light-recipes.md`.

- **Molten/steel:** index by brightness temperature (Wien inversion); α opens at glow from ground tone; rim cooler (`t−140`); pale core hottest centre only; dark skin grows as it cools.
- **Glass:** α = luminance gate (~600–710 °C); pale core at brightest emission, not fixed radius; cool skin recedes.
- **Sparks:** saturated head, cooler darker tail (~0.62×T); pale core youngest third; ≥~1.25 px wide or beading; drown over hotter emitters; depth-fade behind jets.
- **Flame/exhaust:** saturated body, axis-weighted in light, limb mantle cut (hollow outline otherwise); raggedness outer only; pale core at nozzle; dry jet faint blue, shock diamonds cream/soft (stronger = knob).
- **Smoke/steam:** light grey, never dark glow ink (salmon blob); warm to pale amber near hot sources.
- **Plasma:** saturated magenta-violet, pale core high-m; breakdown = violet haze α≤.64. **Cherenkov:** cyan-blue over water gradient, `WASH` floor, pulse compressed `1+.75·log(level)`. **Arc:** violet + pale core, warm tint α `.75·(1−exp(−3.2√m))`.

### 8.5 SVG and fallback in light

Read theme once (build-time `pageHtml({theme})`/`data-theme`; live: nearest `[data-theme]`, pass `uLight` fixed, gate light changes on it so dark stays baseline). No colour literals — tokens with dark overrides; token-matching shader constants via probe. Nested-theme trap: `.iso:not([data-theme="dark"])` matches through a light page around a dark plate (reactor fallback → black): order dark rule last or key on the plate (`.iso-plate[data-plate="light"]`). Fallback blends: multiply saturated tints (lines visible), normal-blend pale cores (multiply can't lighten), colours from the shader's ramp, saturated tokens (opacity on pale = grey). Shape changes crossfade neighbours (tokamak 11 rings; 6 doubled). No gapped strokes under translucent ink (fill the face). Handover exact: fallback opacity `(1−u)/(1−u·α)` (glass `--gf-gather-fade`). Every shader body needs a fallback (foundry stream → per-frame SVG outline from same history).

### 8.6 Where the ink meets a line

Canvas over 0.6 px strokes: misregistration = pale gap/coloured line. End ink at stroke's inner edge (half line weight = 0.3 vb; measure it) and pad tints by same half (reactor `SEAM=.3`, forge `strokeMeet`, foundry `ringLight`). Don't clear ink at unstroked creases — draw crease in ink (×0.72, ≥0.8 px). Supersample where neighbouring rays disagree (reactor 4 sub-rays/16 samples on `apart`). Out-of-frame entries may screen-fade at the edge (stream still reads 0 at edge). Reviewer table: `light-recipes.md`.

## 8b. Shaders on a turning group

For rigid groups (`3d.md`): anchor to a part (`controller.anchor(...)` → `{world, screen, direction}`) or surface (`glslPose`/`GLSL_TURN` + `TURN.poseUniforms`, then `toDial(onFloor(vb,z))`). World effects (smoke, departed sparks) emit at anchor world pos, never take the group transform. Front canvas over live layers: mask with later-painted parts (`TURN.cover` → `ink *= 1−coverOf(vb,.7*px)`; check `MAX_FRAGMENT_UNIFORM_VECTORS`, fallback <128). Back canvas: no masks. Moving fallback `T.billboard` is viewBox px — scale by `G.scaleOf(P)`. Check `--no-webgl` 4×. Full: `turning-verify-performance.md`.

## 9. Verify

`drive.mjs` moving, `capture.mjs` stills (usage: `verify.md`; recipes: `turning-verify-performance.md`).

- **Contact sheet every transition** (start/phases/steady/stop): slow clock `["slow",0.05]`→`["slow",1]` (capture blocks frames), `--preload window.__driveSpeed` for first-frame effects, wait on state (`["until",…]`) not guessed waits, idle tour held off (stub its wall-clock timer).
- **Numbers:** same-task-as-draw readback (`preserveDrawingBuffer` off): uniforms + mean RGB per frame; hue/luminance monotonic through phase changes except bursts. **Edges read 0** (last 10 rows/cols, every phase).
- **Light:** log ink-on-white `1−lum(rgb+1−a)` per region (no hump/dip); probe centre/rim along ramp (rim cooler, no salmon/grey); volume cross-section peaks on axis; dark path matches baseline behind `uLight`; dark plate in light page ±WebGL.
- **Crops:** 2×/4× at every effect↔SVG meeting (openings stop on all sides, recess wall shows); light 8–16× at ink↔stroke. Compare front-hidden vs canvas-hidden.
- **Fallback:** `--no-webgl` → no `data-gl`, SVG reads both themes, same inks/ground, every body present, first-light handover no dip. **Reduced:** `--reduced` one still. **Console:** compile errors via `onError`.

## 10. Performance

Cost ≈ pixels × samples: bound marches, start at ground hit, gate terms, clear empty canvases, don't animate `uTime` needlessly, stop loop when idle. Log `gl.RENDERER` (headless may be SwiftShader); measure on real GPU before going heavier, cut samples before `maxRatio`. Measured costs: `turning-verify-performance.md`.

## Detail Files

- `~/workspace/custom-skills/anatomy/references/webgl-detail/worked-cases.md` — full Raptor/ripple stacks, split-art cable, registration anecdotes, marching numbers, minimal hot-plate page, texture packing + ripple phase history, dither code, craft anecdotes. Open with `muse.read` when building a stack, registering, or copying the API pattern.
- `~/workspace/custom-skills/anatomy/references/webgl-detail/light-recipes.md` — light values: paper ramps, ink stack, cavity tokens/probe, phenomenon stop tables (steel/glass/sparks/flame/smoke/plasma/Cherenkov/arc), fallback/handover details, ink-meets-line details, reviewer symptom→cause→fix table. Open with `muse.read` for any paper-shader work or reviewer symptom.
- `~/workspace/custom-skills/anatomy/references/webgl-detail/turning-verify-performance.md` — turning-group anchoring/occlusion, verify driver recipes + probe/ink tables, measured costs. Open with `muse.read` for moving groups, verification, or shipping heavier shaders.
