# A Hybrid XGBoost–TOPSIS Framework for Personalized Meal Recommendation

Using Glucose Response Prediction and Glycemic Constraints

This repository contains the official research source code—intended for ICAITech 2026—for a hybrid AI framework that couples an XGBoost-based postprandial glucose (AUC) prediction engine with a TOPSIS multi-criteria decision-making (MCDM) module to generate personalized, glucose-safe meal recommendations without requiring continuous glucose monitoring (CGM) data at the point of recommendation.

## Authors

- Samuel Adrian — Conceptualization, Methodology, Software
- Rafael Sanyoto — Methodology, Investigation, Formal Analysis
- Justin Christopher Lim — Writing (Original Draft), Data Curation, Visualization
- Muhammad Fikri Hasani — Supervision and Review

Computer Science Department, School of Computer Science, Bina Nusantara University, Indonesia

## Key Results

| Component | Metric | Value |
| --- | --- | --- |
| Glucose prediction (XGBoost) | R² | 0.5552 |
| | RMSE | 146.81 mmol/L·min |
| | MAE | 107.11 mmol/L·min |
| | Pearson *r* | 0.7916 |
| Domain adaptation (CORAL) | Domain-classifier AUC | 0.970 → 0.956 |
| Safety margin (OOF-MAE) | δ | 153.17 mmol/L·min |
| Recommendation (held-out meals) | Predicted CSR (P-CSR) | 1.000 |
| | Recommendation coverage | 41.7% |
| | Observed CGM CSR | 0.628 → 0.808 (no margin → OOF-MAE margin) |
| | Predicted AUC reduction | 9.070% |
| | Macro-target MAPE | 12.545% |

Ablation and baseline comparisons (against adapted versions of Amiri et al.'s fuzzy nutrition optimizer and Phoka et al.'s LLM-MCDM/WSS framework) are reported in full in the paper.

## Repository Structure

```
.
├── main.ipynb      # End-to-end pipeline
└── README.md
```

The notebook is organized into the following sections:

1. **Import Libraries** — standard, data/viz, ML/optimization, and environment setup
2. **Data Loading & Preprocessing**
   - 2.1 CGMacros patient & glucose AUC processing
   - 2.2 USDA FNDDS food & portion loading
3. **Feature Engineering & Train/Test Split**
4. **Combinatorial Meal Candidate Pool Construction** (98,138 candidate meals)
5. **Domain Adaptation**
   - 5.1 CORAL covariance alignment
   - 5.2 Domain shift evaluation (classifier ROC-AUC)
6. **Postprandial Glucose AUC Prediction**
   - 6.1 Fixed (pre-tuned) XGBoost hyperparameters
   - 6.2 Model training, regression metrics & feature importance
7. **Clinical Constraints & Safety Margin Calibration**
   - 7.1 Glycemic threshold & macro target functions
   - 7.2 Out-of-fold (OOF) residual & margin estimation
   - 7.3 Held-out safety margin validation
8. **Multi-Criteria Meal Recommendation & Baselines**
   - 8.1 TOPSIS decision matrix core
   - 8.2 Proposed recommender, ablation variants & demo
   - 8.3 Recommendation evaluation metrics
   - 8.4 Literature baselines (Amiri & Phoka)
9. **Full Test-Set Benchmark & Ablation Evaluation**, plus diagnostic analyses of baseline sensitivity

## Method Overview

