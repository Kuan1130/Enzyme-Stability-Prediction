
# Enzyme Stability Prediction with ESM-2 & XGBoost From Kaggle

> **Predicting the thermal stability ($T_m$) of enzyme variants using Deep Learning Embeddings (ESM-2) and Biochemical Features.**

This is an approach to the **Novozymes Enzyme Stability Prediction** challenge from Kaggle. We use ESM-2 (150M parameter) language model to extract features, combined with traditional physicochemical properties, to train a XGBoost regressor, **without using the wildtype 3D structure provided by Alphafold, and still exceed most of the gold medal scores at that time**.  

## 1. Performance

| Metric | Score | Note |
| --- | --- | --- |
| **Final OOF Spearman** | 0.6523 | 5-Fold Cross Validation |
| **Mean Fold Score** | 0.6522 | Consistent performance across folds |
| **Model Size** | 150M | `esm2_t30_150M_UR50D` |
| **Feature Dim** | 668 | 640 (Embeddings) + 28 (Biochem) |

---

## 2. Methodology

### I. Feature Engineering

We uses two types of features to capture both the "syntax" and "semantics" of protein sequences:

- **A. Deep Semantic Embeddings:**
    - **Model:** facebook/esm2_t30_150M_UR50D (Transformer-based protein language model)
    - **Method:** Extracted the mean-pooled representation from the last hidden state.
    - **Dimension:** 640 dimensions per sequence.



- **B. Biochemical Properties (Biopython):**
    - Molecular Weight, Aromaticity, Instability Index.
    - Isoelectric Point (pI) & pH-pI difference.
    - GRAVY (Hydrophobicity) & Amino Acid Composition (AAC).





### II. Model 

- **Regresser:** XGBoost (GPU Accelerated).
- **Optimization for High Dimensions:**
    - colsample_bytree=0.6: Subsampling features to prevent overfitting on the 668-dimensional vector.
    - max_depth=8: Increased depth to capture non-linear interactions in the embedding space.
    - learning_rate = 0.015: Lower learning rate for stable convergence.


- **Validation:** 5-Fold Cross-Validation (Stratified by index implicitly).
- **Loss Function:** RMSE (Root Mean Squared Error).
- **Metric:** Spearman's Rank Correlation Coefficient.

---

## 3. Requirements and setup

### I. Environment

- **Python:** 3.8+
- **GPU:** NVIDIA GPU with CUDA support (Author: RTX 4060 8GB VRAM).

### II. Dependencies

```bash
pip install numpy pandas torch transformers biopython xgboost scikit-learn scipy tqdm
```

---

## 3. Code Structure

1. **Data Loading & Cleaning:**
- Fixing `train_updates_20220929.csv`
- Deal with non-standard amino acids (X, B, Z, U).


2. **Biochemical Feature Extraction:**
- Biochemical Feature Extraction


3. **ESM-2 Embedding Extraction:**
- Determining batch size
- tokenize and mean-pooling.


4. **XGBoost Training:**
- Runs 5-Fold and outputs Spearman scores.


5. **Generator:**
- Generate file



---

## Detailed Logs

```text
Feature Extraction Done
X_train shape: (31104, 668)
X_test shape: (2413, 668)

Current dimension 668
Fold 1 | Spearman: 0.6470
Fold 2 | Spearman: 0.6537
Fold 3 | Spearman: 0.6382 
Fold 4 | Spearman: 0.6663
Fold 5 | Spearman: 0.6558


Mean of fold scores: 0.6522
Final OOF Spearman: 0.6523
```

## Tips

- **XGBoost Warning:** `UserWarning` regarding "mismatched devices" (CPU input vs GPU learner), but harmless for dataset sizes under 100k, while not affecting accuracy.
- **Memory Management:** Using batch processing for Embeddings to prevent OOM errors on consumer-grade GPUs.
- **API Compatibility:** Work with the latest `scikit-learn` and `xgboost 3.x`.

---

### Note

- **Code & Optimization:** Kuan1130 (Kuok Iok Kuan), lol-James (N/A)
- **Model Backbone:** Meta AI (ESM-2)
- **Dataset:** Novozymes Enzyme Stability Prediction
- https://www.kaggle.com/competitions/novozymes-enzyme-stability-prediction