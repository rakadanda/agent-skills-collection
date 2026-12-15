# WebGL detail — light-theme recipes, tokens and reviewer table

Detail for `../webgl.md` §8. Open when a shader must read on paper (light theme), when choosing a phenomenon recipe, or when a reviewer symptom matches the table at the end. Light is the shipping theme: seven figures were built on a dark plate then converted (pool reactor, foundry pour, afterburner, glory hole, tokamak, plasma cutter, forge), three review rounds each; every rule here is one of their findings.

## Anti-pattern and good model

The Raptor's light plume (`inkOf` in the historical `examples/raptor-engine/live.js`, not in this local copy) multiplies every hue by fixed dark red `vec3(.62,.34,.3)` and sets alpha to brightness, so the hottest gas comes out darkest and most opaque. Reviewers called it "red ink smoke". Don't copy it.

The ripple tank's grey ink (`uPale`) is a good model for light that isn't a glow: tone curve `1 − uExpo.x/(1 + (e/uExpo.y)^uExpo.z)` takes crests to near paper-white and troughs to the kit's greys, and its water writes only the change from flat water.

## Paper ramps with numbers

Ink inversion over white: `inkFor(seen, cover)` in main `webgl.md` §8.1 — composites to exactly `seen` over white.

- Reactor `paperOf(e)`, `e = 1 − exp(−2.3·max(lin))`: white → `TINT (.85,.93,1)` → `BODY (.2,.46,.94)` (by e .12–.5) → `RIM (.2,.68,1)` (.4–.65) → `ICE (.9,.98,1)` (.6–.9). Alpha floor: `WASH·smoothstep(.6,.9,e)`, WASH .52 — without it a near-white core has alpha near 0, SVG lines show through, it reads as a hole.
- Afterburner `paperOf`: white → body → pale core, inverted the same way. Alpha floor `COVER·smoothstep(.45,.92,m)`, COVER .94.

One ink per kind, composited in the shader back-to-front with `vec4 over(vec4 top,vec4 under){return top+under*(1.-top.a);}` — clearest example, plasma cutter `lightInkOf`: `over(arcCore, over(bodyInk(body), over(arc, over(fumeInk, over(steamInk, tintInk(tint))))))`. If you sum energies first and ink the sum, everything gets one hue and the pale core is lost.

| Term | Ink | Seen in |
|---|---|---|
| Emission, the hot thing itself | ramp body plus a pale core, alpha up to .96–.97 | plasma cutter `bodyInk`, forge `barInk`, tokamak `glowInk` |
| Light falling on a surface | hue pulled warm or cool, alpha capped at .5–.8 | foundry `castInk`/`tintInk`, tokamak `tintInk` (.5), plasma cutter `tintInk` (.75–.8) |
| Haze: steam, smoke, fume, breakdown gas | grey or lightly tinted, alpha `1 − exp(−density·k)` | plasma cutter `hazeInk`, tokamak `gasInk`, forge steam |
| Sparks and streaks | on top of everything | foundry and forge `sparks` |

The other figures use `vec4(colour·a, a)`: `colour` from a ramp, `a` from a saturating curve of energy (tokamak `glowInk` is an example). Both forms work; `inkFor` also guarantees the colour the reader sees.

Finish: clamp `rgb ≤ a` after every sum (afterburner showed a 1-LSB premultiply overflow); dither the final premultiplied value, rgb and alpha both, gated by `smoothstep(0.,1.5/255.,a)` (glass furnace `paperOut`, foundry `dithered`); canvas edges exactly 0; tonemap energy before a ramp, never `clamp`.

## Ink-grows-with-light numbers

- Fade the finished ink once: scaling premultiplied ink by `u` is an exact linear crossfade from bare paper to full picture, monotonic in every pixel (reactor `ink*=uFirst`, glass furnace `paperOut(overInk(gas, ink)*uLit)`). The glory hole first faded each term (`*uLit` in `holeOf`, port bore, ball): pale core arrived before its saturated body, ground darkened, first light went pale then dark. Build every light ink from unfaded tones (`litOf()` returns 1 in light), fade only the result.
- Fade a glow by energy and alpha together: alpha-only leaves a milky grey (tokamak contact band); energy-only runs back down the ramp. Tokamak: `hot+=glowInk(c*level*(.3+.7*hold))*hold*(1.-hot.a)` — energy scaled to a floor, alpha the rest of the way; the band stays pink-mauve as it goes.
- Hue at steady brightness (afterburner cavity got 55% heavier as flame went out: tonemap reddens hue as energy falls, alpha near cap so ink rises): divide burn by local lit strength before taking hue (`burn/lit`, `lit = la.x·glowOf(la.y)/LIT_GLOW`); blend hues by each part's share of energy; tie alpha to energy `cap·(1 − exp(−1.6·e/cap))`; at low cover warm hue toward `EMBER` and scale alpha by `inkOf(hue)/inkOf(ember)` so ink stays the same. Result: window ink fell monotonically 1894 → 155 on the cut.
- Hand-offs are plain premultiplied mixes: afterburner jet has dry blue and lit warm copies crossfaded `mix(blue, warm, lift)`; a `max(alpha)` cover doubled the dry jet's ink. Gate each copy so it can't pick up the other's terms (dry shock disc leaked into warm copy as a cream patch).

