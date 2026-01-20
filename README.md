# SEEK Job Market Analysis (Portfolio)

Portfolio project developed during my **Master of Information Technology (Data Analytics)**.  
This notebook analyses a SEEK job-market dataset (provided for university coursework) to explore job posting trends, salary patterns, and keyword insights.

## What’s inside
- Data cleaning & preprocessing (missing values, formatting, consistency checks)
- Exploratory analysis & visualisations (locations, salaries, job types, sectors)
- Time trend analysis (monthly/weekly patterns, major cities)
- Simple forecasting with moving averages (7-day vs 30-day)
- Text mining: TF‑IDF / keyword extraction + wordcloud for a selected sector/sub-sector
- Scenario-based analysis using hypothetical market situations

## Tech stack
Python, Jupyter, pandas, numpy, matplotlib, seaborn, scikit-learn, nltk, wordcloud

## Repo structure
- `notebooks/` — main notebook
- `data/` — **place the dataset here** (not committed)
- `docs/` — assignment brief / documentation

## Dataset
The dataset used in this project was provided for university coursework and is **not committed to this repository**.

A copy of the dataset used for this analysis can be accessed here:

🔗 **Dataset download:**  
https://drive.google.com/file/d/1eV1Ywmi4w3yp89YyDbIEM0VafmTgk2rX/view

To run the notebook locally, place the CSV file at:

```
data/data.csv
```

## Run locally (uv)
```bash
brew install uv
uv venv
uv sync
code .
```

Then open the notebook in `notebooks/` and run **Restart + Run All**.

## Authors / Acknowledgements
Completed as a group project with 2 classmates (course assignment).  
- Davi Figueiredo Poncio
- Gresham Congoo
- Thomas Seidenburg-Pratt

## License
MIT for code (dataset excluded).
