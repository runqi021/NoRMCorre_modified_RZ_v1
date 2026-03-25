# NoRMCorre Modified (RZ v1)

Modified version of [NoRMCorre](https://github.com/flatironinstitute/NoRMCorre) for motion correction in 2-photon calcium imaging. Includes rigid and piecewise-rigid (non-rigid) MC wrappers with QC output, plus two complete pipeline scripts (MC → Cellpose segmentation → dF/F).

## Two Workflow Options

### Option A: Rigid Only (`single_MC_SAM_260324.m`)

Two-pass rigid integer-pixel MC. Fast, good for most data.

```
raw TIFF
  │
  ▼
PREPROC (deinterleave, trim, cast to uint16)
  │  → *_preproc.tif
  ▼
RIGID PASS 1 (run_rigid_mc)
  │  full max_shift, toss first 30 frames, builds template
  │  → *_MC.tif, *_MC_QC.png, *_MC_shifts.png, *_MC_output.mat
  ▼
RIGID PASS 2 (run_rigid_mc)
  │  1/4 max_shift, uses template from pass 1
  │  → *_MC_MC.tif, QC plots, metrics
  ▼
cpSAM (Cellpose segmentation)
  │  → *_cpSAM_output.mat
  ▼
dF/F + stackDFF plot
  │  → *_dFF.mat, *_stackDFF.png
```

### Option B: Rigid + SPNR (`single_MC_SAM_SPNR_260325.m`)

Pass 1 rigid (fast template), pass 2 piecewise-rigid non-rigid. Better for data with spatially non-uniform motion (e.g., breathing artifacts).

```
raw TIFF
  │
  ▼
PREPROC (deinterleave, trim, cast to uint16)
  │  → *_preproc.tif
  ▼
RIGID PASS 1 (run_rigid_mc)
  │  full max_shift, toss first 30 frames, builds template
  │  → *_MC.tif, *_MC_QC.png, *_MC_shifts.png, *_MC_output.mat
  ▼
SPNR PASS 2 (run_spnr_mc)
  │  1/2 max_shift, piecewise-rigid patches, uses rigid template
  │  → *_MC_SPNR.tif, *_SPNR_QC.png, *_SPNR_output.mat
  ▼
cpSAM (Cellpose segmentation)
  │  → *_cpSAM_output.mat
  ▼
dF/F + stackDFF plot
  │  → *_dFF.mat, *_stackDFF.png
```

## MC Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `MaxShiftUm` | 10 | Max shift in microns (auto-converted to pixels from zoom) |
| `PixelSizeBase` | 1.7778 | um/px at 1x zoom (`pixel_size = 1.7778 / zoomFactor`) |
| `MCinitBatch` | 500 | Frames for initial template estimation |
| `MCbinWidth` | 50 | Frames per batch (~1.7s at 30fps, tuned for breathing motion) |
| `MCTossFrames` | 30 | Toss first N frames before MC (shutter/PMT artifacts) |

### SPNR-only parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `PatchSizeUm` | 128 | Patch size in microns (auto-converted to pixels from zoom) |
| `MaxDev` | [5 5] | Max shift deviation between adjacent patches (pixels) |
| `UsFac` | 1 | Subpixel upsampling (1=integer, 4=quarter-pixel) |

## Auto max_shift from zoom factor

Pixel size is derived from ScanImage zoom metadata:

```
pixel_size_um = 1.7778 / scanZoomFactor
```

Calibrated from: 6x = 0.2963, 4.2x = 0.4233, 1.2x = 1.4815 um/px.

Example: at 6x zoom with 10 um max shift → `round(10 / 0.2963) = 34 px`.

## Modifications from upstream NoRMCorre

### `dftregistration_min_max.m` — bugfix
Added `1,'first'` to `find(CCabs == max(CCabs(:)))` to prevent non-scalar error when multiple pixels tie for max cross-correlation.

### `run_rigid_mc.m` — NEW
Rigid MC wrapper with:
- Name-value params: MaxShift, Template, InitBatch, BinWidth, TossFrames
- QC figure output (mean image comparison, correlation coefficients, shift traces)
- Save-first design: TIFF and .mat saved before QC figures (try-catch on figures)

### `run_spnr_mc.m` — NEW
Non-rigid (piecewise-rigid) MC wrapper with:
- Name-value params: MaxShift, PatchSize, Overlap, MaxDev, UsFac, Template, InitBatch, BinWidth, TossFrames
- Overlapping patches with smooth interpolation at boundaries
- Same save-first + try-catch design as rigid

### `single_MC_SAM_260324.m` — NEW
Complete pipeline script: preproc → 2-pass rigid MC → cpSAM → dFF. Auto zoom detection from ScanImage metadata.

### `single_MC_SAM_SPNR_260325.m` — NEW
Complete pipeline script: preproc → rigid pass 1 → SPNR pass 2 → cpSAM → dFF. Auto zoom and patch size from metadata.

## Requirements
- MATLAB R2021a+ with Image Processing Toolbox
- Parallel Computing Toolbox (optional, for speed)
- Python conda environment with Cellpose + OASIS (for cpSAM and dFF steps)
