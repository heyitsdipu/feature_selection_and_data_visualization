# Feature Selection and Data Visualization (Jupyter Notebook)

A small exploratory data analysis (EDA) and visualization notebook using the Breast Cancer dataset (`Data/data.csv`). It loads the dataset, checks basic data quality, summarizes distributions, and produces several common EDA plots to compare feature behavior between classes (Benign vs Malignant).

## Contents

- Load dataset from `Data/data.csv`
- Basic inspection: shape, dtypes, missing values, label distribution
- Summary statistics (`describe`)
- Class distribution plot
- Feature distribution comparisons (standardized):
  - Violin plots (features split into groups)
  - Box plot (outlier visibility)
- Feature relationship visualization:
  - Joint plot with regression line (two correlated features)
  - PairGrid / pairwise plots (scatter + KDE)


Notes:
- The notebook expects the dataset at `Data/data.csv`.
- The notebook drops these columns: `["Unnamed: 32", "id", "diagnosis"]` (where `diagnosis` is the label).

## Requirements

Python 3.9+ recommended.

Main libraries used:
- numpy
- pandas
- seaborn
- matplotlib

## Setup

Create an environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows

pip install numpy pandas seaborn matplotlib

