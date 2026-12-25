# ES2D Turbo Designer

A single-page, fully offline designer for **Engine Simulator — ES2D Turbo Version** (v1.7.0+).
It builds files that the game picks up automatically:

| File | Drop it in | In the game |
|---|---|---|
| `<name>.layout` | `assets/layouts/` | Open the **STYLE** screen (dash button or `[Tab]`) and click its card |
| `<name>.png` (optional preview) | `assets/layouts/` next to the `.layout` | Shown as the layout's thumbnail on the STYLE screen |
| `<name>.mr` (theme) | `assets/themes/` | Pick it on the STYLE screen |

Open [`index.html`](index.html) in any modern browser (or use the GitHub Pages link
if enabled for this repo). Everything runs locally in the page — no install, no
network requests, no data leaves your machine.

## Dashboard layout designer

- The 1920 × 1080 canvas shows the game's **Default** dash preset: seven blocks
  (engine view, right gauge cluster, oscilloscope, performance cluster, load-sim
  cluster, mixer and the info panel) and every gauge inside them (tach, speed,
  ignition / firing order display, throttle, AFR, fuel, manifold, boost, air SCFM,
  volumetric efficiency, EGT, backpressure, nitrous, the six performance gauges,
  the load-sim elements and the six mixer gauges).
- **Drag** a box to move it, **drag the square handles** to resize it, **click the
  eye** in the sidebar to hide/show an element. Hold **Alt** to disable snapping;
  the **arrow keys** nudge the selection (Shift = 20 px steps).
- **Smart snap guides (v2)** — while dragging, edges and centres snap to the
  other elements' edges/centres and to the stage edges/centre (magenta guide
  lines); otherwise the 5 px grid applies.
- **Multi-select (v2)** — `Shift`+click adds/removes elements; drag or nudge
  them together.
- **Undo / redo (v2)** — `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`), also buttons.
- **Accent colours (v2)** — select an element and tick **Accent colour** to
  give it its own colour (`color <id> 0xRRGGBB` in the file; a cluster's
  accent is inherited by its gauges in the game).
- **Reset selected (v2)** — put the selected element(s) back to their default
  rect/visibility/accent.
- Moving a cluster (dashed box) carries its gauges along proportionally; any
  gauge you position yourself stays where you put it.
- **Download `*.layout`** writes a plain-text layout file:

```
# ES2D Turbo Version layout - my_layout
hide mixer_cluster
hide perf_cluster
element ignition 0.0 0.4444 0.3333 0.3333
color tach 0xFF6600
```

  - `element <id> <x> <y> <w> <h>` — rect as fractions of the window,
    origin **bottom-left** (x right, y up)
  - `hide <id>` / `show <id>`
  - `color <id> 0xRRGGBB` — accent colour for the element
  - Custom layouts build on the game's Default preset: anything you don't
    mention stays where the default dash puts it.
- **Download preview `*.png` (v2)** — renders the current layout as a 960×540
  thumbnail for the STYLE screen (drop it next to the `.layout`, same name).
- **Import .layout** loads an existing file back into the designer.

### Element ids

- Blocks: `engine_view`, `right_cluster`, `osc_cluster`, `perf_cluster`,
  `load_cluster`, `mixer_cluster`, `info_cluster`
- Right cluster: `tach`, `speed`, `ignition`, `throttle`, `afr`, `fuel`,
  `manifold`, `boost`, `air_scfm`, `vol_eff`, `egt`, `backpressure`, `nitrous`
- Performance cluster: `perf_fps`, `perf_rt_dt`, `perf_inv_speed`,
  `perf_latency`, `perf_in_buffer`, `perf_frequency`
- Load-sim cluster: `load_indicators`, `load_clutch`, `load_gear`,
  `load_dyno_speed`, `load_torque`, `load_power`
- Mixer cluster: `mixer_vol`, `mixer_conv`, `mixer_hf_gain`, `mixer_lf_noise`,
  `mixer_hf_noise`, `mixer_level`

Gauges belong to their cluster: hiding a cluster hides its gauges too, and a
gauge only shows while its cluster does (position it anywhere on screen with
`element <gauge> ...`).

## Theme generator

Pick one of the game's built-in palettes as a starting point (Default, Amateur,
Bubble Gum, Minimalistic, Night Vision, Paper), tweak the eleven colours — the
canvas previews them live — and **Download `*.mr`**. The file is a normal Engine
Simulator theme script (`public node use_<name>_theme` + `set_application_settings`),
identical in shape to the stock `assets/themes/*.mr` files. The game derives the
theme name shown on screen from the file name: `my_theme.mr` → "My Theme".

## Sample layouts shipped with the game

The game repo includes two example layouts you can load with **Import .layout**
and use as a starting point: `race_dash.layout` and `clean_dash.layout`.

## Notes / limits

- The designer's canvas is a schematic: it previews element positions and
  colours, not the live gauges.
- Oscilloscope internals (individual scope graphs) and the engine view's contents
  are not individually addressable — each is a single block.
- Renaming a layout/theme file changes its in-game display name; the game saves
  your current theme/layout by name in `settings.cfg`.
