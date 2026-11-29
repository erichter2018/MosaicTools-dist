# Embedded MobileSAM ONNX assets

These encoder and decoder files are the MobileSAM ONNX export distributed by
[`Kazuhito00/MobileSAM-ONNX-Sample`](https://github.com/Kazuhito00/MobileSAM-ONNX-Sample),
derived from the official [`ChaoningZhang/MobileSAM`](https://github.com/ChaoningZhang/MobileSAM)
project. Both projects distribute the work under the Apache License 2.0; the complete license is in
`LICENSE.txt` and is embedded in the shipped executable with the models.

The application uses the models only after its deterministic spine localizer has finished. A positive
prompt at an already selected vertebral center and negative prompts between adjacent levels produce a
candidate body mask. The mask becomes display geometry only when an adjacent, disjoint, physically
plausible vertebral mask corroborates it. Four independent grayscale transitions near that accepted mask
refine its superior/inferior endplates and anterior/posterior walls for display. The separately gated,
experimental wall-center path can recenter a production no-click proposal before the shared refinement
pass only when explicitly enabled. Neither path can change level naming or claim ordered-cortical/
validated compression-measurement provenance.

Validated asset hashes:

- `vit_t_encoder.onnx`: `c51e08124f9ec76a6033251b627dfc930d66016ec5d80a30e2e8015ac3dc517c`
- `vit_t_decoder.onnx`: `2542b80880d35c8ed7ea104873b5df0ba15499c325f135eb52d616182039baf8`

`SPINE_SAM_GEOMETRY=0` disables the feature. The region-specific variables documented in
`SpineSamBodySegmentation.cs` can independently disable an accepted modality/region path by setting
that variable to `0`. `SPINE_SAM_RECENTER_STRONG_OFFCENTER=0` disables the ratified 0.20–0.30-pitch
mask-center fallback. Fitted observed-wall display frames are enabled by default on Windows after the
full-corpus visual and zero-overlap audit; `SPINE_SAM_OBSERVED_WALL_GEOMETRY=0` disables only that
refinement. Observed-wall recentering remains experimental and defaults off on every platform;
`SPINE_SAM_OBSERVED_WALL_RECENTER=1` explicitly tests it against production raw placement.
Per-level wall-fit decline logging is also off by default and can be enabled for development with
`SPINE_SAM_OBSERVED_WALL_DIAGNOSTICS=1`.
