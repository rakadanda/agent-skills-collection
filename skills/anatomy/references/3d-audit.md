# 3D orbit audit and browser checks

Detail for `3d.md`. Open when running/fixing audits, or checking fidelity/order/pops in browser.

## Orbit audit

`node build.mjs --audit` runs kit audit, then `TA.orbitOrExit(T,R,P,options)`, prints one line per check, ends `turn audit passed` or `turn audit failed: n problems` (exit 1). Only full run ends `turn audit passed`: `only` run ends `turn audit partial: no problems in what ran (n lines skipped by only)`, quick ends `turn audit quick: no problems in what ran (quick run, undersampled: the full run is the proof)`.

Options: `sweep:{at(x),from,to,frame}` (turn), `clips:[{name,at(t),from,to,frame}]` (gestures, break-apart: every frame 60fps), `poses` (extra states), `crowd:[[route,part]…]` (exempt from `crowding` after looking), `cover`, `fittings:[[route,from,to]]` (inside fitting, exempt `endon`), `quick` (≈10× fewer states), `only:["order","rigid","swept","posed","routes","coverage","continuity","depth"]` (unknown throws), `log`. Example takes `--quick`, `--only=a,b`, `--verbose`. `only` maps: `order`→`unseparated,cycles,forced,swaps`; `routes`→`folds,self,crowding,endon`; `depth`→`depth,layers`; others own line. `separation` always runs. Line not run prints `skipped`.

### Time and iteration

Orbit audit slow, time grows parts×states. Measured 28-part desk fan (one turn, one hinge, one clip): `--quick` 85s, full 17min. Example scene several minutes; budget ~30–40s/part full. Past 10-min shell timeout, so:

1. Iterate `--quick --only=…` on lines fixing.
2. `--quick` alone before final. Undersamples: checked 100 halving candidates vs 800 full, missed 20 `continuity` failures full found.
3. Final full run background (`node build.mjs --audit > audit.txt 2>&1 &`), read when ends. Only that `turn audit passed` counts.

### Lines: fails on / fix

| Line | Fails on | Fix |
|---|---|---|
| `separation` | Same-group pair no plane (margin < −0.08) | Split, flat, or flush contact |
| `unseparated` | Cross-group pair interpenetrating while hulls overlap; framed plane state breaks | Fix contact/motion; add motion to `poses()` |
| `cycles` | Cycle among overlapping parts in some state; prints parts, state range, split plane (cycle edge largest margin) | `T.split` part on that plane |
| `forced` | Runtime forced a pick | As cycles |
| `swaps` | Two overlapping parts swap while overlapping >0.25px² (0.5px² flush pair margin <0.05: at contact-plane edge-on true overlap is line, drawn curves leave ~0.1px sliver) | Look first: `drive.mjs page.html '[["orbit","swap.png",θ−0.3,θ+0.2,0.1,null,6,[x,y,w,h]]]'` (θ from line; region round pair CSS px plate, scale 6). Appears/vanishes one step = drawing bug. Engines before 2026-10-06 drew round with one `"dome"` end shorter than radius with wedge behind flat end vanishing edge-on: copy current `turn.mjs`. Clean swap sane order both sides (`__isoTurn.order`) = wrong plane: report pair+θ |
| `layers` | Static item wrong side of live part (ray-cast) | Move/split (`references/3d-layers-shaders.md`) |
| `rigid` | Kit clearances, terminals, supports, solid clearances at rest | Kit audit. `support loose` every part hinged group: nothing touches parent (knuckle disc, `references/3d.md` Binding part rules). `terminal … from X`: route starts at port face not mount (`T.tube`, `references/3d-api.md`). `clearance … × stand.bench`: bench cable without `touch` |
| `swept` | Static shape inside turn swept envelope | Move out of cylinder |
| `posed` | Shapes different groups (moving live×static) pass through each other any sampled state | Motion/geometry |
| `folds`,`self`,`endon` | Live routes every angle/posed state | `references/3d.md` Binding part rules: bend radius with pitch range |
| `crowding` | Live route end/bend lands on outline slender solid (rod/post/stem) some angle | Line parallel turning rod crosses outline some angle whatever offset — can't design out. Look angles named (`["turn",θ]`, 4× shot); if reads two separate parts list pair `crowd:[["cable.a","yaw.stem"]]`, or route inside rod. Non-parallel: approach across rod |
| `coverage` | Part recorded shape <60% drawing | Record true shape |
| `depth` | Ray-cast oracle disagrees engine order | Report |
| `continuity` | Per 0.05°: tone step >1/16 band, birth >2px², dot α step >0.01, faded α step >1/32+0.005, outline motion >1.5·ω·Δθ+0.05px; halving test | Detail stops: fade it. Outline/face boundary jumps one step: find angle orbit sheet 0.1°; plain kit primitive = engine bug report part+θ. `--quick` undersamples: only full counts |

