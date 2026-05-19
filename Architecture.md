# Architecture Specifications

This section contains detailed technical specifications for core algorithms and architectural components extracted from legacy implementations. These documents serve as the blueprint for enhancement and migration to the modern `qradiomics` platform.

## Specs List
- [[System Overview|Architecture-System-Overview]] - Global architecture.
- [[Adaptive SMSM Segmentation|Architecture-Adaptive-SMSM-Segmentation]] - Energy-based boundary refinement.
- [[Lung Segmentation & Refinement|Architecture-Lung-Segmentation-Logic]] - Iterative thresholding & contour correction.
- [[Nodule Candidate Detection|Architecture-Candidate-Detection-Logic]] - Multi-thresholding cascade.
- [[Functional Radiomics|Architecture-Functional-Radiomics]] - Ventilation analysis.
- [[Automated Feature Selection|Architecture-Automated-Feature-Selection]] - Greedy AUC optimization.
- [[Geometric Shape Features|Architecture-Shape-Feature-Extraction]] - 2D descriptors.
- [[Segmentation Evaluation Metrics|Architecture-Evaluation-Metrics]] - VOE, RAVD, ASSD.
