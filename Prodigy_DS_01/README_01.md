# Task 1 — World Population EDA

## Overview

Exploratory data analysis of global population figures using the World Bank `world_population.csv` dataset. The notebook filters to country-level records (excluding aggregates like "World" and income groups), isolates the 2024 population column, cleans missing values, and produces descriptive statistics and visualisations.

**Key outputs:**
- Summary stats (mean, median, min, max)
- Top 10 and bottom 5 countries by population
- Bar chart — Top 10 most populated countries (2024)
- Histogram — raw population distribution
- Histogram — log₁₀ population distribution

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

1. Place `world_population.csv` (World Bank format, with a 4-row header) in the **same directory** as the notebook.
2. Open the notebook:

```bash
jupyter notebook Task1_DS.ipynb
```

3. Run all cells top to bottom (`Kernel → Restart & Run All`).

> The dataset is expected to have a `Country Name`, `Country Code`, and year columns (including `2024`). The notebook skips the first 4 metadata rows automatically via `skiprows=4`.
