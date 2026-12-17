# Probabilistic Modelling of Global Earthquake Activity

Statistical inference, Bayesian modelling, and Probabilistic Graphical Models (Bayesian Network, Dynamic Bayesian Network, Hidden Markov Model) applied to global earthquake activity (`M >= 4.0`, 2015–2025) for **26DS632: Statistical Modelling and Probabilistic Graphical Models**.

## Repository Structure

```text
.
├── code/
│   └── Earthquake_PGM_Project.ipynb
├── dataset/
│   └── README.md
├── reports/
│   ├── Earthquake_Project_Explained.docx
│   ├── PGM-REPORT.docx
│   └── Probabilistic Modelling of Global Earthquake Activity Full Project Report.docx
├── .gitignore
├── README.md
└── requirements.txt
```

## Project Overview

The notebook [code/Earthquake_PGM_Project.ipynb](code/Earthquake_PGM_Project.ipynb) analyses **167,673** earthquake events (`M >= 4.0`) from the USGS ComCat global catalogue aggregated into **132 monthly time slices** (`2015-01` to `2025-12`) across the following phases:

1. **Data Preparation & Exploratory Analysis:** Cleaning, completeness magnitude ($M_c$), Gutenberg–Richter $b$-value estimation, autocorrelation (ACF/PACF), depth classes, and discretisation (`Activity`, `MaxMag`, `DepthMix`).
2. **Classical Statistical Inference:** Poisson vs. Negative Binomial overdispersion tests (RQ1), declustering, confidence intervals, and depth–magnitude association tests (RQ2).
3. **Bayesian Inference:** Beta-Binomial, Gamma-Poisson conjugate model, Negative Binomial grid posterior, and WAIC comparison.
4. **Probabilistic Graphical Models:** Static Bayesian Network structure learning, $d$-separation, Markov blankets, explaining-away, MLE vs. Bayesian parameter learning, exact inference (Variable Elimination), approximate inference (rejection sampling, likelihood weighting, Gibbs sampling), Dynamic Bayesian Network (DBN) structure search, and Hidden Markov Model (HMM) regime modelling (RQ3).
5. **Evaluation & Sensitivity Analysis:** Temporal split and rolling-origin evaluation across competing models, limitations, and method justification.

## Reports

- [Probabilistic Modelling of Global Earthquake Activity Full Project Report.docx](reports/Probabilistic%20Modelling%20of%20Global%20Earthquake%20Activity%20Full%20Project%20Report.docx) — Full term project report
- [Earthquake_Project_Explained.docx](reports/Earthquake_Project_Explained.docx) — Concise plain-language summary of models and findings
- [PGM-REPORT.docx](reports/PGM-REPORT.docx) — Initial project proposal

## Setup

1. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Download the dataset as described in [dataset/README.md](dataset/README.md) and place `quakes_2015_2025_M4plus.csv` inside `dataset/`.
3. Open and run `code/Earthquake_PGM_Project.ipynb` in JupyterLab, VS Code, or Google Colab.
