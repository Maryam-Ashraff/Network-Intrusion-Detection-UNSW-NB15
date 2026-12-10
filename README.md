# Network Intrusion Detection with UNSW-NB15

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-gradient%20boosting-1F9D55)
![SHAP](https://img.shields.io/badge/Explainable%20AI-SHAP-8A2BE2)
![License](https://img.shields.io/badge/License-MIT-blue)

A two-stage machine-learning pipeline for **network intrusion detection** on the
[UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) dataset.

- **Stage 1 — Binary classification:** *Normal* vs *Attack*
- **Stage 2 — Multiclass classification:** the specific attack category

Six algorithms are benchmarked on both stages, and the best model is interpreted with
**SHAP** (global and local explanations, permutation importance, and a dedicated
DoS misclassification deep-dive).

---

## Overview

Detecting intrusions on a network is a highly imbalanced classification problem: attacks
are varied, and some categories (e.g. *Worms*, *Shellcode*) are extremely rare. This
project builds a reproducible, end-to-end workflow:

1. **Data understanding** — schema, feature roles, missing values, duplicates, target
   distributions, and numeric ranges.
2. **Data preparation** — leak-free preprocessing fitted on the training data only.
3. **Modeling** — two separate pipelines (binary and multiclass), evaluated on the
   official held-out test set.
4. **Explainable AI** — SHAP and permutation importance to understand *why* the model
   flags connections, including a focused analysis of why DoS is frequently confused.

---

## Dataset

**[UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset)** — a modern
network intrusion detection benchmark created by the Australian Centre for Cyber
Security (UNSW Canberra).

| Split | Rows | Columns |
|---|---|---|
| `UNSW_NB15_training-set.csv` | 175,341 | 45 |
| `UNSW_NB15_testing-set.csv` | 82,332 | 45 |

- **Features (39 used):** flow statistics such as `dur`, `sbytes`, `dbytes`, `rate`,
  packet timing, TCP window/sequence fields, and connection counters (`ct_*`).
- **Categorical inputs:** `proto`, `service`, `state`.
- **Targets:** `label` (0 = Normal, 1 = Attack) and `attack_cat` (9 classes:
  Analysis, Backdoor, DoS, Exploits, Fuzzers, Generic, Reconnaissance, Shellcode, Worms).
- Dropped identifier/constant-leakage columns: `id`, `stcpb`, `dtcpb`, `ct_ftp_cmd`.

> The CSV files are included in this repository for reproducibility. They originate from
> the UNSW-NB15 project and remain subject to their original terms of use.

---

## Methodology

| Phase | Key decisions |
|---|---|
| Understanding | No nulls; duplicates re-checked without `id`; `service="-"` kept as a real category; identifier `id` excluded (ordering leak) |
| Preparation | Duplicates removed from train (test untouched); rare `proto` values grouped; outliers kept (attacks are often extreme); preprocessing fitted on train only and saved |
| Binary modeling | `y = label`; attack class metrics (recall/F1/PR-AUC) prioritised |
| Multiclass modeling | `y = attack_cat`, trained on attack records only; class-aware sampling for rare classes |
| Evaluation | Official test set + a de-duplicated "strict" test set as a robustness check |

---

## Models

| # | Model | Family |
|---|---|---|
| 1 | Logistic Regression | Linear baseline |
| 2 | Decision Tree | Tree |
| 3 | Random Forest | Bagged trees |
| 4 | XGBoost | Gradient boosting |
| 5 | MLP (Neural Network) | Deep learning |
| 6 | SVM | Kernel method |

All models share the same fitted preprocessing pipeline; results are ranked by
**Macro F1** (with **PR-AUC** as a tie-breaker).

---

## Results

### Stage 1 — Binary (Normal vs Attack) · official test set

| Model | Accuracy | Precision (Attack) | Recall (Attack) | F1 (Attack) | **Macro F1** | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|---|
| **XGBoost** | 0.8779 | 0.8274 | 0.9833 | 0.8987 | **0.8725** | 0.9843 | 0.9885 |
| Decision Tree | 0.8722 | 0.8349 | 0.9572 | 0.8919 | 0.8679 | 0.8728 | 0.8336 |
| Random Forest | 0.8716 | 0.8177 | 0.9867 | 0.8943 | 0.8653 | 0.9829 | 0.9871 |
| MLP | 0.8609 | 0.8078 | 0.9807 | 0.8859 | 0.8539 | 0.9813 | 0.9862 |
| SVM | 0.8580 | 0.8034 | 0.9826 | 0.8840 | 0.8505 | 0.9575 | 0.9579 |
| Logistic Regression | 0.8389 | 0.7835 | 0.9776 | 0.8698 | 0.8293 | 0.9654 | 0.9721 |

### Stage 2 — Multiclass (attack category) · official test set

| Model | Accuracy | Precision (Macro) | Recall (Macro) | F1 (Weighted) | **Macro F1** | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|---|
| **XGBoost** | 0.7446 | 0.5838 | 0.6700 | 0.7861 | **0.5588** | 0.9456 | 0.6040 |
| Random Forest | 0.7530 | 0.6051 | 0.6214 | 0.7846 | 0.5502 | 0.9373 | 0.5970 |
| Decision Tree | 0.7269 | 0.5568 | 0.6112 | 0.7647 | 0.5281 | 0.8520 | 0.4622 |
| MLP | 0.7320 | 0.5389 | 0.6044 | 0.7624 | 0.4840 | 0.9369 | 0.5127 |
| SVM | 0.6664 | 0.4494 | 0.5959 | 0.7178 | 0.4017 | 0.8839 | 0.3809 |
| Logistic Regression | 0.6493 | 0.4310 | 0.5661 | 0.6983 | 0.3707 | 0.9224 | 0.4190 |

> In Stage 2, Random Forest has slightly higher *accuracy*, but XGBoost wins on the
> primary metric (Macro F1), which better reflects balanced performance across the nine
> attack classes — including the rare ones.

### Final verdict

**XGBoost** is the best overall model on both stages (official test set).

### Robustness check — de-duplicated "strict" test set

The official test set contains many repeated rows. Re-evaluating only on rows that are
unique and not seen in training (53,915 rows) lowers all scores but keeps the ranking:

| Evaluation | Best Stage 1 (Macro F1) | Best Stage 2 (Macro F1) | Average |
|---|---|---|---|
| Official test set | XGBoost — 0.8725 | XGBoost — 0.5588 | 0.7157 |
| Strict test set | XGBoost — 0.8374 | XGBoost — 0.6300 | 0.7337 |

---

## Explainable AI (XAI)

Using SHAP on the selected XGBoost models:

- **Global explanations** — the most influential features for the Normal-vs-Attack decision
  and for each attack category.
- **Local explanations** — per-connection waterfalls answering *"why was this connection
  flagged?"*.
- **Permutation importance** — cross-checked against SHAP rankings.
- **DoS deep-dive** — separates the kinds of DoS errors and compares them against correct
  DoS predictions, with paired multiclass SHAP and original-feature distributions.

Detailed findings and limitations are documented in the notebook (Parts C and C-2).

---

## Repository structure

```
Network-Intrusion-Detection-UNSW-NB15/
├── unsw_nb15_intrusion_detection.ipynb   # full EDA → preparation → modeling → XAI
├── UNSW_NB15_training-set.csv            # training data (175,341 rows)
├── UNSW_NB15_testing-set.csv             # official test data (82,332 rows)
├── requirements.txt
├── LICENSE
└── README.md
```

Running the notebook also regenerates (git-ignored) artifacts such as
`train_clean.csv`, `test_clean.csv`, `models/*.joblib`, and `xai_outputs/`.

---

## Getting started

### 1. Clone

```bash
git clone https://github.com/Maryam-Ashraff/Network-Intrusion-Detection-UNSW-NB15.git
cd Network-Intrusion-Detection-UNSW-NB15
```

### 2. Install dependencies

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Run

```bash
jupyter notebook unsw_nb15_intrusion_detection.ipynb
```

Run the cells top-to-bottom. The two CSV files sit beside the notebook, so the
data-loading paths resolve automatically.

You can also open the notebook directly in **Google Colab** and upload both CSVs.

---

## Reproducibility & limitations

- All preprocessing is fitted on the **training** data only to prevent leakage.
- Fixed `random_state` is used for reproducible splits and models.
- SVM is trained on a 20,000-row subsample and the multiclass MLP uses oversampling of
  rare classes (training only) — both noted in the notebook.
- UNSW-NB15 labels for some categories (e.g. DoS, Analysis, Backdoor, Exploits) overlap in
  traffic behaviour, and the official test set contains repeated rows. Part of the
  remaining confusion is a property of the data/labels, not only the models.
- Models are **untuned baselines**; the goal is a sound, transparent comparison and
  explainability study rather than a leaderboard score.

---

## Author

**Maryam Ashraf** — [@Maryam-Ashraff](https://github.com/Maryam-Ashraff)

## License

Code released under the [MIT License](LICENSE). The UNSW-NB15 dataset retains its own
terms and should be used accordingly.

## Citation

> Moustafa, N., & Slay, J. (2015). *UNSW-NB15: a comprehensive data set for network
> intrusion detection systems (UNSW-NB15 network data set).* In 2015 Military
> Communications and Information Systems Conference (MilCIS) (pp. 1–6). IEEE.
