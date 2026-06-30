# Task 2 — EDA & Data Cleaning Pipeline

## Overview

A general-purpose exploratory data analysis and cleaning pipeline applied to `tested.csv` (Titanic test dataset). The notebook auto-detects numerical and categorical columns and runs a full cleaning + analysis workflow end-to-end.

**Pipeline steps:**
1. Load dataset and inspect shape, dtypes, and summary statistics
2. Detect and impute missing values — median for numeric, mode for categorical
3. Remove duplicate rows
4. Standardise categorical text (strip whitespace, title-case)
5. Detect and cap outliers via IQR method
6. Visualise distributions (histplot + boxplot) for all numeric columns
7. Count plots for categorical columns (≤ 20 unique values)
8. Correlation heatmap with strong-correlation flagging (|r| > 0.5)
9. Print a structured EDA summary report

---

## Setup

**Requirements:** Python 3.x with the following libraries:

```
pandas
numpy
matplotlib
seaborn
```

Install via pip if needed:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Usage

1. Place `tested.csv` in the **same directory** as the notebook (or update the path in the `read_csv` call).
2. Open the notebook:

```bash
jupyter notebook Task2_DS.ipynb
```

3. Run all cells top to bottom (`Kernel → Restart & Run All`).

> The pipeline is dataset-agnostic — swap in any CSV and it will auto-detect column types and adapt accordingly. Just update the filename in the load cell.
