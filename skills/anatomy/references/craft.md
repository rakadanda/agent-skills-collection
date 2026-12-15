# Craft

How a figure comes to read as a crafted object rather than a diagram. Every rule came from a rejected or approved figure. Full recipes are in the detail files at the end; this page keeps the principles and numbers needed every turn.

## 1. What "crafted" means

1. **A real object you could build.** The reader names it at a glance: a test rig, a dial indicator, a chest of drawers, a gantry plotter, a lock. Invent it for the subject; never trace a reference.
2. **Many small, precise parts.** A good inline figure has 30–60 solids and 300–500 paths. A hero can carry far more: the desk computer about 85 solids, the Raptor about 270 solids in 478 depth-sorted items. Every part rests on another part, aligns to its neighbours and has a job. Density comes from structure (feet, rails, stops, bushings, knobs), not from texture.
3. **Volume.** Real thickness, sides shaded in four tones, lighter tops, bevels that catch light, and a soft halo underneath.
4. **Calm.** Thin 0.6 px lines and a restrained palette. One lit accent tells the eye where to look. Motion is eased and slow enough to follow.
5. **Truth.** The readout shows live, correct numbers, and the motion follows the real model: springs with real stiffness, true sizes and thresholds.

## 2. Anti-patterns

Each of these was rejected on a real figure. Don't do them:

- **Abstract stacks.** Floating plates, slabs or tiles standing for "layers" read as nothing. Make layers drawers, trays in a rack, plates on guide pillars, or cards in a holder.
- **One big plain slab.** Break a large surface into base, carriage and parts; add a groove, screws, a ruler and a label plate.
- **Blueprint furniture.** Leader lines, numbered balloons, dimension arrows, hatching, dashed hidden edges and floating labels belong in the legend and caption, not the drawing.
- **Lines that stop in mid-air.** Guide fans, connectors ending short of a part, a crease stopping before the silhouette corner. Every line lands on something.
- **Wireframes.** See-through boxes where the back edges show.
- **Colour everywhere.** Monochrome plus one lit accent; true RGB only for colour channels. A fluid is not colour by default: oil, water and coolant are tints of the figure's own inks, and the `--no-webgl` fallback draws the same tint the shader does. (One bench painted its oil saturated orange, fallback grey.)
- **Text in the drawing.** At most one tiny engraved label (`FaceText` on a face). Everything else goes in the card corners, legend or caption. Text a machine itself displays is exempt — see §9.
- **Copying a reference.** Take mood and finish from a reference, then invent the object.
- **Raw pointer jumps.** Parts that snap to the cursor. Ease everything.
- **Pipes through pipes.** On the first Raptor the owner zoomed in and found cables passing through the main ducts and through each other, "which makes no sense". At 1× it looked fine. Keep every pipe clear of everything but its own connection, draw every crossing in true depth order, and let `kit/audit.mjs` prove both (§7).
- **Textures that stop.** Bolt dots stopped dead mid-surface; a bell and throat shaded as a staircase. Owner's rule: if a texture has to end, "we'd rather fade them out at the end than an instant stop". Shade curved surfaces smoothly; end a texture on a real edge or fade it. Same fault on flat faces: a tank weld inset 6 units from each rounded corner, a manifold line inset 4, ticks floating on a bare plate, ribs stopping 2 units short of seams, a hose braid as a dashed centreline breaking at every joint. `node scripts/lines.mjs page.html` fails every floating line end (§7, detail files).
- **Shaders that pop or are cut.** The first Raptor plume changed colour instantly between phases, "as if cut out", and a glow ended in a straight line at the canvas edge. Every shader term rides an envelope and reaches zero before any bound (`webgl.md` §7).
- **Stand-in shapes.** To quiet the audit a builder recorded a 0.45-thick disc at the tip of each of five overlapping rod copies and a sliver for a rod sunk into its cylinder head; the audit passed silently and the lit rod's outline notched every 12 units while it moved. Record the true shape of what you draw; the audit fails an item whose recorded shapes cover less than 60% of its drawing. A sliding rod is one rod (§3).
- **Dark-theme glows pasted on white.** Light ships (§6); seven shader figures built on a dark plate had to be converted. Darkening a dark glow gave "red ink smoke", outline flames, dirt-like sparks, salmon glass, grey fades and cavities heavier as the fire went out. On paper, light reads through saturation and a darker physical ground.
- **Fixing one close-up by eye.** Tuning a painter's key or nudging a waypoint until one screenshot looks right breaks another frame or theme. Hand-set keys that looked right at 1× left the Raptor with 323 depth-order problems. Measure (§7), then look.

## 3. Parts vocabulary — principles