1. **Feature engineering** — each CGMacros meal event is converted into a 16-dimensional feature vector: patient biometrics (age, sex, height, weight, BMI, HbA1c), macronutrients (carbs, protein, fat, fiber), contextual variables (cyclic time-of-day encoding, hours since last meal, fasting glucose), and interaction terms (carb × HbA1c, net carbs).
2. **Candidate pool** — 98,138 multi-item meals (protein + starch + produce) are built from USDA FNDDS foods, filtered for calorie/macro plausibility learned from the CGMacros training split. CORAL aligns the CGMacros and FNDDS nutritional feature distributions before prediction.
3. **Glucose prediction** — an XGBoost regressor (patient-level Stratified Group split, 5-fold CV hyperparameter search) predicts 2-hour postprandial AUC for each candidate meal.
4. **Safety filtering** — a personalized glycemic threshold is derived from each patient's HbA1c (eAG conversion, capped at 8.5 mmol/L), reduced by an out-of-fold MAE safety margin. Only meals predicted to stay under this effective threshold are eligible for recommendation.
5. **TOPSIS ranking** — eligible meals are ranked on five criteria (predicted AUC, and relative carbohydrate/protein/fat deviation and fiber shortfall vs. personalized targets), with glycemic safety weighted highest (0.50) and non-compensatory (meals above threshold are excluded before ranking, not merely penalized).
6. **Evaluation** — ablation studies (removing prediction, removing the hard threshold, removing TOPSIS) and baseline comparisons (adapted fuzzy-MCDM and WSS-based LLM-MCDM approaches) quantify each component's contribution.

## Datasets

This project uses two public datasets (not included in this repository — see **Setup** below):

- **CGMacros** — a pilot dataset of 45 adults (normoglycemic, pre-diabetic, and type-2 diabetic) with paired CGM readings, logged meals, and clinical biometrics, 10-day monitoring per participant. Hosted on PhysioNet (v1.0.0): https://doi.org/10.13026/3z8q-x658
- **USDA FNDDS 2021–2023** — Food and Nutrient Database for Dietary Studies, used to build the candidate meal pool (calories, carbs, protein, fat, fiber, portion weight, food category). Published by the USDA Agricultural Research Service, Food Surveys Research Group.

## Setup

The notebook was developed and run in **Google Colab** and expects the datasets to be available in Google Drive.

### 1. Clone the repository

```bash
git clone <this-repo-url>
cd <repo-folder>
```

### 2. Prepare the data in Google Drive

Place the following under a single folder (default path used in the notebook: `/content/drive/MyDrive/Pre/`):

```
Pre/
├── <...>FNDDS<...>Nutrient<...>Values<...>.xlsx     # USDA FNDDS nutrient values
├── <...>Portions<...>Weights<...>.xlsx              # USDA FNDDS portion weights
└── CGMacros_dateshifted365/
    └── CGMacros/
        ├── bio.csv                                  # participant biometrics
        └── CGMacros-XX/
            └── CGMacros-XX.csv                      # per-participant time series (one folder per subject)
```

The notebook locates the two FNDDS Excel files automatically by filename pattern, so exact file names can vary as long as they contain `FNDDS...Nutrient...Values` and `Portions...Weights` respectively.

### 3. Open in Colab and run

Open `main.ipynb` in Google Colab, mount your Drive when prompted, and run the cells in order from top to bottom. The notebook installs `scikit-optimize` on first run; all other dependencies ship with the standard Colab runtime.

### Running locally instead of Colab

The notebook calls `google.colab.drive.mount(...)` to access the data. To run outside Colab:

- Remove/replace the `from google.colab import drive` and `drive.mount(...)` lines
- Set `dataset_path` to a local directory containing the same `Pre/` folder structure described above
- Install the dependencies listed below

## Dependencies

- Python 3
- `numpy`, `pandas`, `scipy`
- `matplotlib`, `seaborn`
- `scikit-learn`
- `xgboost`
- `scikit-optimize` (`skopt`)

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn xgboost scikit-optimize
```

## Citation

If you use this work, please cite the associated paper:

> S. Adrian, R. Sanyoto, J. C. Lim, and M. F. Hasani, "A Hybrid XGBoost-TOPSIS Framework for Personalized Meal Recommendation Using Glucose Response Prediction and Glycemic Constraints," *ICAITech 2026*.

## Limitations

- The CGMacros cohort is small (45 participants), limiting generalizability.
- Meal records are self-reported and may contain measurement error.
- CORAL reduces but does not eliminate the CGMacros–FNDDS distribution shift (domain-classifier AUC 0.970 → 0.956).
- The OOF-MAE safety margin improves observed glycemic constraint satisfaction but reduces recommendation coverage to ~41.7% of evaluated contexts.
- Generated FNDDS meal combinations have no paired CGM ground truth; CGM-based safety validation is performed on held-out CGMacros meal events rather than on the generated recommendations directly.
