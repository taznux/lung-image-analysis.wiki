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
## 6. Radiomics Tools Ecosystem

### 6.1 `qradiomics` (Active Platform - `../qradiomics`)
The primary and most modern target for the migration. It is a full-stack Nexus-integrated project:
- **CLI (`cli/`):** Rich command set including `extract`, `analyze`, and `results`.
- **Backend (`backend/`):** Service-oriented architecture with API, background services, and pipeline generation.
- **Frontend (`frontend/`):** Web-based dashboard for result visualization.
- **Status:** This is the **Active Development** repository where MATLAB logic should be integrated as modern Python services or CLI tools.

### 6.2 `radiomics-tools` (GitHub - Legacy Skeleton)
The early foundation for the Python migration:
- **Early `qradiomics` Implementation:** Contains high-value assets like the canonical feature list and core utilities (resampling, arithmetic).
- **C++/ITK Core:** High-performance implementations for Run-Length features.
- **Role:** Source of legacy Python utilities and high-performance C++ filters to be ported to the active platform.

### 6.3 `radiomics-tools_bitbucket` (Specialized/Legacy)
...
Contains unique tools and specialized converters:
- **`VFFeatureExtraction`:** Specialized C++ module for **Functional Imaging/Ventilation** features (Vector Divergence, Critical Points).
- **Specialized DICOM Converters:** Tailored converters for HCC and NLST datasets.
- **Relationship:** Acts as a repository for specialized algorithms that may need selective migration to the core `qradiomics` package.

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
- **Foundation:** Utilize and extend the existing `qradiomics` package skeleton in `radiomics-tools`.
- **IO:** Implement the `qradiomics.io` module using `SimpleITK` and `pydicom`, replacing the current MATLAB-based IO.
- **Segmentation:** Port the `nodule_detection` advanced models (Adaptive SMSM) to `qradiomics.segmentation`.
- **Features:** Use `pyradiomics` for standard features, and port `VFFeatureExtraction` (from bitbucket) for specialized functional analysis.
- **Workflow:** Implement the main pipeline logic in `qradiomics.pipeline`, referencing the orchestration in `main.m`.

---
*Report generated by Nexus Agent via Graphify analysis.*