Full recipes are in `craft-parts.md`. Governing principles:

- **Ticks live on a strip or a dial face, rooted on its edge.** `topTicks` grows from `edge` — put `edge` on (or within 1 unit of) the strip's edge; `sideTicks` hangs from the face's top edge, not 2 below. A row of marks on a bare plate floats at both ends. The label plate's rule lines stand for printed text and may stop on a bare face — pass `free: true`.
- **A seam, weld, band or lid line on a box wraps the visible corners** and ends exactly on the vertical silhouette edges (`k.sideSeam`), passed as the slab's `inner` under the outline, with the slab's own `steps`. A line belonging to one face runs the full face, edge to edge. Slots and vents are closed outlines with no ends. Never inset a line a few units from its corners.
- **A rod that slides out of a gland is one rod**, built at full length (visible plus stroke) with the part inside the gland clipped away (`G.rodOut`, recorded with `A.slide`). Never fake the extension with overlapping copies: each copy's lit edge stops where the next one's fill starts.

## 4. Tones

| Element | Tone |
|---|---|
| Base, feet, floors | `lo` |
| Structure: posts, rails, frame, carriage, case | `mid` |
| The subject: the thing being explained | `hi` |
| The part the reader should watch now | `lit` (one only) |
| Grooves, inset outlines, floor grid | `faint` |
| Minor ticks | `lo` |
| Major ticks | `mid` |
| Zero mark, pointer line | `hi` |
| Screws and rivets | dots `mid` at 0.4–0.55 |
| Crease (top/side join) | `faint` (default), `lo` on hi parts |

A `Solid` with `lit` gets a white edge and a lighter top. Use it for the moving subject, the plunger or a picked drawer.

## 5. Painter's order

- Draw the base first, then everything resting on it. Within a level, sort by `depthOf(centre, P)` ascending: far before near.
- **Split wrapping parts.** For a spring or a frame around a carriage, draw the back half, then the inner part, then the front half. In the test rig: back frame bars → rods with the back coil halves → carriage → glass → front coil halves → front bars → dial.
- **Moving parts** are drawn at their slot in the order, inside a `<g transform>` that moves them. If a moving part can pass in front of and behind the same neighbour, split the neighbour or bound the motion so the order never changes.
- **Things standing on a stepped surface:** order the steps so the taller ones are further back, so a probe resting on a lower step can't be hidden by a taller one in front of it.
- Vertical parts that pass through a horizontal one (a post through a clamp) are drawn in two segments, below and above, around the horizontal part.
- **A clip cut is an edge.** Make the clip's section flush with the joint plane, and draw a stroked edge along the cut that moves with the clip (`data-clip`). On the plasma cutter a run reached 26 units past the joint into the loop's hollow and ended on an unstroked cut — no re-ordering could fix it, because the loop end really is behind the run.
- **Dense figures settle their keys from geometry.** Past a few dozen overlapping parts, hand-set biases fight each other. Record true shapes and let `kit/audit.mjs` measure which surface is nearer wherever two items overlap, then `orderKeys` raises each key just enough to satisfy every pair (`kit.md` §12). What it can't satisfy is a pair that interlocks, which needs a split. The first Raptor's hand-set keys left 190 pairs wrong assembled and 133 apart; measured keys took both to zero.
- **Crossings sort per chunk.** A pipe or cable is drawn as `tubePieces` chunks, each its own item at its own depth. Where two lines cross on screen, the nearer chunk is drawn later; a crossing can only be ordered if neither chunk also runs behind the other somewhere else, so break long chunks at a crossing (`breaks`).

## 6. Camera, composition and themes

**Camera and composition**

- Default camera: azimuth 45°, elevation 30°. Rotate the azimuth (35–60°) so the face that carries the mechanism points at the viewer (the test rig uses 57° to show the long side). Raise the elevation to look into something open: the ripple tank uses 44° so the water surface and the paper under the tank both read.
- Fit with `fitProjection(boxCorners(...) ∪ tallest points, width, height, { pad: 24–34, azimuth })`. Typical viewBoxes are 600 × 340–380.
- The object fills about 55–65% of the card. Leave air around it, don't let it touch the corner labels, and keep sizes consistent across a set of figures.
- On phones (390 px) it must still read; if parts get too small, scale the SVG to about 110–118% in an `overflow: hidden` card with negative margin (`stretch.css`, test-rig example).

**Themes**

`ISO_CSS` defines tokens on `.iso`, with dark as the default and `.iso[data-theme="light"]` for light. Every fill and stroke reads a token, so a theme is just a token set:

