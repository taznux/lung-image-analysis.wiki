# Spec: Lung Segmentation & Refinement

## Overview
The lung segmentation module isolates lung parenchyma from the thoracic CT volume using an iterative thresholding approach followed by morphological refinement and a custom "critical section" removal algorithm for precise contouring.

## 1. Iterative Thresholding (Auto-Thresholding)
Instead of a fixed HU value, the algorithm calculates an optimal threshold $T_v$ for each slice:
1.  **Initial Guess:** $T_i = -500$ HU.
2.  **Iterative Update:**
    - Separate voxels into "Lung-like" ($N$) and "Body-like" ($B$) using $T_i$.
    - $N$ is constrained to $(-1000, T_i)$, $B$ is constrained to $(T_i, 1000)$.
    - Calculate means: $\mu_n = \text{mean}(N)$, $\mu_b = \text{mean}(B)$.
    - Update: $T_{next} = \frac{\mu_n + \mu_b}{2}$.
3.  **Convergence:** Stops when $|T_i - T_{next}| < 0.3$.

## 2. Lung Extraction (Region Growing)
- Labels 18-connected components in the thresholded mask.
- Identifies left and right lung candidates by checking regions crossing the center of the image.
- Selects the largest components on both sides to form the initial lung mask.

## 3. Morphological Refinement
- **Closing & Erosion:** Uses a disk structuring element (radius 2 for closing, radius 1 for erosion) to smooth boundaries and connect small gaps.
- **Hole Filling:** Applies a 2D hole-filling algorithm (`bwfill`) to each slice to ensure the lung interior is solid.

## 4. Critical Section Removal (`fn_remove_critical_section`)
A specialized algorithm to handle "critical sections" (e.g., where the lung mask might bleed into the chest wall or large vessels):
- **Boundary Analysis:** Extracts 2D boundaries for each lung region.
- **Curvature Detection:**
    - Calculates the direction change ($\Delta t$) along the boundary path.
    - Identifies "critical points" where $|arcsin(\sin(\text{diff}(t)))| > 0.5$.
- **Path Reduction:**
    - Analyzes pairs of critical points within a distance $r$.
    - Checks if the mid-point of the shortcut between two points lies outside the mask.
    - If so, "shortcuts" the path to prune protruding or incorrect mask sections.

## Python Migration Strategy
- **Thresholding:** Implement the iterative logic using `NumPy`.
- **Labeling:** Use `scipy.ndimage.label` or `skimage.measure.label`.
- **Morphology:** Use `skimage.morphology`.
- **Critical Sections:** This is the most complex part to port; implement using `skimage.measure.find_contours` and geometric logic with `NumPy`.

---
*Source: `lung_segmentation/fn_lung_segmentation.m`*
