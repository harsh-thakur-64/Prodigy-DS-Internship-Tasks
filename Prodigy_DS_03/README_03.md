# Task 3 — Decision Tree Classifier (Bank Marketing Dataset)

## Overview

A complete classification pipeline that predicts whether a client will subscribe to a term deposit (`y`), using the UCI Bank Marketing dataset (`bank-full.csv`). The notebook covers preprocessing, model training, and evaluation end-to-end.

**Pipeline steps:**
1. Load data and inspect shape, columns, missing values, and `unknown` placeholders
2. Analyse target variable distribution (class imbalance check)
3. Remove duplicate records
4. Encode target (`yes`/`no` → `1`/`0`) and categorical features (Label Encoding)
5. Train/test split (80/20, stratified)
6. Train a `DecisionTreeClassifier`
7. Evaluate with accuracy, precision, recall, F1, classification report, and confusion matrix
8. Plot feature importances

---

## Setup

**Requirements:** Python 3.x with the following libraries:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Install via pip if needed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## Usage

1. Place `bank-full.csv` (semicolon-separated, UCI Bank Marketing format) in the **same directory** as the notebook.
2. Open the notebook:

```bash
jupyter notebook Task3_DS.ipynb
```

3. Run all cells top to bottom (`Kernel → Restart & Run All`).

> Note: the target variable is heavily imbalanced (majority `no`). Accuracy alone can be misleading — refer to precision/recall/F1 and the confusion matrix for a fuller picture.
