# NoRMCorre Modified (RZ v1)

Modified version of [NoRMCorre](https://github.com/flatironinstitute/NoRMCorre) for rigid, integer-pixel motion correction in 2-photon calcium imaging.

## Modifications from upstream

### 1. `dftregistration_min_max.m` — bugfix (line 109)
Added `1,'first'` to `find(CCabs == max(CCabs(:)))` to prevent non-scalar error when multiple pixels tie for max cross-correlation value. Without this fix, `||` operators on line 110 crash with "Operands must be convertible to logical scalar values".

### 2. `run_rigid_mc.m` — optional MaxShift and Template parameters
Added name-value pair arguments for multi-pass MC and zoom-based max shift control:

```matlab
% Default (backward compatible — same as before):
mcOut = run_rigid_mc('movie.tif');

% With auto max_shift (e.g., computed from zoom factor):
mcOut = run_rigid_mc('movie.tif', 'MaxShift', 7);

% Multi-pass: pass 2 uses template from pass 1 for better registration:
mcOut = run_rigid_mc('movie.tif', 'MaxShift', 7, 'Template', mcOut.template);
```

- `MaxShift` (default 20): max shift in pixels. Set based on physical distance and pixel size.
- `Template` (default empty): pre-computed template image. When provided, skips template estimation and registers directly against it.

## Auto max_shift from zoom factor

Pixel size can be derived from ScanImage zoom metadata:

```
pixel_size_um = 1.7778 / scanZoomFactor
```

Calibrated from: 6x = 0.2963, 4.2x = 0.4233, 1.2x = 1.4815 um/px.

Example: at 6x zoom with 10 um max shift → `round(10 / 0.2963) = 34 px`.

## Requirements
- MATLAB R2021a+
- Parallel Computing Toolbox (optional, for speed)
