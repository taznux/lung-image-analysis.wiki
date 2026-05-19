# Spec: Adaptive SMSM Nodule Segmentation

## Overview
Adaptive Sphere Mesh Segmentation Model (SMSM) is an energy-based deformable model designed for high-precision lung nodule boundary refinement. It operates on upsampled sub-volumes and balances internal geometric constraints with external image-derived forces.

## Algorithmic Components

### 1. Energy Function Formulation
The total energy $f_{tot}$ is minimized to find the optimal boundary:
$$f_{tot} = E_{internal} + E_{external}$$

#### Internal Energy ($E_{internal}$)
- **Elasticity ($E_{elastic}$):** Models the boundary as a series of connected springs. Controlled by a spring constant derived from material properties (e.g., brass analogy in legacy code).
- **Bending ($E_{bend}$):** Penalizes high curvature to maintain a smooth surface.
- **Attraction ($E_{attr}$):** A global force that pulls mass points towards the centroid of the candidate region.

#### External Energy ($E_{external}$)
- **Gradient ($E_{grad}$):** Pulls the boundary towards regions of high image intensity gradients (edges).
- **Potential ($E_{pot}$):** Based on the local intensity distribution.
- **Intensity ($E_{int}$):** Direct HU value at the mass point.
- **Contrast ($E_{contra}$):** Maximizes the difference between the nodule interior and the surrounding lung parenchyma.

### 2. Execution Pipeline
1.  **Upsampling:** Sub-volume extraction around the candidate, upsampled to 0.5mm isotropic voxels.
2.  **Mesh Initialization:** Sphere or Cube ring mesh generation.
3.  **Optimization:** Iterative vertex displacement to minimize $f_{tot}$.
4.  **Post-processing:** Volume filling and edge refinement.

## Migration Requirements for `qradiomics`
- **Backend:** `SimpleITK` for image operations, `NumPy`/`SciPy` for optimization.
- **Data Model:** Integration into `qradiomics.segmentation`.
- **Performance:** Parallelize vertex displacement calculations.

---
*Extracted from legacy MATLAB implementation in `nodule_detection`.*
