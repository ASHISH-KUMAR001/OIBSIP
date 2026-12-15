# Level 1 · Task 2 — Customer Segmentation Analysis
**OASIS INFOBYTE — Data Analytics Internship** · Folder: `OIBSIP/DataAnalytics-L1-CustomerSegmentation/`

## Project overview
Cleaning, average order value / frequency / lifetime value, RFM features, StandardScaler, K-Means with Elbow + silhouette (K=4), cluster scatter plots, cluster profiles, customers-per-cluster bar chart and a marketing action per segment. Outputs rfm_segments.csv.

## Files
| File | Purpose |
|---|---|
| `Customer_Segmentation.ipynb` | Complete, executed Jupyter notebook (code + charts + written observations) |
| `README.md` | This file |

## Dataset
Expected file: **online_retail.csv (UCI / Kaggle Online Retail)**.
Put the real file in this folder and re-run the notebook to use it. If the file is not present, the notebook **generates a dataset with the same structure** so it always runs end to end. The written observations in the notebook match the data shown in its outputs - re-read and update them if you switch to the real file.

## Tech stack
Python 3, Jupyter Notebook, pandas, scikit-learn (KMeans), matplotlib, seaborn

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Customer_Segmentation.ipynb      # then: Kernel > Restart & Run All
```

## Author
<Your Full Name> · Data Analytics Intern, Oasis Infobyte · #oasisinfobyte