- **Paper** (`--anatomy-paper`) equals the card colour, so fills hide what is behind without showing as patches.
- **Shades.** Four steps from darkest (0, facing away from the light) to lightest (3). Keep them close: about 3% apart in luminance.
- **Lines.** In dark mode, `hi` is near-white and `faint` barely above the paper. Light mode inverts this.
- **Halo.** A blurred dark fill under the base: strong in dark mode, about 30% in light.

**Light ships.** Every figure on the isometrics site is light, including its shaders. Design light first and keep dark working where that is cheap:

- **Every colour is a token.** A colour typed into a figure's CSS or shader is a theme bug waiting to happen. Give it a light value and a dark override (`.x { --x: … }`, then `.iso[data-theme="dark"] .x { --x: … }`). Where the shader needs the same colour, read it from the token (`webgl.md` §8.3).
- **Cavities get their own token set.** A furnace mouth, ladle, cutaway vessel, water column or duct window is darker for a reason: soot, refractory, depth, shadow. Give its group a class redefining `--anatomy-paper`, `--anatomy-face`, `--anatomy-top`, the four shades and line tones to darker, warmer or bluer greys. Keep all tones so it still has form, mix toward the light's hue by a live-code variable, and set tokens to `inherit` in dark. Glows then have a ground, not a black box.
- **Mind nested themes.** A dark plate can sit on a light page. A rule written `.iso:not([data-theme="dark"]) .x` also matches through the page around it. Order the dark rule after the light one, or key on the plate's own theme.
- **Opacity fades a pale colour to grey.** Anything that fades by opacity in light (a fallback glow, a lit accent) gets a saturated token, and its tints are multiply-blended so the lines under them stay visible.

## 7. Round parts, pipes, contacts, clearance and shading — principles

Turned parts and pipes (`kit/lathe.mjs`, `kit/tube.mjs`, `kit.md` §§10–11; working recipes in `examples/raptor-engine/build.mjs`). Full detail — meridians, flanges, saddle pads, waypoints, junctions, the six-step clearance proof, curved shading, harness routing — is in `craft-pipes.md`. Governing principles:

- **Think in meridians.** Write a turned part as its half-section `[s, r]` and turn it with `G.solidOf(profile, F, P)`. Steps and shoulders (radius jumps at one `s`) make the machining creases. Curves are many smooth points (`[s, r, 1]`), shaded smoothly by the kit (`smooth: "auto"`); pass `smooth: false` only to opt out.
- **A waisted body is never hulled.** A concave profile (throat, spool) must use its true silhouette, not the hull of its rings, or it reads as a straight cone with a seam stopping short.
- **Cut long bodies into bands** (`G.bandsOf`) so each band depth-sorts against the pipes that wrap it, and split a band where a ring sits on it (band, ring, band). Seams on curved surfaces are `G.arcOf(...)` passed as the solid's `inner`, ending at the limb.
- **Seat flat flanges on curved bodies on a saddle pad** when the rim gap (the sagitta, `R − √(R² − a²)`) would exceed about 0.15 (`G.saddleOf`). Keep the pad inside one band of its host and off the host's silhouette, and give the pad to the host's assembly — a pad cut to its host's curve shows a jagged cut base if it flies away with the pipe.
- **Pipes bend; they don't kink.** A few straight legs between real ports, then `fillet` with a bend of about 2.6 × the pipe radius. End every pipe on a port with a flange, or on a block with a terminal dot. Use few sizes, all big enough to tell apart: main ducts (r 5–8), feed lines (r 2–4), sense lines (r 0.9–1.5), cables (r 0.5–0.65). Route big lines first, then smaller ones round them; start out along the port's normal; follow the structure; stay on your side; prefer legs across the screen; leave straight room for fittings; never land a last leg along a rod, tie rod, post or rail on screen.
- **Parts meet flush, tangent, or rim-on-surface — never sunk in.** A sunk part is both in front of and behind its host, and no painter's order can draw it. Branches leave from a ball tee or a saddle pad, never from a bare spot on a run's skin. Every solid is connected through contacts to the stand; a clamp that touches only the cable it holds floats.
- **Clearance is proved, not eyeballed.** Keep about 1.5 radii between a pipe's centreline and anything but its own connection. Record true shapes (`A.recorder`), settle with `A.settle(R, P)` at rest, apart and through the explode, and end with `A.auditOrExit(R, P)` until `--audit` prints zero. An interlocked pair is a geometry bug — split, gap or tangent contact, never a key bias. No screen double-backs, no pinched bends, crossings once on straights well apart in depth. (First Raptor: 54 clearance, 323 depth-order problems → zero.)
- **Curved surfaces shade smoothly, never in a staircase.** Tone bands taper to nothing instead of ending on a straight cut. Any curved body larger than a fitting needs an analytic profile with `smooth: { slope }`. A texture on a pipe follows its cross-section (`tubePieces(…, { rings })`), never a dashed stroke down the centreline. Ribs, bolt circles and single stopping lines end on an edge or fade out (`fade`, `fadeLineSvg`).
- **Route harnesses in lanes.** Parallel lanes on a ring round the body, entered and left in order, short branches straight to the plug, clamps gapping each cable, every end landing on a connector, plug, sensor tip or terminal dot. Build the readout from the list of routes you actually drew (the first Raptor readout claimed 8 cables while 11 were drawn).