## Ground tokens (SVG cavities)

A group class redefines kit tokens for everything inside it; in dark the same tokens are `inherit`. All four shade tones stay, so the inside has form and reads as refractory/soot/deep water, not a hole.

- Afterburner `.ab-inside`: paper `#4a453f`, shades `#3c3833`–`#544e47`, lines `#5e5952`–`#9b958b`.
- Tokamak `.tk-cavity`: `#66646e`–`#8b8992`.
- Foundry sooted bore tones (`--fd-bore-*-sooted`, a `color-mix` of `--anatomy-shade-0` with `--fd-soot-ink: #2f2a25`).
- Glory hole `--gf-void`, `--gf-bore`. Reactor water-column gradient (`--rx-water-top/-mid/-deep`, `#edf2f4` → `#c9d7e0`).

Live tint: the same tokens `color-mix` toward the light's hue by a variable the loop writes — `--ab-flame` at 30% on faces, 55% on lines/back plates; `--tk-cold-mix` for breakdown violet. The SVG ground warms with the flame even without WebGL.

Shader ground equals SVG ground: where the shader paints an opaque cavity (glory hole `holeOf = overInk(emberInk(t,1.), vec4(SOOT,1.))`), read the token rather than retyping it. The foundry adds a probe path, sets its fill to each `var(--fd-…)`, reads `getComputedStyle(probe).fill`, passes the result as a `fixed` uniform (`paintOf` in its `mount.ts`).

Long-range wash (tokamak): vessel read grey at flat-top until `skin*(.14*exp(-gap/(.22*U))+.17*exp(-gap/(.9*U)))` tinted walls magenta. Measured on the column: `#6e6c76` plasma off, `#786778` with wash at .17 (reads lit); at .1 still grey.

