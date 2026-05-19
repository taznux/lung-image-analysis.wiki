# Spec: Greedy Feature Selection

## Overview
This module implements a greedy forward feature selection strategy to identify the most predictive subset of radiomic features. It optimizes for the Area Under the ROC Curve (AUC) using a Logistic Regression base model.

## Algorithmic Logic

### 1. Preprocessing
- **Scaling:** Input data is automatically scaled using `sklearn.preprocessing.scale` to ensure feature comparability for the Logistic Regression model.

### 2. Selection Loop (Forward Greedy)
- **Initialization:** Starts with an empty set of "good features".
- **Iteration:**
    1.  Test each remaining feature by adding it to the current "good" set.
    2.  Evaluate the AUC score using cross-validated predictions (Logistic Regression).
    3.  Select the single feature that provides the maximum AUC increase.
- **Stopping Condition:** The loop continues until adding any new feature no longer improves the AUC score (or improves it less than a threshold).
- **Refinement:** The last added feature that didn't provide a net improvement is removed to finalize the set.

## Migration Path for `qradiomics`
- **Integration:** Port to `qradiomics.model` or integrate as a standard preprocessing step in `qradiomics.pipeline`.
- **Enhancement:** Consider supporting other base models (e.g., Random Forest, XGBoost) and other metrics (e.g., F1-score, C-Index for survival).

---
*Extracted from legacy Python implementation in `radiomics-tools`.*