## 8. Exploded views

An exploded view earns its place when the parts are the explanation (what feeds what, in what order). Full detail is in `craft-views-screens.md`; springs, staggering and per-frame depth re-sorting are in `motion.md`.

- Choose the assemblies the real thing comes apart into (the Raptor has 11), not single solids, and move each along its real disassembly direction far enough that its silhouette clears its neighbours.
- Every part keeps a home. Bridging parts go with the assembly they stay attached to and still end on their own flange, coupling nut or connector shell when apart; strut ends are ball studs on their hosts; saddle pads stay on their hosts. Mark each end that comes off its mount when apart (`free: [true, false]`); the audit's `looseEnds` fails every other homeless end.
- Highlight and motion are separate: a part highlights with one assembly but rides another's spring (`ride`, `data-ride`). Moved on its own spring with another assembly's vector, it slides along its mount and sinks into it mid-flight.
- Choose vectors and stagger so nothing passes through anything in any frame (the audit replays the real springs, opening, closing and reversing halfway). List assemblies in the legend as numbered buttons (`01 Gimbal and thrust puck`…) that select, the same as hovering does.

## 9. Screens and things on faces

A screen, dial face or display is drawn in the plane of the face it sits on (`examples/desk-computer/`); full detail is in `craft-views-screens.md`.

- **The face plane** is `sideMatrix([0, y], 0, P, "left")`: draw everything on the screen (glow, scanlines, mark, `<text>`, cursor) in flat local coordinates inside that `<g transform>`. Clip the screen to its rounded outline in the same plane and draw the recess's inner sides shaded by facing.
- **Text the machine displays is part of the object**, not a label, so the one-label rule doesn't apply. Keep the machine's own type and size, and fit it: cap height about 0.55 of the window's height, and the widest string you will ever show (`8.88`, the longest unit) must fit the width with a margin of about a tenth of the height. Clip it to the window. (A flow meter set 5.6 px digits in a 12.8 × 8 window, so the leading digit crossed the border and the digit tops ran into the unit label.)
- **Content seen through an opening** sits behind the face: draw the opening's inner walls between face and back plane, shaded by facing, and clip the content to the opening as well as to its own plane. A strip of bare face inside the opening reads as a hole drawn on the surface. For a shader behind an opening, `webgl.md` §5.

## 10. Shaders

Fire, exhaust, water, caustics, lamp light and steam go in a WebGL layer *inside* the drawing, in world space and the same camera, between back and front SVG. Everything here still applies around the effect. `webgl.md` has the stack, camera contract, craft rules (nothing pops or cuts off, tonemap/dither, blending) and verification; its §8 covers light: inks solved for paper, ink growing with light, a dark ground for every glow, recipes (hot metal, glass, sparks, flame, steam, plasma, Cherenkov) and a matching no-WebGL fallback.

## Detail Files

- `craft-parts.md` (this folder) — §3 recipes in full (base plate, ruler/label, seams, rod-out, rails/carriage, post/clamp, knob, coil, dial, drawer, turntable, dot grids, lamp/probe). Open with `muse.read` when building any of those parts.
- `craft-pipes.md` (this folder) — §8 in full (meridians, flanges/saddles/valves/volutes, pipe sizes, waypoints, junctions, six-step clearance proof, curved shading, harness). Open with `muse.read` for any turned part, pipe, cable or curved surface.
- `craft-views-screens.md` (this folder) — §§9–10 in full: exploded-view rules and screens/faces (face plane, recess, face motion, displayed text fit, content through openings). Open with `muse.read` when exploding assemblies or drawing on a face.
- `kit.md` — kit API (§10 lathe, §11 tube, §12 recorder/settle/audit). Open with `muse.read` for any helper signature.
- `webgl.md` — shaders in the drawing: layer stack, camera contract, craft rules, light theme (§8). Open before writing any shader.
- `motion.md` — live behaviour, springs, staggering, per-frame re-sorting. Open for motion and explode timing.
