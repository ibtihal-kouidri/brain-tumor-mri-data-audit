# Brain Tumor MRI: Data Audit and Leakage Impact

> **Note:** This is a **student project** for educational purposes only. It is **not** a medical tool and must not be used for clinical diagnosis.

## Project Goal
This project audits the Brain Tumor MRI dataset for duplicate images, near-duplicates, and train/test data leakage, then measures how that leakage impacts the reported accuracy of a ResNet18 classifier before and after cleaning.

## Dataset & Credit
- **Dataset:** [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) by `masoudnickparvar` on Kaggle
- **License:** CC BY 4.0
- *Note: No MRI image files are stored in this repository.*

## Method
1. **Feature Extraction & Statistics:** Extracted image features and inspected dataset distributions.
2. **Exploratory Analysis:** Applied PCA and clustering to explore image similarity and structure.
3. **Duplicate & Leakage Detection:** Identified exact/near-duplicates across splits (`7,200` original images → `5,635` after cleaning).
4. **Model Comparison (ResNet18):** Trained and evaluated ResNet18 on both the original dataset and the cleaned dataset (without class weights) to compare performance.

## Results Summary (Colab Run)

| Experiment | Overall Accuracy | Leaked Subset (351 near-copies in train) | Remaining Test Set |
| :--- | :---: | :---: | :---: |
| **Original Data (ResNet18)** | 94.96% | 100.00% | 93.25% |
| **Cleaned Data (no class weights)** | 91.64% | — | 92.29% |

**Key Takeaway:** Cleaning the dataset did **not** improve accuracy—it exposed an inflated score caused by 351 test images having near-copies in the training set.

## Limitations
- Evaluated as a **student research/learning project**, not validated on independent hospital data or reviewed by clinicians.
- Results above are from the Google Colab run (to be cross-checked against the Kaggle run).
- Cleaned-data experiment shown here was run without class weights.

## How to Run
1. Open the full notebook directly on Kaggle:  
   **[Kaggle Notebook: Brain Tumor MRI Data Audit and Leakage Impact](https://www.kaggle.com/code/ibtihalkouidri/brain-tumor-mri-data-audit-and-leakage-impact)**
2. Or download `brain_mri_data_audit.ipynb` from this repository, open it in Google Colab or Kaggle, attach the Brain Tumor MRI Dataset from Kaggle, install the dependencies in `requirements.txt`, and run all cells.

## Authors
Equal contribution by:
- **Ibtihal Kouidri**
- **Amina Merghni**
