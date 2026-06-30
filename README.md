# Prodigy-DS-Internship-Tasks
# Data Science Internship — Task Portfolio

## Overview

This repository contains four data science tasks completed as part of the internship, covering exploratory data analysis, data cleaning, classical machine learning, and NLP-based sentiment analysis.

| Task | Title | Type | Dataset |
|---|---|---|---|
| 1 | World Population EDA | EDA | World Bank `world_population.csv` |
| 2 | EDA & Data Cleaning Pipeline | EDA / Cleaning | Titanic `tested.csv` |
| 3 | Decision Tree Classifier | ML Classification | UCI Bank Marketing `bank-full.csv` |
| 4 | Twitter Sentiment Analysis | NLP / ML | Twitter Entity Sentiment (Kaggle, 71,656 tweets) |

Each task has its own folder/notebook with a dedicated README covering task-specific setup and usage. This file is the entry point for the overall submission.

---

## Setup

**Requirements:** Python 3.8+

Install the combined dependencies for all tasks:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud plotly textblob
```

For Task 4, also download NLTK corpora once:

```python
import nltk
nltk.download(['stopwords', 'punkt_tab', 'wordnet', 'vader_lexicon'])
```

> Tasks 1–3 only require `pandas`, `numpy`, `matplotlib`, `seaborn` (and `scikit-learn` for Task 3). Task 4 needs the full NLP stack above.

---

## Usage

Each task is self-contained — place its dataset in the same directory as its notebook/script, then run:

- **Task 1:** `jupyter notebook Task1_DS.ipynb` → see `README_01.md`
- **Task 2:** `jupyter notebook Task2_DS.ipynb` → see `README_02.md`
- **Task 3:** `jupyter notebook Task3_DS.ipynb` → see `README_03.md`
- **Task 4:** `python sentiment_analysis.py`, then open `twitter_sentiment_dashboard.html` in a browser → see `README_04.md`

Refer to each task's individual README for dataset-specific notes and expected file formats.