### Halving test

Re-emits each candidate step at ½,¼,⅛ with exact coords, rasterises 4× (jittered samples 8 sub-scanlines), measures pixels changing owner weighted tone. Smooth halves with step; jump doesn't. Discontinuity when stays >60% each halving and still ≥2 tone·px² at ⅛, at 4× and again 16×: fail 4× only if also fail 16×. On rounded paths every long edge floor ~length×0.01px never shrinks — flagged large flat faces before exact-coords switch. Every line has planted fault (`3d/engine/plants.mjs` build session: sunk pad, pinwheel three tilted sticks, vertical-plane fibre bend, tube at 30°, stopped rib row).

## Browser checks

```sh
node examples/turning-dial/build.mjs --light --verify           # writes turning-dial-verify-light.html
node scripts/turn-check.mjs examples/turning-dial/build.mjs --fidelity
node scripts/turn-check.mjs page-verify.html --order --step 1
node scripts/turn-check.mjs page-verify.html --order --states clip.json
node scripts/turn-check.mjs page.html --pops --no-webgl --step 1 --out shots/pops
node scripts/turn-check.mjs page.html --lines                    # and the dark page
node scripts/turn-check.mjs page.html --perf --width 1440
node scripts/turn-check.mjs page.html --perf --width 390 --throttle 4
node scripts/turn-bench.mjs examples/turning-dial/build.mjs
node scripts/drive.mjs page.html '[["turn",37],["shot","a.png"],["orbit","orbit.png",0,345,15]]'
```

- `--fidelity` (Node): prisms vs `k.extrude`/`G.prismOf` (outline/top/faces ≤0.06px), rounds/lathes vs `G.lathe(…,smooth)` (outline ≤0.05px vs kit 10×, bands ≤0.5px; vs kit own paths rounds 0.1px so 0.08–0.13px expected not judged), tubes vs `tubePieces` (0.05px), at P′(θ). Control: prism 2° off must fail.
- `--order`: recorded shapes WebGL z-buffer vs DOM painter fills 2×; live pair 4+ interior px fails. Control: each live layer reversed ≥1000px. Static×live listed (static shapes often stand-ins e.g. slab for plate with window). `--part name` footprint both. `--step` sweeps **first turn group only**, others rest: hinge/slide/clip needs `--states`.
- `--pops`: first diff (θ→θ+0.02°, two erosions), second diff (0.1°, |2b−a−c|>56, or >6 flat px, one erosion; core 6px fails). Control: largest part hidden one frame. `--out dir` saves first core frames. With `--states`, consecutive = neighbouring frames, only first diff runs, list must be **one continuous path ~0.02° steps**: 529 unrelated yaw×tilt poses → 404 false; tilt sweep 1201 @0.02° → 0.
- `--states file.json`: list value objects. Write from build module exporting `follow`+clips:
  ```js
  import { writeFileSync } from "node:fs";
  import { follow, nodAt } from "./build.mjs";
  const at = (t) => follow({ yaw: 20 + 30*t, tilt: nodAt(t) });
  writeFileSync("clip.json", JSON.stringify(Array.from({length:241},(_,i)=>at(i/60))));
  writeFileSync("tilt-path.json", JSON.stringify(Array.from({length:1201},(_,i)=>follow({yaw:30, tilt:-12+i*0.02}))));
  ```
  `clip.json` (60fps clip frames) for `--order`; `tilt-path.json` (one hinge 0.02°) for `--pops`. Run `--pops` one path per hinge, turn angle where hinge parts overlap most.
