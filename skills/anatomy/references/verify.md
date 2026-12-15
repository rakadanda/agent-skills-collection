# Verify

Look at the figure the way a demanding reviewer would, before anyone else does. Rendering is cheap, guessing is expensive. Read every PNG you make: open it and look.

Run in this order: stills → driven states → line ends → geometry audit → orbit checks if 3D → close-ups → ink measurement if a light shader → review checklist. A zero audit is necessary, not sufficient: it can't see a seam, a staircase or a texture that stops, and it only checks what you recorded. Run the line check, then look.

## Capture and drive

`scripts/capture.mjs` starts its own headless Chrome (set `CHROME_PATH` if it can't find one), loads a file or URL, clips to the first `.iso-plate` by default, and prints the readout, console errors, and whether the page scrolls sideways. `--select` takes any CSS selector. Both scripts run Chrome with WebGL on (`--enable-unsafe-swiftshader --ignore-gpu-blocklist`); use `drive.mjs` for anything timed or slowed down.

```sh
node scripts/capture.mjs page.html --out shots/desk.png                    # desktop 1440, dpr 2
node scripts/capture.mjs page.html --out shots/phone.png --width 390       # phone
node scripts/capture.mjs page.html --out shots/tour.png --times 1200,2400,3600
node scripts/capture.mjs page.html --out shots/joint.png --zoom 200,80,220,170   # 4× close-up, card px
node scripts/capture.mjs page.html --out shots/still.png --reduced
```

`--times` delays count from the first shot and save as `name-<ms>.png`; a capture takes 60–200 ms, so closer delays run late. `--key` uses the same codes as drive (`7`=Digit7, `.`=Period, comma=`Comma`). Defaults: `--width 1440 --height 1000 --scale 2 --wait 2500 --zoom-scale 4 --theme dark|light`.

`scripts/drive.mjs` runs a scripted headless session (hover, click, type, wait for a phase, slowed contact sheets, `--no-webgl` fallback) and prints the readout after each shot. Actions: `scroll, wait, move, click, drag, key, slow, until, eval, shot, sheet, turn, orbit, lines` — full table in Detail Files. A missing/`null` selector means the first `.iso-plate` (for `key`, `[tabindex="0"]`); fractions run 0..1 across the element.

Traps that change results:

- `--theme` only emulates `prefers-color-scheme`. Kit pages take their theme from `data-theme` at build time, so check light by building `--light` and driving `-light.html`.
- Wait for a phase with `until` on the readout text; don't guess a time. Long `eval`/`until` strings go in `--actions steps.json`, not inline JSON.
- Pages inline live code as `<script type="module">`, so top-level variables are invisible to `eval`. Read state through the DOM (readout, `aria-valuetext`, `data-*`); install per-frame hooks with `--preload`.
- Sheet frame spacing is `every` plus capture time. Slow mode (`["slow", 0.05]`, or `--preload` with `window.__driveSpeed=0.04` for load-start effects) slows `requestAnimationFrame`/`performance.now` but **not** `setTimeout`: an idle tour's wall-clock resume timer can restart the tour mid-sheet. Stop the tour, wait for rest, then start the transition — see Detail Files before every slowed sheet.
- Test drag-to-turn with the real `drag` action: `PointerEvent`s from `eval` have no active pointer and `setPointerCapture` throws.

## Line ends — gate: 0 floating

The audit sees recorded shapes, never line markup, so it can't see a seam, rule, rib or tick stopping mid-face. `scripts/lines.mjs` checks the drawing itself:

```sh
node scripts/lines.mjs page.html --out shots/lines.png
node scripts/lines.mjs page-light.html --out shots/lines-light.png --reduced
```

Every open subpath of every `.iso-line` must end within 1 viewBox px of another stroke, a dot or an outline, or under a later fill; a tick (≤7 px) needs one end rooted within 2 px. Kit outlines/creases/bevels/tube edges and `fadeLineSvg` ramp-outs pass. `lineSvg(d, { free: true })` is only for ends meant to stop — rule lines standing for printed text, a needle's tail, a pointer's tip — and nothing else. Run on both themes and in every resting pose; fix until it prints `line ends: 0`. Each floating end prints in card px (ready for `capture.mjs --zoom`) with the start of its `d`; `--out` rings them. Fix table (box seams wrap corners via `k.sideSeam` as `inner`, ribs end on seams, ticks sit on a ruler strip, vents are closed slots, label rule lines are `free`) is in Detail Files.

## Geometry audit — gate: `audit passed`

Screenshots catch only what you think to look at; a cable through a duct or a part drawn over its neighbour is invisible at 1× and obvious at 4×. Wire `kit/audit.mjs` into the build (`kit.md` §12): helpers into one `A.recorder(P, { order, spring })`, `A.settle(R, P)`, end with `A.auditOrExit(R, P)`, then `node <build>.mjs --audit`. It exits non-zero on any failure. Every line counts, including mid-flight frames and `items with no shape`, except the read-only lists `in passing` and `free ends apart`.

Gate: zero on every failing line — clearance, terminals, loose ends, screen folds, support, depth order, through in mid-flight, self-overlap, wobble, saddles, stand-in shapes, crowding — assembled, apart, and in every replayed explode frame (opening, closing, reversing). No interlock hidden with a key bias; every excused pair (`allow`, `crowd`, `cover`) looked at at 8× first. Shapes recorded must be shapes drawn, including sliding rods (`A.slide`); a stand-in shape that silences the audit is a bug. What each line means and its fix: Detail Files.

## Orbit — 3D figures only

A figure with turning groups (`3d.md`) adds the orbit audit and browser checks; run them on light and dark pages (full commands, states, and line list in Detail Files; detail in `3d-audit.md`, `3d-performance.md`, `kit-gl-turn.md` §§13–15).

- Only the full run's `turn audit passed` counts. `--quick` undersamples (continuity 100 vs 800 candidates, order scan a tenth of states) and `--only` ends `turn audit partial`, never `passed`. A full run can exceed a 10-minute shell timeout — run it in the background.
- Give every motion clip, at several turn angles: free and hinge groups are proved only on the states you give.
- Browser checks each run a control first; a control that doesn't fail means the check is broken. Gates: `--order` 0 live pairs (4+ interior px) at every angle/clip; `--pops` 0 surviving regions and 0 cores of 6+ px (read the 1–5 px cores); `--lines` 0 floating ends at 24 angles; `--perf` within budget at 1440 and at 390 with 4× CPU.
- Read orbit sheets (0–345° at 15°, 0.1° steps across the three largest order changes, every clip slowed) for spider angles, vanishing parts, and lines ending on another part's outline.

## Close-ups — gate: every junction shot and read

The Raptor's faults (cables over the main duct, a stepped bell, bolt rows stopping dead) were found on a light-theme close-up. Shoot that close-up yourself, everywhere, before anyone else does: build both themes, list every junction (flange, tee, elbow, ball joint, clamp, valve, bellows, band, saddle pad, crossing), curved body and band joint, texture end, flat-face seam/weld/stiffener, rib-row ends, sliding rod at rest/mid/full stroke, and window/screen; shoot each at 4× in both themes, assembled and apart (wait for the readout to reach its apart/rest phase first). Read each PNG for lines through or into things, wrong crossing order, bends/ends/clamps on outlines, flanges off or sunk into ports, stepped tone/scallops/pale wedges, bands ending on straight cuts, textures stopping mid-surface, hairlines at chunk joints, seams short of their edge or notching the outline, hose texture restarting at joints, rods breaking while moving, text crossing its window, shader spilling past a rim. Compare with the previous round's shot of the same region. Finish with a 4× grid detail pass: add the real parts that belong (screws, seams, bevels, label plates, scales, brackets), never decoration belonging to no part. Procedure and apart-state script: Detail Files.

## Light-theme shaders — measure the ink

Light is the shipping theme, and on paper a glow is ink. Conversions fail first on what one frame doesn't show: ink rising while light falls, a pale flash before the glow, a salmon stage, a fringe beside a stroke. So measure ink per frame (hook code in Detail Files; principles in `webgl.md` §8), once per region that matters, slowed, across first light, every phase change and the fade-out.

- Ink follows the physical quantity monotonically — up as light comes in, down as it goes; no hump at a hand-off, no dip at first light, brightness never rises during a fade-out.
- Colour ramp for hot bodies: dull red → orange → yellow → near-white, rim cooler than the centre, no salmon or grey stage. Cross-section across a flame/jet/stream peaks on the axis and falls to translucent edges.
- At 8–16× where ink meets an SVG stroke: ink stops at the stroke's inner edge — no pale gap, no ink over the line, no cleared crease.
- Glows read through saturation (saturated body, pale core, coloured rim), never dark or brown ink; smoke/steam are light grey; no halos in empty air; what the light falls on is tinted and its cavity is a darker physical ground.
- Both paths: dark build matches its baseline (light changes gated on `uLight`); render a dark plate on a light page and a light plate on its own, with and without WebGL — a `:not([data-theme="dark"])` rule can reach through the page into a dark plate. The fallback shows the same inks and ground and hands over without a dip.

## Review checklist

**Object and parts**
- [ ] At a glance it reads as one real, well-made thing you can name; what moves and what that means can be said in one sentence. Not a stack of abstract plates, not one plain slab.
- [ ] 30–60 solids for an inline figure (a hero subject can go far past that — the Raptor has about 270); every part rests on another and has a job. Sides shaded, tops lighter, bevels on main slabs, halo under base and lifted parts. Small details belong to parts: screws at plate corners, grooves, rulers, knurls, label plates.

**Lines and geometry**
- [ ] Gates above pass: `line ends: 0` on both themes in every resting pose, `audit passed`, junction close-ups shot at 4× in both themes assembled and apart and each PNG read. No leader lines, balloons, dimension arrows or floating labels; at most one engraved label.
- [ ] Painter's order right everywhere; nothing behind shows through; springs and frames split.
- [ ] Crossings on straights, well apart in depth; no line across the subject's face where it could run beside the structure; no screen double-back and no bend pinching to a V on screen.
- [ ] Every flange sits on its port (saddle pad if curved); every collar, clamp, band, bellows and valve gaps the pipe it wraps; every valve and bellows sits on a straight; every end, apart too, ends on a flange, coupling, connector or terminal dot.
- [ ] No staircase on any curved surface at 4×: no stepped blocks, scalloped terraces, pale wedge, straight-cut band end or band-joint kink; waisted bodies follow their true outline; seams meet the outline without a nick.
- [ ] No abrupt texture ends at full strength mid-surface, flat faces included: box seams wrap corners, rib rows end on seams, ticks sit on a ruler strip, hose texture follows its cross-section through every chunk joint, pipe stripes run onto end caps with no hairline at any chunk joint (a volute too).

**Tone, card, words**
- [ ] Base `lo`, structure `mid`, subject `hi`, exactly one `lit` accent. Monochrome unless colour is the subject.
- [ ] `Fig n` / title / hint / live readout in the corners, legend keys and a caption under the card.
- [ ] Every number true and from the model; readout words and numbers from the same instant (a lagging gauge reads `relief 85 bar` before the valve has cracked). Machine-displayed text fits its window at its widest string and is clipped to it.

**Motion, access, shaders**
- [ ] Eased, calm, no snapping; idle tour; pauses on interaction. Stops offscreen; still under `--reduced`; no console errors (including React key warnings). Keyboard works, focus ring shows, `aria-valuetext` reads the state in words.
- [ ] If there is a shader (`webgl.md`): contact sheet across every transition, slowed with `["slow", 0.05]` (or `--preload` with `window.__driveSpeed=0.04` for an effect that starts on load) so every crossfade frame shows — no sudden colour switch, one-frame flash, cut-out, or brightness rise in a fade-out; 2× and 4× crops where effect meets SVG with no seams, hard edges, banding, dark collars or double lines, and things on a plane registering with that plane's lines; canvas outer rows/columns alpha 0 in every phase; without WebGL the SVG alone still reads; under reduced motion one still representative frame; loop stops when idle and offscreen. Light-theme items: see the light-shader gate above.

**Composition**
- [ ] Centred, filling about 55–65% of the card, not touching the corner labels. Still readable at 390 px with no sideways scroll — part selected, during a burn, not only at rest; the longest readout must not run under the controls.

Something looks wrong? Open `faults.md` in Detail Files for the named fix.

## Detail Files

- `~/workspace/custom-skills/anatomy/references/verify-detail/drive-and-capture.md` — full `capture.mjs`/`drive.mjs` options, the complete action table, and every drive trap (slow-mode timers, tour stub, scroll/IntersectionObserver, `eval` visibility). Open with `muse.read` before any driven, slowed, hover/key/drag, or `--no-webgl` run.
- `~/workspace/custom-skills/anatomy/references/verify-detail/audit-and-lines.md` — line-end rule with fix table, audit wiring and sample Raptor output, and what every audit line means with its fix. Open with `muse.read` when `lines.mjs` or any `--audit` line is non-zero.
- `~/workspace/custom-skills/anatomy/references/verify-detail/orbit-3d.md` — orbit-audit and `turn-check` commands, time/state budgets, browser-check thresholds, orbit-sheet reading, and the 3D checklist. Open with `muse.read` for any figure with turning groups.
- `~/workspace/custom-skills/anatomy/references/verify-detail/closeups-and-light.md` — junction inventory, 4× assembled/apart procedure with the apart script, fault look-for order, and the light-theme ink-measurement hook with ramp/cross-section/stroke checks. Open with `muse.read` for the close-up pass or any light shader.
- `~/workspace/custom-skills/anatomy/references/verify-detail/faults.md` — the full common-faults table (paint order, tone bands, hose/rod/texture ends, light-theme ink faults, and the rest) with named fixes. Open with `muse.read` when something looks wrong and the fix isn't obvious.
