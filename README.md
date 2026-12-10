# InSAR Unwrapping Error Detection Using Triplet-Loop Closure

## Overview

Phase-unwrapping errors can significantly affect the interpretation of InSAR-derived surface deformation, particularly over rapidly deforming landforms such as rock glaciers.

This repository provides a workflow for detecting and mapping phase-unwrapping errors using triplet-loop closure analysis, following the methodology described in Li et al. (2026). The workflow includes:
- Reprojection of landform polygons to the local InSAR coordinate reference system.
- Interferogram clipping and quality control.
- Atmospheric correction and rereferencing using stable, high-coherence pixels.
- Triplet-loop closure analysis.
- Generation of a spatial map showing the occurrence frequency of potential unwrapping errors.

The workflow was developed for rock-glacier applications but can be readily adapted to other deforming landforms and geophysical targets.

---

## Workflow

```text
01_preprocessing.ipynb
    ↓
02_triplet_loop_analysis.ipynb
    ↓
03_unw_error_frequency.ipynb
```

### 01_preprocessing.ipynb

- Reproject the landform polygon.
- Create a clipping rectangle.
- Clip interferograms to the area of interest.
- Perform quality control.
- Rereference interferograms and reduce atmospheric artefacts.

### 02_triplet_loop_analysis.ipynb

- Build valid triplet loops from rereferenced interferograms.
- Compute triplet-loop closure rasters.
- Generate figures for visual inspection.
- Save closure rasters for further analysis.

### 03_unw_error_frequency.ipynb

- Identify pixels with significant closure values.
- Compute the frequency of potential unwrapping errors.
- Generate spatial occurrence maps.
- Clip outputs to the landform boundary.

---

## Input Data

The workflow assumes the following inputs:

- A landform polygon stored as a GeoPackage (`.gpkg`).
- Sentinel-1 interferograms of the shortest and the second shortest temporal baselines (e.g., 6- and 12-day baselines in Europe; 12- and 24-day baselines in other regions) with a directory structure as downloaded from ASF Hyp3 Vertex.
  - Exemplar directory structure of InSAR data:
    ```text
    insar_folder
    ├── S1_228536_IW1_20250524_20250617_VV_INT20_1487
    │   ├── S1_228536_IW1_20250524_20250617_VV_INT20_1487_unw_phase.tif
    │   ├── S1_228536_IW1_20250524_20250617_VV_INT20_1487_corr.tif
    │   ├── S1_228536_IW1_20250524_20250617_VV_INT20_1487_dem.tif
    │   └── ...
    ├── S1_228536_IW1_20250605_20250617_VV_INT20_D5C9
    │   ├── S1_228536_IW1_20250605_20250617_VV_INT20_D5C9_unw_phase.tif
    │   ├── S1_228536_IW1_20250605_20250617_VV_INT20_D5C9_corr.tif
    │   ├──S1_228536_IW1_20250605_20250617_VV_INT20_D5C9_dem.tif
    │   └── ...
    └── ...
    ```

---

## Outputs

### Triplet Closure Raster
```text
*_triplet_closure.tif
```

Stores closure phase for each valid triplet loop.

### Triplet Closure Figure
```text
*_triplet.png
```

Four-panel visualization containing:
- Short-span interferogram A
- Short-span interferogram B
- Long-span interferogram C
- Triplet-loop closure

![Triplet closure example](figures/triplet_loop_example.png)
Figure 1. A triplet closure figure of the Grosses Gufer rock glacier.

### Unwrapping Error Occurrence Map
```text
*_unw_error_frequency.tif
```

Pixel-wise occurrence frequency of potential unwrapping errors.

Values range between:

- 0 = no detected unwrapping errors
- 1 = unwrapping errors detected in all available triplet loops
  
![Unwrapping error occurrence](figures/unw_error_frequency.jpg)

Figure 2. Spatial frequency of potential unwrapping errors for the Grosses Gufer rock glacier during summer 2020.

---

## References

Li, M., Liu, L., Fan, C., Delaloye, R., Sun, Z., & Rouyet, L. (2026). Correcting Unwrapping Errors Toward Reliable Rock Glacier Velocity From InSAR Time Series. Geophysical Research Letters, 53(20), Article e2026GL124711. https://doi.org/10.1029/2026GL124711

Sun, Z., Liu, L., Fan, C., Hu, Y., Baldacchino, F., Bhattacharya, A., et al. (2025). Unveiling large‐scale velocity characteristics of rock glaciers in the Tibet‐Pamir‐Karakoram region using InSAR. International Journal of Applied Earth Observation and Geoinformation, 142, 104733. https://doi.org/10.1016/j.jag.2025.104733

---
