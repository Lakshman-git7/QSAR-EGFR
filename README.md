# QSAR Model for EGFR Inhibitor Activity Prediction

A machine learning pipeline that predicts the bioactivity (pIC50) of small molecules against the **EGFR (Epidermal Growth Factor Receptor)** target using QSAR (Quantitative Structure–Activity Relationship) modeling.

---

## What is QSAR?

QSAR is a computational approach used in drug discovery to find relationships between molecular structure and biological activity. Instead of testing thousands of compounds in the lab, QSAR models predict activity from chemical descriptors — saving time and cost.

---

## Project Overview

This project builds an end-to-end QSAR pipeline:

1. **Data Collection** — Fetches IC50 binding data for EGFR (CHEMBL203) from the [ChEMBL](https://www.ebi.ac.uk/chembl/) database
2. **Preprocessing** — Cleans data, filters by assay type, removes duplicates, converts IC50 → pIC50
3. **Drug-likeness Filter** — Applies Lipinski's Rule of Five (Ro5) to keep drug-like compounds
4. **Feature Engineering** — Computes:
   - **12 physicochemical descriptors** (MW, LogP, TPSA, H-bond donors/acceptors, ring counts, etc.)
   - **ECFP4 Morgan Fingerprints** (1024-bit circular fingerprints, radius=2)
   - Combined feature matrix: **1036 features** per molecule
5. **Model Training & Comparison** — Evaluates 3 models with 5-fold cross-validation:
   - Random Forest
   - Gradient Boosting
   - Ridge Regression (with StandardScaler)
6. **Final Model** — Trains a tuned Random Forest on 80/20 train-test split
7. **Evaluation** — Reports R², MAE and plots predicted vs actual pIC50

---

## Tech Stack

| Library | Purpose |
|---|---|
| `rdkit` | Molecular processing, descriptor calculation, fingerprints |
| `chembl-webresource-client` | Fetching bioactivity data from ChEMBL API |
| `scikit-learn` | ML models, cross-validation, preprocessing |
| `xgboost` | XGBoost regressor |
| `shap` | Feature importance / model explainability |
| `pandas`, `numpy` | Data manipulation |
| `matplotlib`, `seaborn` | Visualization |

---

## How to Run

### Option 1: Google Colab (Recommended)
Open the notebook directly in [Google Colab](https://colab.research.google.com/) — no local setup needed.

```
Runtime → Run All
```

### Option 2: Local Setup

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/QSAR-EGFR.git
cd QSAR-EGFR

# Install dependencies
pip install rdkit chembl-webresource-client xgboost shap scikit-learn pandas numpy matplotlib seaborn

# Launch Jupyter
jupyter notebook QSAR__1_.ipynb
```

> **Note:** Remove or replace the `from google.colab import files, drive` line if running locally.

---

## Results

The pipeline evaluates three models using 5-fold cross-validation:

| Model | R² (CV mean) | MAE |
|---|---|---|
| Random Forest | ~0.6–0.7 | ~0.4–0.5 |
| Gradient Boosting | ~0.6–0.7 | ~0.4–0.5 |
| Ridge Regression | ~0.4–0.5 | ~0.5–0.6 |

> *Exact values depend on the ChEMBL data fetched at runtime.*

Final model: **Random Forest** trained on the combined fingerprint + descriptor feature matrix.

---

## Project Structure

```
QSAR-EGFR/
│
├── QSAR__1_.ipynb      # Main notebook
└── README.md           # This file
```

---

## Key Concepts

- **pIC50** = −log₁₀(IC50 in Molar) — higher = more potent
- **ECFP4** — Extended Connectivity Fingerprints encode circular substructures around each atom
- **Lipinski's Ro5** — Filters for orally bioavailable, drug-like molecules
- **EGFR (CHEMBL203)** — A kinase target implicated in multiple cancers; heavily studied in oncology drug discovery

---

## Author

Built as a first project in computational drug discovery / cheminformatics.
