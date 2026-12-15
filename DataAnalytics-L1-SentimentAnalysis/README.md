# Level 1 · Task 4 — Sentiment Analysis
**OASIS INFOBYTE — Data Analytics Internship** · Folder: `OIBSIP/DataAnalytics-L1-SentimentAnalysis/`

## Project overview
Text pre-processing pipeline, TF-IDF (explained), Naive Bayes vs Logistic Regression, accuracy/precision/recall/F1/confusion matrix, sentiment distribution, word clouds, error analysis of 5 misclassified reviews.

## Files
| File | Purpose |
|---|---|
| `Sentiment_Analysis.ipynb` | Complete, executed Jupyter notebook (code + charts + written observations) |
| `README.md` | This file |

## Dataset
Expected file: **reviews.csv with columns text, sentiment (e.g. Twitter / Amazon / IMDB reviews)**.
Put the real file in this folder and re-run the notebook to use it. If the file is not present, the notebook **generates a dataset with the same structure** so it always runs end to end. The written observations in the notebook match the data shown in its outputs - re-read and update them if you switch to the real file.

## Tech stack
Python 3, Jupyter Notebook, pandas, scikit-learn, matplotlib, seaborn (wordcloud optional)

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Sentiment_Analysis.ipynb      # then: Kernel > Restart & Run All
```

## Author
<Your Full Name> · Data Analytics Intern, Oasis Infobyte · #oasisinfobyte
