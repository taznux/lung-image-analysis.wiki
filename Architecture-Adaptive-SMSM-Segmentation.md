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
2.  **Mesh Initialization:** Standardized sphere mesh generation (using template topology).
3.  **Optimization:** Iterative vertex displacement to minimize $f_{tot}$.
4.  **Post-processing:** Volume filling and edge refinement.

## 3. Mesh Generation & Spherical Mapping
Because the model starts from a standardized unit sphere template and only modifies vertex positions (preserving topology), it offers unique advantages:
- **Direct Mesh Export:** The output can be directly saved as standard mesh formats (STL, OBJ) for 3D visualization.
- **Spherical Mapping:** There is a 1:1 correspondence between the final deformed vertices and the original unit sphere points. This allows for:
    - **Standardized Feature Mapping:** Projecting intensity or gradient information onto a unit sphere.
    - **Spherical Harmonics:** Direct application of spherical harmonic analysis for shape characterization.

## 4. Migration & Implementation Hints (Python)
- **Mesh Logic:** Use `trimesh` or `VTK` to handle mesh data structures and vertex displacements.
- **Initialization:** Instead of `distmesh`, use `trimesh.creation.icosphere()` or similar for a uniform starting mesh.
- **Topology:** Ensure the adjacency list (connectivity) is pre-calculated and cached for energy minimization loops.

---
*Extracted from legacy MATLAB implementation in `nodule_detection`.*
