# Architecture: Lung Image Analysis Framework

## Overview
The framework is a modular pipeline for pulmonary nodule detection, segmentation, and characterization. It is designed to process 3D thoracic CT volumes (DICOM/NRRD) and produce validated radiomic features.

## 🛠️ Functional Pipeline

### 1. Data Ingestion & Preprocessing
- **Source:** DICOM series or NRRD volumes.
- **Normalization:** Isotropic resampling to 1.0mm (standard) or 0.5mm (high-res for segmentation).
- **LTM Spec:** [[Lung Segmentation & Refinement|Architecture-Lung-Segmentation-Logic]]

### 2. Nodule Detection
- **Method:** Multi-threshold intensity sweeping combined with 3D volumetric filtering.
- **Goal:** High sensitivity detection of solid and sub-solid nodules while minimizing vascular false positives.
- **LTM Spec:** [[Nodule Candidate Detection|Architecture-Candidate-Detection-Logic]]

### 3. Precision Segmentation
- **Simple:** Multi-threshold region growing.
- **Advanced:** Energy-minimizing deformable meshes (Adaptive SMSM).
- **LTM Spec:** [[Adaptive SMSM Segmentation|Architecture-Adaptive-SMSM-Segmentation]]

### 4. Feature Characterization
- **Standard:** Shape, Intensity, and Texture features (PyRadiomics compatible).
- **Functional:** Ventilation analysis from deformation fields.
- **LTM Spec:** [[Functional Radiomics|Architecture-Functional-Radiomics]]

### 5. Automated ML Optimization
- **Selection:** Greedy forward selection for predictive feature subsets.
- **LTM Spec:** [[Automated Feature Selection|Architecture-Automated-Feature-Selection]]

## 🏛️ Implementation Tiers
- **Legacy Source:** MATLAB (Lung Image Analysis, Nodule Detection) & C++ (Radiomics Tools).
- **Target Platform:** [[qradiomics|../qradiomics]] (Active full-stack Python environment).

---
*Derived from Graphify architectural mapping of the legacy codebase.*
