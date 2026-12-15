# Level 2 · Task 5 — Autocomplete and Autocorrect Data Analytics
**OASIS INFOBYTE — Data Analytics Internship** · Folder: `OIBSIP/DataAnalytics-L2-AutocompleteAutocorrect/`

## Project overview
NLP preprocessing, top-20 word chart, bigram vs trigram-with-backoff autocomplete (10 prefixes, top-3), edit-distance vs difflib autocorrect (30 misspellings), precision/recall, before/after confusion matrix and discussion vs Google Keyboard.

## Files
| File | Purpose |
|---|---|
| `Autocomplete_Autocorrect.ipynb` | Complete, executed Jupyter notebook (code + charts + written observations) |
| `README.md` | This file |

## Dataset
Expected file: **corpus.txt (any large text, e.g. a Project Gutenberg book; a library-docstring corpus is included)**.
Put the real file in this folder and re-run the notebook to use it. If the file is not present, the notebook **generates a dataset with the same structure** so it always runs end to end. The written observations in the notebook match the data shown in its outputs - re-read and update them if you switch to the real file.

## Tech stack
Python 3, Jupyter Notebook, pandas, matplotlib, seaborn, difflib, collections

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Autocomplete_Autocorrect.ipynb      # then: Kernel > Restart & Run All
```

## Author
<Your Full Name> · Data Analytics Intern, Oasis Infobyte · #oasisinfobyte
