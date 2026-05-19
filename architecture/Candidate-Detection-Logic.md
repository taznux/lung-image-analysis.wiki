# Spec: Multi-threshold Nodule Candidate Detection

## Overview
This module identifies potential lung nodules by applying a wide range of HU thresholds and filtering resulting components based on 3D volumetric and 2D morphological properties.

## 1. Preprocessing
- Sub-volumes are masked using the lung segmentation result.
- Voxels outside the lung mask are set to -2000 HU to avoid false positives from the chest wall.

## 2. Multi-thresholding & ROI Labeling
The algorithm sweeps through 12 thresholds to capture nodules of varying densities (solid, sub-solid, ground-glass):
- **Thresholds ($Th_l$):** `[-900, -800, ..., 0, 100, 200]` HU.
- **Morphological Closing:** For thresholds $\ge -500$, a disk closing (radius 1) is applied to join fragmented components.
- **ROI Stacking:** Higher threshold matches are prioritized by incrementing the `roi_3d` label.

## 3. 3D Pruning (The Filtering Cascade)
For each threshold level (from highest to lowest), candidates are filtered:
- **Area Constraint:** Min area $\approx 7 \text{ mm}^2$.
- **Noise Filtering:** Bounding box dimensions must be $\ge 3 \text{ mm}$ in X/Y.
- **Compactness:** $V / (W \times H \times D)$. Large vessels ($V > 14,000 \text{ mm}^3$) with compactness $< 0.5$ are marked as vessels.
- **Elongation:** Calculated using principal axis lengths. Candidates with $\text{elongation} > 5$ are filtered as vascular structures.
- **Overlap Check:** If $>50\%$ of a candidate overlaps with already identified vessels, it is discarded.

## 4. 2D Morphological Verification
The "Maximum Area Slice" of each 3D candidate is analyzed:
- **Compactness (2D):** $4\pi \cdot \text{Area} / \text{Perimeter}^2$. Must be $> 0.2$.
- **Area Range:** Must be between $7 \text{ mm}^2$ and $700 \text{ mm}^2$.

## 5. Implementation Notes
- **Gaussian Smoothing:** Applied before thresholding to reduce noise-induced fragmentation.
- **Principal Axis:** Calculated using the covariance matrix of voxel coordinates.

---
*Source: `nodule_candidate_detection/fn_nodule_candidate_detection_multithreshold.m`*
