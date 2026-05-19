# Architecture Specifications

This section contains detailed technical specifications for core algorithms and architectural components extracted from legacy implementations. These documents serve as the blueprint for enhancement and migration to the modern `qradiomics` platform.

## Core Pipelines
- [System Overview](System-Overview.md) - Global architecture.
- [Lung Segmentation & Refinement](Lung-Segmentation-Logic.md) - Iterative thresholding & contour correction.
- [Nodule Candidate Detection](Candidate-Detection-Logic.md) - Multi-thresholding cascade.

## Advanced Modules
- [Adaptive SMSM Segmentation](Adaptive-SMSM-Segmentation.md) - Energy-based boundary refinement.
- [Functional Radiomics](Functional-Radiomics.md) - Ventilation analysis.

## Machine Learning & Evaluation
- [Automated Feature Selection](Automated-Feature-Selection.md) - Greedy AUC optimization.
- [Geometric Shape Features](Shape-Feature-Extraction.md) - 2D descriptors.
- [Segmentation Evaluation Metrics](Evaluation-Metrics.md) - VOE, RAVD, ASSD.
