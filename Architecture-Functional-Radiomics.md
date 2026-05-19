# Spec: Functional Imaging (Ventilation) Analysis

## Overview
This module extracts radiomic features from lung deformation fields, primarily used for functional imaging and ventilation analysis. It quantifies how lung tissue expands and contracts during the breathing cycle.

## Core Features & ITK Filters

### 1. Jacobian Determinant
- **Filter:** `itk::DisplacementFieldJacobianDeterminantFilter`
- **Significance:** Measures local volume change. A Jacobian > 1 indicates expansion, < 1 indicates contraction.

### 2. Vector Divergence
- **Filter:** `itk::VectorDivergenceImageFilter`
- **Significance:** In the context of lung motion, divergence correlates with air inflow/outflow, providing a map of functional ventilation.

### 3. Critical Points Analysis
- **Filter:** `itk::CriticalPointsImageFilter`
- **Significance:** Identifies stagnation points or singularities in the motion field, which can indicate physiological abnormalities.

### 4. Displacement Field Inversion
- **Filter:** `itk::InverseDisplacementFieldImageFilter`
- **Significance:** Ensures consistency between inhalation-to-exhalation and exhalation-to-inhalation maps.

## Data Model Requirements
- **Inputs:** Fixed Image (Inhale), Moving Image (Exhale), and a pre-calculated Displacement Field (from DIR).
- **Outputs:** Voxel-wise maps of Jacobian, Divergence, and specific functional metrics.

## Migration Path for `qradiomics`
- **Engine:** Leverage `SimpleITK`'s Python wrappers for these ITK filters.
- **Integration:** New module `qradiomics.functional` or specialized features in `qradiomics.feature`.

---
*Extracted from legacy C++/ITK implementation in `radiomics-tools_bitbucket`.*
