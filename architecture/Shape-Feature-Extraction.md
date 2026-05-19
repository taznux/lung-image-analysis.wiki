# Spec: Geometric Shape Features

## Overview
Calculates granular 2D shape features for characterized nodules, focusing on standardized geometric descriptors.

## 1. Upsampling for Precision
- Input 2D slice ($T$) is upsampled by a factor of 2 using bilinear interpolation to improve boundary resolution.
- A 2-pixel zero-padding is added around the resized image.

## 2. Boundary Extraction
- Boundary ($B$) is extracted by subtracting the original mask from its dilated version (disk radius 1).
- $B = \text{dilate}(I) - I$.

## 3. Feature Calculations

| Feature | Formula / Method |
|---------|------------------|
| **Area** | $\sum(I) / 4 \times \text{pixel\_size}^2$ (scaled by upsampling factor) |
| **Perimeter** | $\sum(B) / 2 \times \text{pixel\_size}$ |
| **Radius ($r$)** | Mean Euclidean distance from all boundary points to the mask centroid. |
| **Compactness** | $4\pi \cdot \text{Area} / \text{Perimeter}^2$ |
| **Radius Variation** | Variance of normalized distances ($dist / r$). |

## 4. Radial Distance Histogram (`hist_n`)
- Normalizes all boundary-to-centroid distances by the mean radius ($r$).
- Clips distances to range `[0.5, 1.5]`.
- Bins the distances into 11 bins (step 0.1) to create a "shape signature".

---
*Source: `feature_extraction/fn_shape_feature.m`*
