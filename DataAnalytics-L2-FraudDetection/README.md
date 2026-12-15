# Level 2 · Task 3 — Fraud Detection
**OASIS INFOBYTE — Data Analytics Internship** · Folder: `OIBSIP/DataAnalytics-L2-FraudDetection/`

## Project overview
Imbalance analysis, fraud-vs-legit EDA, why accuracy misleads, class_weight + SMOTE/oversampling (training set only), Logistic Regression vs Random Forest, precision/recall/F1/AUC-ROC/PR curves, threshold tuning, feature importance and a scalability discussion (1M tx/hour).

## Files
| File | Purpose |
|---|---|
| `Fraud_Detection.ipynb` | Complete, executed Jupyter notebook (code + charts + written observations) |
| `README.md` | This file |

## Dataset
Expected file: **creditcard.csv (Kaggle Credit Card Fraud Detection)**.
Put the real file in this folder and re-run the notebook to use it. If the file is not present, the notebook **generates a dataset with the same structure** so it always runs end to end. The written observations in the notebook match the data shown in its outputs - re-read and update them if you switch to the real file.

## Tech stack
Python 3, Jupyter Notebook, pandas, scikit-learn, matplotlib, seaborn (imbalanced-learn optional)

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Fraud_Detection.ipynb      # then: Kernel > Restart & Run All
```

## Author
<Your Full Name> · Data Analytics Intern, Oasis Infobyte · #oasisinfobyte
