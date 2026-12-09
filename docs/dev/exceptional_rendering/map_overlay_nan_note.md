# Parameter-map overlays depend on NaN rendering

**Status:** Active
**Last updated:** 2026-12-04
**Scope:** what pirana's parameter-map overlay (pirana-gui
`docs/gui/dev/parameter_map_layer_plan.md`) needs from this fork's exceptional-value rendering,
and what is left. The rendering plan itself is `exceptional_colors_roadmap.md`.

## Context

Pirana's model explorers will show a fitted parameter map (Ktrans, ve, ...) as a translucent
image layer over the anatomy in the ImageScroller. A map has values only on the fitted voxels.
Napari has no per-voxel mask on an image layer, so everything else is NaN, and the overlay is
usable only if NaN draws as the colormap's `nan_color`, which napari and `cmap` colormaps default
to fully transparent.

## Current state

- **Fork lanes work.** `integration` classifies NaN in the image shader with the two-uniform test
  (91137b02b, `_vispy/visuals/image.py`). Checked 2026-12-04 on Apple Silicon (GL 2.1 Metal),
  through pirana-gui's `dev-local` environment: a NaN-filled `float32` image with `viridis`,
  `blending="translucent"`, over a white `gray` image, screenshots white outside the map and
  `[33, 144, 140]` (viridis at 0.5) inside. An in-place edit of the same array followed by
  `layer.refresh()` redraws (`[253, 231, 37]` at 1.0).
- **Stock napari is broken on Apple Silicon**: NaN renders as the bottom of the ramp, so the
  whole crop outside the fit becomes a solid patch. Fixed upstream by vispy #2796 plus the
  napari minimum-vispy bump (roadmap step U6).

## Work items

| Item | Change | Priority |
|---|---|---|
| M1 | Regression test for the overlay case: a translucent NaN image composited over another image layer, asserting the lower layer shows through. The existing `test_image_exceptional_values.py` checks NaN colour on a single layer, not compositing. | Do before relying on it |
| M2 | Run M1 on the GL probe's pending machines (Intel Mac, other Apple Silicon generations) when they are available | When convenient |
| M3 | Keep the shader classification through upstream merges until U6 lands; when it does, check that the fork's override and vispy's fix do not both apply | At each upstream merge |
| M4 | A real mask on image layers (a boolean companion array rendered as transparent, independent of NaN), so a genuine NaN result can be told apart from "not fitted". The roadmap's Stage 3 defers masks; pirana does not need this yet. | Deferred |

## Notes

- `nan_color` must stay transparent for map overlays. A colormap with an opaque `bad`/`nan`
  colour (a user's custom one, or any catalog entry that defines one) would paint the whole crop;
  pirana should force a transparent `nan_color` on map layers.
- Infinities are irrelevant here: fit values are finite or NaN.