No bloom in empty air: in light, a halo around a stream or sheet hanging in air is a smudge on the paper (the foundry's stream and notch glows were). Drop halos in air in light; keep the limb rim inside the body and the tint on the surfaces the light reaches.

Light only where the source can see: reactor surface light leaked onto a shield's cut face/coping until its seal test used the true top of the tank lip (`RIMZ`) rather than the deck. Plasma cutter lit the slat bay under the jet's lower end while the jet was visibly in the next bay; its `bayLight` now lights each bay by its share of the jet column, crossfading bay to bay as the jet moves.

## Recipes by phenomenon (values)

Blackbody order is mandatory: dull red → orange → yellow → near-white, no other order, no salmon stage. Keep one stop table in the model, compile it to GLSL and use the same table for the fallback (foundry `INK_STOPS`/`inkRampGlsl`/`glowInk`; forge `STEEL_INK`/`steelInk`/`steelInkOf`).

**Molten metal, forged steel, billets, kerfs.** Index the table by brightness temperature (foundry `brightOf` inverts Wien from the green channel), so a dim far wall and a bright pour read from the same table. Forge stops: 560 °C `(.45,.09,.05)`, 680 `(.56,.07,.04)`, 780 `(.78,.10,.03)`, 950 `(.95,.38,.06)`, 1150 `(1,.78,.12)`, 1260 `(1,.93,.78)`. Alpha opens at visible glow: `steelGlows` over 560–820 °C, or foundry `INK_FROM`/`INK_FULL` over 470–590 °C, crossfading from the metal's own ground tone. Rim cooler/darker: `steelInk(t − 140)`, foundry 150 K limb drop. Pale core only in hottest centre (`steelPale` over 1050–1280 °C, at .8). Dark skin under the glow grows as metal cools: forge `barInk` from oxide `(.28,.29,.32)` to skin `(.24,.22,.23)`, cover up to .86. Reviewers' words for the foundry stream: "a cream core with an orange skin".

**Glass gathers.** Alpha is a luminance gate: `GLOW_SEEN` .008–.028, about 600–710 °C. Colour `pow(hue, mix(1.6,.8,warm))*mix(.62,1.,warm)` (deep cherry → red → orange). Pale core `CORE_PALE (1,.88,.62)` where the pixel's own emission is brightest (`cored`, luminance .14–.24), not at a fixed radius. Cool skin `SKIN_COOL (.3,.11,.07)` only recedes. First version had a salmon stage: red mixed toward white is salmon and no temperature looks like that — go through orange and yellow before anything turns pale.

**Sparks.** Saturated head, darker cooler tail: plasma cutter `tailCooling` sets tail at 0.62 of head temperature; forge tail ink `(.42,.07,.02)`, alpha .75 capped at .8. Only youngest third gets a pale core (`u < .35`). Streak at least about 1.25 device px wide (`max(.35+.6px, 1.25px)`) or diagonal streaks bead at 10–24×. On white a spark is ink, so over a hotter emitter it must vanish: foundry multiplies spark ink by `1 − cover·smoothstep(sparkT−60, sparkT+60, tb)` against metal and glowing bore. A spark behind a jet fades by depth: `cover*smoothstep(-.4,.4,tJet-tS)`.

**Flame and exhaust.** Saturated orange-yellow body, translucent edges, weighted toward axis in light: `mix(1.,1.3-.6*smoothstep(0.,rf,r),uLight)`. Cut the limb mantle (`mix(.8,.3,uLight)`) — the shell that gives a dark plume its edge inks an outline on paper and leaves the flame hollow. Raggedness only in outer part, widen hot axis, pale core at nozzle fading over .4–.9 of length. Cross-section check (afterburner final flame, ink edge-to-edge): `0 2 13 33 31 49 78 72 78 52 40 32 8` — peaks on axis. Dry jet is a faint blue column; shock diamonds are pale cream discs `CREAM (1,.95,.86)` with warm rim and soft edge (about .65 of disc radius); pushed stronger, a second diamond read as a knob/washer, so it stays a faint lens.

**Smoke and steam.** Light grey, never dark glow ink over it: edge `(.84,.87,.90)`, crown `(.97,.975,.98)`, underside `(.72,.76,.81)` by self-shadow; alpha `1 − exp(−density·k)`. Near a hot source warm toward pale amber (`mix(steelInk(T), CREAM, .5)`) — forge first laid glow ink over the cloud and reviewers saw a salmon blob. Quench puff is a `burst` leaving the tub: climbs 4 to about 40 units above water, slowing (`PUFF` in forge `shader.ts`), clears rim within about 0.15 s, widens 7 → 13, thins as it grows, shares the column's height window so it never cuts off.

**Plasma (tokamak).** Saturated magenta-violet `inkBody(chroma)=pow(chroma,vec3(1.8))*vec3(.93,.86,.97)`. Above m .55 core goes pale toward white with 8% chroma kept. Alpha `.97*smoothstep(.02,.42,m)*(1.-exp(-2.6*(m+2.*m*m)))`. Breakdown gas violet haze `(.52,.44,1)`–`(.74,.68,1)`, alpha at most .64; vessel interior seen through cutaway uses cavity tokens.

**Cherenkov (reactor).** Vivid cyan-blue in blue-tinted water column: paper ramp above over the SVG water gradient, hot end floored by `WASH` so the core covers fuel lines behind it. Compress pulse above critical (`1.+.75*log(level)`) so a 1.5 GW pulse brightens the pool without flooding the card. Hall-wall glow is a separate weaker ink (`HALL_INK` .35).

**Plasma arc (plasma cutter).** Violet arc `vec3(.6,.34,1.)`, pale core `vec3(.96,.95,1.)`. Warm tint on plate/water: `mix(vec3(1.,.5,.08),vec3(1.,.68,.3),…)`, alpha `.75*(1.-exp(-3.2*sqrt(m)))`.

## Fallback details

- Reading the theme: choose it at build time (`pageHtml({ theme })`, or `data-theme` on the React wrapper; on the isometrics site the figure's build returns `theme` and `LivePlate` wraps a dark plate in its own `.iso[data-theme="dark"]`). Live code reads the nearest `[data-theme]` — `root.closest("[data-theme]")?.getAttribute("data-theme") !== "dark"` — and passes `uLight` as `fixed`. Gate every light-only change on `uLight` so dark output stays as it was; keep dark working if cheap.
- No colour literals: convert hard-coded dark CSS colours to tokens with dark overrides — `.x { --x: light }` then `.iso[data-theme="dark"] .x { --x: dark }`. Shader constants that must match a token come from a probe (Ground tokens, above).
- Nothing with gaps under translucent ink: the forge's heat band was a set of strokes with paper between them, printing grey streaks through the bar's 14% transparency; it is now a face filled with the heat gradient.
- Blend: multiply saturated tints (darken, lines under them stay visible); normal-blend pale cores (multiply can't lighten). Reactor no-WebGL core: radial gradient `#fff` at .85 → `#dcefff` at .3, blended normally. Fallback colours from the same ramp as the shader (foundry `glowLightCss`; glass furnace `gatherInk` mirrors shader gather ink exactly). Opacity on a pale token fades to grey, so give the fallback the saturated hue: tokamak fallback rings set `--anatomy-lit: #e0409c`, `--anatomy-hi: #f27ec0`.
- Shape crossfade: tokamak no-WebGL plasma ring is 11 precomputed rings (`LIMITED_RINGS`), neighbours crossfaded with linear weights summing to 1 on the same eased radius the shader draws. With 6 rings a doubled outline showed mid-fade.
- Handover formula: fallback opacity `(1 − u)/(1 − u·α)`, α = canvas ink alpha where it matters (glass furnace `--gf-gather-fade`, α the gather's centre stop). Its other fallbacks stay full strength until the shader is nearly in: `clamp(0, calc(var(--gf-fallback, 1) * 12), 1)`.
- Every shader body has a fallback: foundry tap stream had none and was missing without WebGL; now an SVG outline rebuilt each frame from the same history the shader reads.

## Ink meets a line — details

- Stop at the stroke's inner edge: ramp face ink to full under the stroke, end at half the line weight in — 0.3 vb for the kit's 0.6 px lines. Measure the computed stroke width (forge's reviewer guessed 1.1). Reactor: `cutFade=smoothstep(-SEAM-.5*px,-SEAM+.5*px,gap)` with `SEAM=.3`; forge `strokeMeet`. Pad a tint by the same half stroke (foundry `ringLight`) so it never paints over the line and leaves no pale band inside it.
- Supersample where neighbouring rays disagree: reactor traces four sub-pixel rays, takes 16 samples when hit/depth/kind/normal/cut share differ (`apart`), so cut-face edges don't stair-step. At dpr 1 a canvas pixel is about as wide as the stroke, so one pixel of softness remains.
- Body entering from out of frame may fade in from the canvas edge in screen space: foundry tap stream fades in over 11 vb starting 10.5 device px below the canvas top, so the edge still reads 0 and the stream reads as coming from above.

## Reviewer table — symptom, cause, fix

| You see in light | Cause | Fix |
|---|---|---|
| A red-brown "ink smoke" plume | Hue × a dark multiplier, alpha set to brightness | A paper ramp: saturated body, pale core, alpha floor (§8.1 of main) |
| A flame drawn as an outline, hollow inside | The dark limb mantle | Weight the body toward the axis, cut the mantle |
| First light goes pale, then dark | Terms faded one by one before inking | Fade the finished premultiplied ink once |
| A glow fades out through milky grey | Alpha-only fade of a pale ink | Dim energy and alpha together |
| A cavity gets darker as the fire goes out | Tonemap reddens the hue while alpha holds | Hue at steady brightness, alpha from energy, ember match |
| A salmon stage as glass or steel cools | Red mixed toward white | A blackbody-ordered ramp, pale only past yellow, core where emission peaks |
| Sparks look like dirt on the metal | Dark ink over a hotter emitter | Drown sparks over hotter bodies; saturated head, darker tail |
| Spark streaks beaded at zoom | Tails too thin | At least about 1.25 px wide; thin the tail less |
| A spark shows through the jet | No depth test against the jet | Fade it by depth behind the jet |
| A halo stains the paper around a stream | Dark-theme bloom in empty air | No halos in air in light |
| A salmon blob in the steam | Glow ink laid over the cloud | Tint the cloud toward pale amber |
| The vessel reads grey with the plasma on | Tint falls off too fast | A long-range wash term |
| A pale fringe or white seam along an edge | Ink stops short of the stroke, or clears an unstroked crease | End the ink at the stroke's inner edge; draw the crease in ink |
| A cream patch in the jet | One copy picks up another copy's term | Gate each copy |
| The dark plate's fallback is invisible | A `:not([data-theme="dark"])` rule matched through the light page | Order the dark rule last, or key on the plate |
| A grey, washed-out fallback glow | Opacity on a pale token | Saturated tokens; multiply tints, normal pale cores |
| Grey streaks through a hot face | SVG strokes with gaps under a translucent ink | Fill the face |
| Light on a face the source can't see | A surface light without the true occluder | Use the same geometry the SVG draws |
