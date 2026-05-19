# Spec: Segmentation Evaluation Metrics

## Overview
To validate nodule segmentation accuracy, the system uses three primary metrics comparing the algorithm's output ($V_{seg}$) with a reference ground truth ($V_{ref}$).

## 1. VOE (Volumetric Overlap Error)
Measures the relative volume of the symmetric difference between two sets.
$$VOE = 1 - \frac{|V_{seg} \cap V_{ref}|}{|V_{seg} \cup V_{ref}|}$$
- **Interpretation:** 0% is a perfect match, 100% is total mismatch.

## 2. RAVD (Relative Absolute Volume Difference)
Quantifies the difference in total volume, regardless of overlap.
$$RAVD = \frac{||V_{seg}| - |V_{ref}||}{|V_{ref}|}$$
- **Interpretation:** Indicates over-segmentation or under-segmentation.

## 3. ASSD (Average Symmetric Surface Distance)
Measures the average distance between the surface points of $V_{seg}$ and $V_{ref}$.
1.  Extract surface points $S_{seg}$ and $S_{ref}$ (using edge detection).
2.  For each point in $S_{seg}$, find the minimum distance to $S_{ref}$ ($\bar{d}(s, S_{ref})$).
3.  For each point in $S_{ref}$, find the minimum distance to $S_{seg}$ ($\bar{d}(r, S_{seg})$).
$$ASSD = \frac{\sum_{s \in S_{seg}} \bar{d}(s, S_{ref}) + \sum_{r \in S_{ref}} \bar{d}(r, S_{seg})}{|S_{seg}| + |S_{ref}|}$$
- **Implementation:** Uses `pdist2` (Euclidean distance) between surface voxel coordinates.

---
*Source: `nodule_segmentation/segmentation_evaluation/`*
