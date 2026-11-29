# MosaicTools model files

Downloaded by MosaicTools on first use. Not needed by anyone else.

## a1/ - A1, one-slice CT anatomy model

`a1-v2.onnx` (+ `a1-v2_classes.json`): labels 68 structures on one axial CT slice as displayed.
Input [1,1,256,256] grey 0..1; output [1,69,256,256] logits (0 = background, k = the k-th class name).

Trained on:
- TotalSegmentator CT dataset v2.0.1 - Wasserthal J. et al., Radiology: Artificial Intelligence 2023.
  Zenodo 10.5281/zenodo.10047292, licensed CC BY 4.0.
- AMOS 2022 - Ji Y. et al., NeurIPS 2022. Zenodo 10.5281/zenodo.7262581, licensed CC BY 4.0.

## xr1/ - XR1, plain X-ray anatomy model

`xr1-v2.onnx` (+ `xr1-v2_classes.json`): labels 130 bones and organs on a plain film as displayed.
Input [1,1,512,512] grey 0..1; output [1,130,512,512] logits, multi-label (sigmoid), one channel per class name.

Trained on:
- Synthetic radiographs projected from the TotalSegmentator CT dataset v2.0.1 - Wasserthal J. et al.,
  Radiology: Artificial Intelligence 2023. Zenodo 10.5281/zenodo.10047292, licensed CC BY 4.0.
- FleXray real-film datasets (CC BY 4.0), the Montgomery County chest set (U.S. National Library of
  Medicine), and Roboflow Universe community sets (licenses as set by each uploader).

## xl1/ - XL1, plain X-ray landmark-point model

`xl1-v3cd_a.onnx` + `xl1-v3cd_b.onnx` (+ `xl1-v3cd_points.json`): puts named bony landmark points (joint centres, styloid
tips, malleoli, epicondyles, tuberosities, glenoid rim, finger and toe joints...) on a plain film as displayed - 211 names
over 12 views (`views` in the json). Two training runs; MosaicTools averages their heatmaps.
Input [1,1,512,512] grey 0..1; output [1,211,256,256] heatmaps, one channel per name (`names`), peak = the point.

Trained on (labels: the author's hand-placed points, points copied between films by RadiographLandmarkMatching and kept
only where the references agreed, and the datasets' own annotations where noted):
- MURA - Rajpurkar P. et al., Stanford AIMI. Stanford University School of Medicine MURA Dataset Research Use Agreement.
- RAM-H1200 (hand radiographs; its joint boxes and bone masks give the finger and carpal points) and RAM-W600 (wrist) -
  TokyoTechMagicYang on Hugging Face, licensed CC BY-NC-SA 4.0.
- FracAtlas - Abedeen I. et al., Scientific Data 2023, figshare 22363012, licensed CC BY 4.0.
- BTXRD - figshare 27865398, licensed CC BY 4.0.
- OrthoFrac-XR - figshare 32021085, licensed CC BY 4.0.
- "Ankle joints" radiographs - Mendeley Data dskmk9cb8g v2, licensed CC BY-NC 3.0.
- CGMH Knee Segmentation Database - github.com/yaufan/Knee_Segmentation_Database (MIT; image rights not stated).
- Roboflow Universe "pelvis_xray" v5 (uploader-declared Public Domain).

## ln1/ - LN1, neck lymph node level model

`ln1-r1.onnx` (+ `ln1-r1_input.json`, `ln1-r1.sha256`): labels neck lymph node levels (right/left II, III, Va, IV, Vb+Vc,
Ib) on one standard axial CT image. Input [1,3,256,256]: Hounsfield units resampled to 1 mm about the body, three 0..1
window channels (40/400, -600/1500, 400/1800); output [1,256,256] int64 class index (0 = none, k = the k-th name in
`ln1-r1_input.json`).

Trained on LNCTVSeg (Luo X. et al., figshare 10.6084/m9.figshare.26793622, CC BY 4.0) and the TotalSegmentator CT dataset
v3 (Wasserthal J. et al., CC BY 4.0) - details and changes in `ln1/ATTRIBUTION.md`.

## an1/ - An1, abdominal aorta outer-wall model

`an1-r2.onnx` (superseding `an1-r1.onnx`; `+ an1-r2_input.json`, `an1-r2.sha256`): outlines the abdominal aorta's outer
wall (lumen + thrombus + wall), the iliac arteries and the IVC / iliac veins on a 160 x 160 mm crop of one axial CT
image (1.0 mm grid), from Hounsfield units. Used to measure aortic aneurysms perpendicular to the centerline.

Trained on the TotalSegmentator CT dataset v3 (Wasserthal J. et al., CC BY 4.0) and Siriapisith et al. AAA Pre-/Post-EVAR
dataset (Figshare 10.6084/m9.figshare.19090052, CC BY 4.0) - details and changes in `an1/ATTRIBUTION.md`.

## ca1/ - Ca1, carotid 2.5-D segmentation model

`ca1-r1.onnx` (+ `ca1-r1_input.json`, `ca1-r1.sha256`): segments the common carotid artery (CCA), internal carotid
artery (ICA), and internal jugular vein (IJV) on an 80 x 80 mm unilateral axial CT crop (0.5 mm grid, +/-2 mm neighbour
context) from Hounsfield units. Used to exclude touching jugular veins and disambiguate ICA vs ECA during carotid tracing.

Trained on the TotalSegmentator CT dataset v3 (Wasserthal J. et al., CC BY 4.0) and SegRap 2023 (Luo X. et al., CC BY 4.0)
- details and changes in `ca1/ATTRIBUTION.md`.

## ct2/ - CT2, native Hounsfield-unit axial CT anatomy model

`run4-7cd4e834/`: `weights1.part`, `weights2.part`, `weights3.part` (reassembled into `ct2_argmax.onnx`, SHA-256 `7cd4e834932f94ee38e6c166cf99d1381f661bf1e45df47a5cd49e2491408c6f`), plus `ct2_classes.json` and `ct2_input.json`.

## spinesam/ - SpineSam, prompt-guided vertebral-body segmentation

`vit-t-v1/`: `vit_t_encoder.onnx`, `vit_t_decoder.onnx`, `LICENSE.txt`, `README.md`.

## automeasure2/ & automeasure1/ - Click-prompted lesion caliper models

- `automeasure2/v1/`: `am2.onnx`, `am2_info.json`
- `automeasure1/v1/`: `automeasure1.onnx`, `automeasure1_info.txt`

## spine3/ & spine2/ - Learned sagittal spine labeling & vertebral corner models

- `spine3/v1-40f2334a/`: `spinenet3.onnx`, `corners3.onnx`, `model_info.txt`, `corners3_info.txt`
- `spine2/v1-baaa597b/`: `context.onnx`, `detail.onnx`, `corners2.onnx`, `model_info.txt`, `corners2_info.txt`

## components/ - Versioned helper components

- `components/fixlayout/0.3.48-6e5179ea8179/`: `FixLayout.zip` plus the corresponding Eclipse Temurin OpenJDK 17.0.21+9 source archive (`OPENJDK_SOURCES.txt`, `.part1`, `.part2`).
- `components/speakergate/d4f527de6c27/`: `SpeakerGate.zip` (isolated ambient-voice suppression helper).
