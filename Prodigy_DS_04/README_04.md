# 🐦 Twitter Sentiment Analysis

End-to-end NLP pipeline that cleans, analyses, and classifies sentiment in Twitter data across 32 brands and gaming topics — with an interactive executive dashboard.

---

## Overview

- **71,656 tweets** across 32 topics (games, tech brands, social media)
- **4-class sentiment classification:** Positive, Negative, Neutral, Irrelevant
- **Best model:** Random Forest — 88.7% accuracy (TF-IDF + bigrams)
- **Output:** Interactive HTML dashboard with KPI cards, word clouds, heatmaps, and ML results

---

## Project Structure

```
├── twitter_training.csv        # Raw dataset
├── twitter_clean.csv           # Cleaned & lemmatised output
├── sentiment_analysis.py       # Full pipeline script
├── twitter_sentiment_dashboard.html  # Interactive dashboard
├── stats.json                  # EDA output
├── ml_results.json             # Model metrics
└── README.md
```

---

## Setup

**Requirements:** Python 3.8+

```bash
pip install pandas numpy scikit-learn nltk wordcloud plotly textblob
```

```python
import nltk
nltk.download(['stopwords', 'punkt_tab', 'wordnet', 'vader_lexicon'])
```

---

## Usage

**Run the full pipeline:**

```bash
python sentiment_analysis.py
```

This will:
1. Load and clean the raw CSV
2. Run preprocessing (dedup, lemmatisation, stopword removal)
3. Train and evaluate 4 ML models
4. Output `twitter_clean.csv`, `stats.json`, and `ml_results.json`

**View the dashboard:**

Open `twitter_sentiment_dashboard.html` in any browser — no server needed.

---

## Results

| Model | Accuracy |
|---|---|
| Random Forest | **88.7%** |
| Linear SVM | 82.9% |
| Logistic Regression | 76.5% |
| Naive Bayes | 70.1% |

**Key findings:**
- Negative sentiment leads at 30.3% — driven by bug reports, server issues, and pay-to-win complaints
- Assassin's Creed and Borderlands rank highest for positive sentiment
- Madden NFL and Facebook carry the highest negative ratios
- 24.7% Neutral tweets represent the largest untapped conversion opportunity

---

## Dataset

Source: [Twitter Entity Sentiment Analysis — Kaggle](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)
