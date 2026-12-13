# Linear Regression Practice — Simple & Multiple Regression

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Data%20Generation%20%26%20Metrics-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Linear%20Models-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

Hands-on machine learning practice scripts structured as interactive VS Code cells (`# %%`) to build intuition around **Simple Linear Regression** and **Multiple Linear Regression**, train-test splitting, feature coefficients, and evaluation metrics.

---

## Project Structure

```text
linear-regression-practice/
├── 01_simple_linear_regression.py     # Predicting monthly salary from years of experience
├── 02_multiple_linear_regression.py   # Predicting used car price from multiple features
└── README.md
```

---

## Scripts Overview

### 1. `01_simple_linear_regression.py` — Simple Linear Regression
- **Task:** Predicts monthly developer salary (`Salary`) using a single input feature (`YearsExperience`).
- **Key Steps:**
  - Generates synthetic salary data with realistic market noise.
  - Splits data into training (`80%`) and testing (`20%`) sets using `train_test_split`.
  - Trains `LinearRegression` and evaluates performance with **R² Score** and **RMSE**.
  - Plots real test points against the fitted regression line and runs a sample prediction.

### 2. `02_multiple_linear_regression.py` — Multiple Linear Regression
- **Task:** Predicts used car price (`Price_k`) using multiple features (`EngineSize`, `Mileage_10k`, `CarAge`).
- **Key Steps:**
  - Models multi-feature relationships and evaluates overall fit using **R² Score** and **RMSE**.
  - Inspects learned feature weights (`coef_`) and intercept (`intercept_`) to interpret positive and negative impacts.
  - Tests predictions on a new vehicle profile.

---

## How to Run

1. Create and activate a virtual environment, then install dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn
```

2. Run either script directly or execute cells interactively inside **VS Code** (`# %%`):

```bash
python 01_simple_linear_regression.py
python 02_multiple_linear_regression.py
```

---

## Key Concepts Practiced
- Separation of features (`X`) and target (`y`)
- Train/Test split (`train_test_split` with `random_state`)
- Model training (`.fit()`) and inference (`.predict()`)
- Evaluation metrics: **R² Score** and **RMSE**
- Multi-feature weight interpretation (`coef_`) and data visualization