# MATLAB Codebase Analysis Report (May 2026)

## Executive Summary
This report summarizes the architectural analysis of the MATLAB-based lung image analysis framework. The codebase is structured into functional modules for data IO, segmentation, candidate detection, and feature extraction. This analysis serves as the foundation for migrating these capabilities to the Python-based `qradiomics` framework.

## Core Architectural Modules

### 1. Main Workflow & Control (`main.m`)
The central entry point that orchestrates the entire pipeline:
- **Scan Discovery:** `fn_scan_pid`
- **Data Loading:** `fn_dicom_read`, `fn_check_load_data`
- **Preprocessing:** `fn_interpol3d` (3D Interpolation)
- **Segmentation:** `fn_lung_segmentation`
- **Detection:** `fn_nodule_candidate_detection_multithreshold`
- **Feature Extraction:** `fn_feature_extraction`
- **Evaluation:** `fn_evaluation`

### 2. Image IO (`io/`, `util/interpolation/`)
Handles medical imaging formats:
- **DICOM:** `fn_dicom_read`
- **NRRD:** `fn_nrrdread`, `fn_nrrdwrite`
- **Interpolation:** `fn_interpol3d` (Crucial for voxel size standardization)

### 3. Lung Segmentation (`lung_segmentation/`)
Isolates lung tissue from the CT volume:
- `fn_lung_segmentation`: Primary logic.
- `fn_remove_critical_section`: Post-processing to refine the lung mask.

### 4. Nodule Candidate Detection (`nodule_candidate_detection/`)
Identifies potential nodules:
- `fn_nodule_candidate_detection_multithreshold`: Uses multiple intensity thresholds to find candidates.
- Helper functions: `fn_principal_axis_length`, `fn_select_max_area_slice`, `fn_shape_feature`.

### 5. Nodule Segmentation & Evaluation (`nodule_segmentation/`)
Refines nodule boundaries and calculates metrics:
- `fn_nodule_segmentation_multitreshold`: Basic multi-threshold segmentation logic.
- **Evaluation Metrics:** ASSD, VOE, RAVD, Nodule Edge detection.

### 5a. Advanced Nodule Segmentation (from `@../nodule_detection`)
The alternative version provides a sophisticated `fn_model_select` mechanism for high-precision boundary refinement:
- **Type 1 & 2 (Deformable Models):** Uses Sphere/Cube ring initialization followed by a deformable model adaptation.
- **Type 3 & 4 (SMSM):** Sphere Mesh Segmentation Model (SMSM) with Sphere/Cube ring initialization.
- **Type 5 (Adaptive SMSM):** Triangle mesh sphere model with proposed adaptive SMSM adaptation (most advanced).
- **Process:** These models operate on upsampled (0.5mm) sub-volumes around detected candidates for finer detail.
## 6. Radiomics Tools Ecosystem (Tiered Architecture)

### 6.1 `qradiomics` (Primary Platform - `../qradiomics`)
The central, Nexus-integrated development environment:
- **Core Components:** Backend (API), Frontend (Dashboard), and CLI.
- **Role:** The **incubation area** for new features. MATLAB logic should first be ported here for validation within the full-stack context.

### 6.2 `qradiomics-dev` (Infrastructure & Staging - `../qradiomics-dev`)
The infrastructure-focused staging area:
- **Capabilities:** Docker/Containerization, Prefect orchestration, and automated pipeline generation.
- **Role:** Used for **scaling and production testing** of validated features before public release.

### 6.3 `qradiomics-public` (Public Core Library - `../qradiomics-public`)
The distribution-ready version of the core radiomics logic:
- **Capabilities:** Clean, documented implementations of the `qradiomics` core package.
- **Role:** The **final destination** for stabilized algorithms. Once a feature (e.g., Adaptive SMSM) is verified in the Dev tier, it is promoted here for public use.

### 6.4 Legacy & Specialized Repositories
- **`radiomics-tools` (GitHub):** Source of early Python utilities and high-performance C++ filters (Run-Length).
- **`radiomics-tools_bitbucket`:** Specialized C++ modules for functional imaging (Ventilation) and unique dataset converters.

## 7. Knowledge Graph Summary
- **Nodes:** 73
- **Edges:** 28
- **Communities:** 7 core functional clusters identified.
- **Key Bridge Node:** `main.m` (highest betweenness centrality).

## Version Comparison: `lung-image-analysis` vs `nodule_detection`

| Feature | `lung-image-analysis` | `nodule_detection` |
|---------|-----------------------|--------------------|
| **Thresholding** | Lung: >-900 HU | Lung: >-700 HU |
| **Peak Detection** | `imgaussfilt3` (Native) | `imgaussian` (Custom) |
| **Segmentation** | Multi-threshold (Simple) | Adaptive SMSM / Deformable (Advanced) |
| **Architecture** | NRRD-focused IO | DICOM-centric workflow |

## Migration Strategy for `qradiomics` (Python)
- **Phase 1 (Porting):** Port core MATLAB logic to `../qradiomics` (Primary Platform). Implement as Python services (Backend) or atomic commands (CLI).
- **Phase 2 (Validation):** Test and refine algorithms using the full-stack dashboard and Nexus orchestration.
- **Phase 3 (Scaling):** Containerize and orchestrate via `qradiomics-dev` using Prefect for large-scale dataset validation.
- **Phase 4 (Promotion):** Push stabilized, high-performance implementations to `qradiomics-public`.

---
*Report generated by Nexus Agent via Graphify analysis.*
