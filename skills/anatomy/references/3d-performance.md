# 3D performance and limits detail

Detail for `3d.md`. Open when measuring weight/budget, or checking known limits numbers.

## Measurement

`turn-bench` (Node CPU) and `turn-check --perf` (browser, 240 frames at 1.1°).

Cost per part kind, in prism units (one live prism ≈0.03–0.04ms/frame build machine):

| Kind | Cost | Kind | Cost |
|---|---|---|---|
| `fixed` (vertical rounds, plain balls) | 0.5 | `round` | 2.5–4 |
| `prism` | 1 | `ball` with flats | 8–10 |
| tube chunk | 2–3 | `lathe` | about 25 |

Figure weight = sum. **Small** ≤~50 (few dozen parts, mostly prisms/fixed); **dense** ≤~230. Desk fan (28 parts: 6 prisms, 7 fixed, 5 tube chunks, 8 rounds, 2 balls with flats) weighs ~65, measured 1.6–1.9ms Node/frame, 6.0ms browser task at 1440 — over small line, mostly two balls. Turning dial (88 parts, 42 rounds, one lathe) weighs ~225, 6.4–7.2ms. Ball with flats right for domed end with rim landing (see Binding part rules in `references/3d.md`) but costs ~nine prisms; plain ball/vertical round fixed picture nearly free. Times vary machine/load: compare kinds within one run, measure own figure.

| Measure | Small (≤50) | Dense (≤230) |
|---|---|---|
| Node CPU/frame | ≤2ms | ≤7ms |
| Browser task 1440 DPR2 | ≤6ms | ≤13ms (60fps) |
| Main thread 390 DPR3 4× CPU | ≤16ms | ≤33ms (30fps) |
| `data.turn` JSON |  | ≤250KB |

## Levers (in order)

1. `fixed` every vertical-axis turned part + plain sphere (automatic).
2. Planes for every set lines/text on face; upright prism tops one matrix.
3. Small parts sample device pixels: rings/caps/domes part <30px round take 12–16 samples, never large-part minimums.
4. **Framed planes + relative-pose cache** (automatic): cross-group pairs cost nothing while groups keep relative pose (pure turntable), sampled-motion pairs framed.
5. **Adaptive half rate** (figure loop): EMA `controller.set` time; >14ms render live layers alternate frames (time motion unchanged), <9ms every frame again (`stress.mjs` loop).
6. **Detail by speed** (opt-in): `controller.set(values,{detail})`, `detail = settle(1 − smoothstep(120,240,|ω|°/s), 0.25s)`: faded lines/ribs/dots scale, skipped <0.01. Outlines/tones never reduced.

Authoring inside budget: ~150–250 live parts/moving group; small details as `details` (dots/rings/bolts) not parts; static clutter static art; one live layer per independently moving region; tubes chunked 6, as few chunks bends allow. 380-part flexing hand this machine = 30fps at 1440 with half-rate, not 60fps. Measured numbers for example/stress scenes are in the skill's build notes.

## Known limits (numbers)

Canonical limits list is Known limits in `references/3d.md`; numbers behind it live here:

- Phones budget aims 30fps not 60, only figure inside budget gets there. 380-part stress scene (`examples/turning-dial/stress.mjs`) ~20fps at 1440, 13–15fps at 390 4× throttle, half-rate lever, heavily loaded machine. No canvas painter.
- Free groups pair runtime whole layer; dozens debris cost GJK while moving.
- Flat faces crossfade ±0.035 score (~8° turn).
