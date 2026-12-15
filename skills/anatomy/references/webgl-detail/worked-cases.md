# WebGL detail — worked cases and the minimal page

Detail for `../webgl.md` §§2, 5, 6, 7. Open when building a layer stack, registering to a plane, or copying the API pattern. The Raptor (`examples/raptor-engine/`) is the historical source of most rules here; it is **not present in this local copy** (heavy examples were not copied, see `../../SKILL.md` local adaptation note, 11 Dec 2026). The ripple tank (`examples/ripple-tank/`) is present — read its `live.js`, `model.mjs`, `build.mjs` and `ripple.css` next to `webgl.md`.

## Worked case: the Raptor stack

```
back SVG    deck, feet, flame cone, deluge ring, columns, ladder, cable tray
canvas      .rp-plume: plume volume, shock (back half), flash, splash, ground ring, steam behind the engine
front SVG   every engine item (depth-sorted .it groups), pipes, harness, crosshead
glow SVG    .rp-glow: the two nozzle-lip rims, screen-blended so they can only add light
canvas      .rp-veil: steam and shock samples that lie in front of the engine
div         .rp-flash: a CSS radial gradient (closest-side) for the ignition flash
```

- Engine proxy: `engineR(z)`, a radius function of the bell, chamber and pumps. `inFront(p, V)` says whether sample `p` lies between the engine and the viewer. `side(front, veil)` sends the sample to one canvas or the other; each sample is drawn exactly once (weight `1 − f` back, `f` front), so there is no seam. Make the proxy generous: outside the real silhouette both layers look the same.
- Columns are opaque boxes (`columnNear`): every air integral starts at `max(tGround, tColumn)`, so haze behind a near column never paints over its front face. The deluge ring is a torus inside `groundHit`: splash lights its inner side (`max(dot(n, toPlume), 0.)`) and leaves its outer side dark — the flat floor splash lost the tube's volume.
- Shock is a real sphere, not a 2D circle around the projected exit (the circle's lower arc ran over/under the deck and over both columns): each pixel ray hits it at two roots, roots below ground are hidden softly, each root is limb-weighted, each goes to back or front canvas by the engine proxy.
- A blurred orange rim in normal blend over the white-hot core read as a dim brown collar and, slightly off the lip, a double arc. Glow outlines over a shader go in their own overlay SVG (`.rp-glow`), screen-blended in dark, at the exact lip.

## Worked case: the ripple tank stack

```
back SVG    base plate, feet, ruler, label plate, paper sheet with tape, lamp cable over the base edge, SVG fallback pattern
canvas      .rt-paper-gl: lamp light on the paper and base, caustics, shadows of the legs, post, bridge, motor, control box and foam beach, refraction
middle SVG  post, arm, lamp and its cables, control box, motor cable down the left leg in clips, legs with levelling screws,
            far rails, three corner posts, far glass, foam beach, plain-water fill
canvas      .rt-water-gl: window reflection and room-light glints, meniscus tilt at the walls, dipper contact rings,
            the water band behind the near glass, glass tint, the lamp's beam (dark only)
front SVG   far caps, motor cable over the bridge, far pillar and spring, bar, dippers, motor, near spring, near rails,
            glass bottom, water lines, near glass, near caps, motor cable on the rim, near corner post, near pillar, beam
```

Two canvases at two depths because there are two effects at two heights: light on the paper (under the legs) and the water surface (inside the tank). The control box stands on the base beside the tank, below the water canvas, so it lives in the middle SVG; the near corner post is painted after the caps it stands on.

Split-the-art example — the motor cable is three groups of `tubePieces`: the run over the bridge in the front SVG before the bar, the run along the near rim in the front SVG after the near caps, and the run down the left leg to the control box in the middle SVG.

CSS: main `webgl.md` §2 (adapted from `ripple.css`).

Only `.rt-paper-gl` is screen-blended; the water canvas stays normal premultiplied even in dark because it tints the paper seen through it, which screen would drop. SVG fallback: crests/nodal lines from `patternOf` in `model.mjs`, clipped to the drawn outline of the tank's shadow on the paper, hidden once WebGL runs by `.rt-stage[data-gl] .rt-fallback { display: none }`.

## Registration anecdotes

- Same numbers, same plane (concrete): the ripple tank passes `inside`, `outside`, `paper`, `base`, `round`, `z` and the plans of everything that casts a shadow through `DATA`, handed to `glLayer` once as `fixed` uniforms (its `FIXED`), and tests rounded rectangles with a signed-distance `sdRect`. Planes: `onFloor(vb, uZ.x)` (paper), `onFloor(vb, uZ.z)` (water), `onWallX(vb, uNear.x)` and `onWallY(vb, uNear.y)` (the two near glass walls, for the water band behind the glass).
- Masked twice: content behind an opening in a nearer plane (sight glass, window, recess, gauge face under its bezel) is masked by its own plane (`onWallY(vb, back)`) and by the opening tested in the opening's plane (`onWallY(vb, face)`), the two soft masks multiplied. Masked only in the back plane, a blind-test sight glass spilled oil and glass about 0.4 px past the top rim onto the body face, and at the bottom showed a strip of bare body inside the opening. Draw the recess's inner walls in the front SVG, shaded by facing (`craft.md` §10), so the offset between planes reads as wall.
- Refraction, only the deviation moves: the ripple tank computes the sight line bent by rippled surface and by flat water, applies only the difference, and fades the shift to zero wherever the sight line to the paper passes within a few units of a leg (`legClear`), so refracted paper never slides out from behind a leg the middle SVG draws over it. At rest the paper under water lines up with the SVG paper.
- Heightfields match the lathe: the Raptor's `ground(r)` is deck disc plus flame-cone profile, same radii/heights as the `G.solidOf` profile in `build.mjs`. Flow behind the cone is hidden geometrically; hard edges appear only where the SVG draws a real silhouette.
- Antialiasing under refraction: the ripple tank enables `GL_OES_standard_derivatives` and widens its shadow penumbra by `length(fwidth(q.xy)) / length(fwidth(rest))` (shifted point's footprint over unshifted, exactly 1 at rest), with an `#ifdef GL_OES_standard_derivatives` fallback. Fixed softness stair-steps where refraction stretches the image.

## Ray-marching numbers (Raptor)

- First opaque hit: the Raptor's ray state starts at `S.g0 = rayOf(vb)`; it steps 28 times from above the flame cone's tip down to the deck, then bisects 7 times on the `ground(r)` heightfield. Only the part of the ray in front of the hit (`t > tLow`) is air.
- Bound: a radius-132 cylinder from the ground hit up to the exit plane; every term is windowed to exactly zero before that bound, so the bound is only an optimisation.
- Thin horizontal disc (Mach disks) stays analytic, no marching: `u² + ((s0 − sc)/tanE)² < rm²`.
- Thin spherical shell integrated along a ray is limb-brightened ∝ `rs·w / sqrt(rs² − d² + 2·rs·w)`. Square the normalised profile or the inside reads as a milky bubble.
- Visible fraction behind an occluder: a Gaussian centred at `tc` with width `sigma` is visible by `1/(1 + exp(2.41·(tLow − tc)/sigma))` (the Raptor's `beyond`) — a soft but geometric cut.

## Minimal page (hot plate on a square deck)

A plate glowing on top of a square deck; the plate registers with an SVG ring of radius 40 (`k.ring(0, 0, 40, 0, P, 72)`), and the glow stops at the deck's rounded edge since there is nothing beyond it to light. Copy this shape; replace fragment, DATA and envelopes.

`build.mjs`:

```js
const P = k.fitProjection(points, W, H, { pad: 28, azimuth: 40 });
const DECK = { x: -90, y: -90, w: 180, d: 180, r: 8 };
const DATA = { W, H, camera: glCamera(P), plateR: 40, deck: [DECK.w / 2, DECK.r] };
const backSvg = k.figureSvg({ width: W, height: H, label: LABEL, body: back });
const frontSvg = `<svg xmlns="http://www.w3.org/2000/svg" class="iso-svg fx-layer" viewBox="0 0 ${W} ${H}" aria-hidden="true">${front.join("")}</svg>`;
const stage = `<div class="fx-stage" tabindex="0">${backSvg}<canvas class="fx-layer fx-gl" aria-hidden="true"></canvas>${frontSvg}</div>`;
const page = k.pageHtml({ title, theme, body: `<style>${CSS}</style>${k.plateHtml({ ...card, body: stage })}`, script: kitScript() + glScript() + LIVE.replace("__DATA__", JSON.stringify(DATA)) });
```

`live.js`:

```js
const D = __DATA__;
const stage = document.querySelector(".fx-stage");
const still = matchMedia("(prefers-reduced-motion: reduce)");
const LIGHT = document.body.dataset.theme === "light" ? 1 : 0;
const FRAGMENT = `
uniform float uHeat;
uniform float uLight;
const float R=${D.plateR.toFixed(1)};
const vec2 DECK=vec2(${D.deck[0].toFixed(1)},${D.deck[1].toFixed(1)});
float deckDist(vec2 p){vec2 q=abs(p)-DECK.x+DECK.y;return length(max(q,0.))+min(max(q.x,q.y),0.)-DECK.y;}
void main(){
  vec2 vb=viewOf(gl_FragCoord.xy);
  float px=pixelOf()/uCam.z;
  vec3 p=onFloor(vb,0.);
  float r=length(p.xy);
  float disc=1.-smoothstep(R-.7*px,R+.7*px,r);
  float onDeck=1.-smoothstep(-.7*px,.7*px,deckDist(p.xy));
  float halo=exp(-pow(r/(R*1.6),2.))*onDeck;
  vec3 col=tonemap(vec3(1.,.42,.12)*(disc*.9+halo*.35)*uHeat,1.2);
  float a=max(col.r,max(col.g,col.b));
  vec4 dark=vec4(col,a);
  vec4 light=vec4(vec3(.62,.24,.08)*a*.8,a*.8);
  gl_FragColor=mix(dark,light,uLight);
}`;
const layer = glLayer({ canvas: stage.querySelector(".fx-gl"), fragment: FRAGMENT, view: [D.W, D.H], camera: D.camera, uniforms: ["uHeat"], fixed: { uLight: LIGHT } });
if (layer) stage.setAttribute("data-gl", "");
const heat = { x: 0, v: 0 };
let target = 1, clock = 0, last = 0, frame = 0, visible = false;
function tick(now) {
  const dt = last ? Math.min((now - last) / 1000, 1 / 30) : 1 / 60;
  last = now;
  clock += dt;
  const moving = settle(heat, target, dt, 0.35, still.matches);
  if (layer) heat.x > 1e-3 ? layer.draw({ uHeat: heat.x }, still.matches ? 0.8 : clock) : layer.clear();
  frame = visible && moving ? requestAnimationFrame(tick) : 0;
}
const run = () => { if (!frame && visible) { last = 0; frame = requestAnimationFrame(tick); } };
new IntersectionObserver((entries) => { visible = entries[entries.length - 1].isIntersecting; if (visible) run(); }, { rootMargin: "120px 0px" }).observe(stage);
```

Without `uTime` animation this loop stops once the heat has settled. With an animated field (flicker, flow), keep running while the effect is above its activity threshold and visible, and stop otherwise.

## Uniform textures (more data than a float array)

Beyond the uniform forms in main §6: a `sampler2D` reads unit 0 by default, so create and update the texture on `layer.gl`. The ripple tank packs a 32 × 2 history into an RGBA8 texture, 16 bits per value (`PACK`, `put`, `unpack`), one texture per layer because each layer has its own context.

Ripple phase history, in full: each frame the page records the source's true phase, ω, k, damping per mm and 1/group speed, keeps 32 samples 50 ms apart, uploads them as a 32 × 2 texture to both shaders. Each point finds its age `r / groupSpeed` with one fixed-point step on its own history's group speed, and reads k and damping from that age, so a new wavelength spreads outward from the dippers as it really would. Phase is kept continuous through a change as `θ = kE·r − uPhase + Ψ(age)`, where `Ψ` is the phase the source gained since that sample beyond what its ω predicts (`lag` in `packHistory`). The first version `θ = k(age)·r − φ(t)` raced far crests (`r·dk/dt` aliasing) and its amplitude damping (`calm`) blanked the pattern (mean paper brightness dipped 17%). Now at a fixed point crests move only as fast as ω changes, no amplitude damping is needed, and a small motion-blur term (`gMove`, how far crests move per frame) softens caustics during fast changes.

## Craft-rule anecdotes behind the main rules

- Whole-card flash: a flash plus a CSS veil at 0.9 opacity whited out the whole card for six frames; the veil is now `flash × 0.32`. An alpha `t·e^(−t)` ties decay to rise and stays white too long; `burst(age, rise, fall)` (smoothstep attack, exponential decay) with 50–90 ms attack and zero slope at onset replaced it: `const flash = calm ? 0 : burst(sinceMain, 0.08, 0.13);` Every event (flash, shock, ground ring, shutdown pop, card shake) rides it.
- Hue/spring numbers: even driven by pressure, orange→violet crossed its smoothstep window in about 0.23 s on a fast spring, and brightness dipped 33% and came back inside the 130 ms flash — a cut hidden by a flash. Fix: hue on its own critically damped `settle(burn.hue, lit && burn.pc > 0.2 ? 1 : 0, dt, lit ? 0.32 : 0.5, calm)`, sent as `uHue`; brightness as a separate JS `uGlow` falling monotonically 1.15 → 1.0 as hue rises; pressure spring critically damped (stiffness 20, drag 2√20) so it doesn't overshoot to 318 bar. Making that spring critical nearly vanished the preburner tongue; that leg needed its own stiffer critical spring (stiffness 64).
- First light (ripple numbers): lamp fades in over 0.9 s on first view, `smooth(0, 1, (lampClock − 0.15) / 0.9)`; in dark the SVG plain-water fill fades out on the same value through CSS var `--rt-lamp`. In light the paper is drawn from the first frame (lamp 0) at its unlit grey (`off`) and mixed toward lit ink by `uLight`, and the plain-water fill is hidden whenever WebGL runs.
- Never-rest loop: a blind-test bench kept its whole tick at 60 fps forever because one envelope settled at 0.54 instead of 0. Split the loop (SVG work only while something in it changes; effect alone, at reduced rate if slow).
- Reduced-motion steady states: Raptor jumps to main stage, ripple tank to its current f and d; `uTime` frozen (Raptor 0.8), event envelopes zeroed, redraw only when the uniforms JSON changes.
- One-shot flags: re-igniting within 2 s of a shutdown lost the next shutdown pop because the pop's clock was only reset after a quiet period; a per-burn `popped` flag decides it. Resetting the clock in `ignite()` would have cut off a pop still fading.
- Hard cut-offs that showed: a bead term cut at both ends by an `if` (now smoothstep in/out); the plume's `if` box, `s < .01 continue` and `step(ax, R0)` halo mask (all seams); a screen-space glow column whose last rows still had alpha 11–19/255, ending in a straight line under the deck (now a world-space halo bounded by the ground; last 10 rows/columns read exactly 0); a wide `exp()` flash and floor-coordinate steam still visible at canvas edges (both now fall to zero inside the canvas).
- Cell noise looks only inside its own cell: keep `offset + wobble + radius + tail` under half a cell, or test the 3 × 3 neighbouring cells. A blind-test bubble field let a centre sit 0.31 of a cell off-centre with reach 0.86 against a 0.85 half-cell — clipped flat at the cell edge.
- Dither code (Raptor `inkOf`, after tonemap, gated so empty pixels stay exactly 0):

```glsl
col=tonemap(col,1.15);
float m=max(col.r,max(col.g,col.b));
float n=(hash12(gl_FragCoord.xy+fract(uTime*.61)*91.)+hash12(gl_FragCoord.yx*1.37+fract(uTime*.37)*57.)-1.)/255.;
col=max(col+n*smoothstep(0.,1.5/255.,m),0.);
```

Without it, large soft terms became 8-bit staircases (runs of 18–34 px per level), and screen blending made them worse.
