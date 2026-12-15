# Level 2 · Task 4 — Unveiling the Android App Market (Google Play Store Analysis)
**OASIS INFOBYTE — Data Analytics Internship** · Folder: `OIBSIP/DataAnalytics-L2-PlayStoreAnalysis/`

## Project overview
Cleaning of Installs/Price/Size/Reviews, category saturation, ratings, size vs installs, free vs paid pricing and revenue estimate, review sentiment (VADER/TextBlob) by category, optional Plotly chart and 3 developer insights.

## Files
| File | Purpose |
|---|---|
| `Play_Store_Analysis.ipynb` | Complete, executed Jupyter notebook (code + charts + written observations) |
| `README.md` | This file |

## Dataset
Expected file: **googleplaystore.csv + googleplaystore_user_reviews.csv (Kaggle)**.
Put the real file in this folder and re-run the notebook to use it. If the file is not present, the notebook **generates a dataset with the same structure** so it always runs end to end. The written observations in the notebook match the data shown in its outputs - re-read and update them if you switch to the real file.

## Tech stack
Python 3, Jupyter Notebook, pandas, numpy, matplotlib, seaborn (vaderSentiment / textblob / plotly optional)

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Play_Store_Analysis.ipynb      # then: Kernel > Restart & Run All
```

## Author
<Your Full Name> · Data Analytics Intern, Oasis Infobyte · #oasisinfobyte
