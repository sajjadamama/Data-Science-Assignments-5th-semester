# Data Science Assignments — 23F-6014

A collection of Data Science coursework assignments covering data wrangling, EDA, regression modeling, classification, ensemble methods, and interactive dashboards.

---

## Repository Structure

```
data-science-assignments/
├── Assignment-01/
│   └── 23f-6014_DS_01.ipynb          # Data wrangling & EDA on Employee dataset
├── Assignment-03/
│   ├── f236014_problem1.ipynb         # PakWheels car data — cleaning & EDA
│   ├── f236014_problem2_c,d,e.ipynb   # Tourism vs Temperature — spurious correlations
│   └── f236014_Problem2_part_a,b.docx # Written analysis (parts a & b)
├── Assignment-05/
│   └── dsA5_23f6014.ipynb             # Classification on Telco Churn dataset
├── Dashboard/
│   └── dashboard.ipynb                # Gradio interactive model evaluation dashboard
└── Data/
    └── preprocessed.xls               # Preprocessed dataset (student marks prediction)
```

---

## Assignments Overview

### Assignment 01 — Data Wrangling & EDA
**Dataset:** Employee dataset (CSV)

- Explored shape, dtypes, missing values, and duplicates
- Filtered rows by age range, department, work location, and performance score
- Cleaned column names, standardized the `Gender` column, removed invalid rows
- Handled missing values with mean/median (numerical) and mode (categorical)

---

### Assignment 03 — Exploratory Data Analysis

**Problem 1 — PakWheels Car Dataset**
- Parsed price strings (PKR, Lacs, Crore) into clean numeric values
- Cleaned mileage and engine capacity columns
- Ran descriptive statistics and exploratory visualizations

**Problem 2 — Tourism vs Temperature (Spurious Correlations)**
- Merged international tourism arrivals with global land temperature by country
- Engineered spurious features and computed Pearson correlations
- Demonstrated how statistically significant correlations can be causally meaningless

---

### Assignment 05 — Classification (Telco Customer Churn)
**Dataset:** Telco Customer Churn (CSV)

**Part 1 — Preprocessing**
- Fixed `TotalCharges` parsing, binary-encoded target (`Churn_bin`)
- One-hot encoded all categorical columns, scaled numerical features with `StandardScaler`

**Part 2 — Baseline: Logistic Regression**
- Extracted and visualized top positive/negative feature coefficients

**Part 3 — Tree-Based Models**
- Trained unconstrained Decision Tree, Pruned Decision Tree, Random Forest (Bagging), XGBoost (Boosting)
- Evaluated with accuracy, F1-score, and confusion matrices

**Part 4 — Ensemble Comparison**

| Model                   | Train Acc | Test Acc | Minority F1 |
|-------------------------|-----------|----------|-------------|
| Unconstrained Tree      | 99.9%     | 72.8%    | 0.61        |
| Pruned Tree             | 79.3%     | 77.5%    | 0.61        |
| Random Forest (Bagging) | 99.9%     | 78.9%    | 0.56        |
| XGBoost (Boosting)      | 93.4%     | 77.8%    | 0.57        |

**Part 5 — Model Evaluation**
- Final comparison table (Accuracy, Precision, Recall, F1-Score)
- ROC curves with AUC for all four models
- **Best model by Recall: Logistic Regression** — preferred because missing a churning customer is costlier than a false alarm

---

### Dashboard — Model Evaluation (Gradio)
**Context:** Student Marks Prediction pipeline (Linear, Polynomial, Dummy regressors)

- Built with **Gradio + Plotly**
- Dropdown to select Research Question (S-I, S-II, Final)
- Bar charts for MAE and RMSE; line chart for R²
- Workflow diagram visualized with NetworkX

| RQ    | Best Model | MAE  | RMSE | R²    |
|-------|------------|------|------|-------|
| S-I   | Linear     | 0.86 | 1.09 | 0.798 |
| S-II  | Linear     | 0.93 | 1.19 | 0.863 |
| Final | Linear     | 1.79 | 2.19 | 0.942 |

---

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost gradio plotly networkx openpyxl
```

---

## How to Run

1. Clone the repo and open any notebook in Jupyter or VS Code.
2. Place the required CSV files in the same folder as the notebook (filenames match the `pd.read_csv()` calls inside).
3. Run all cells top to bottom.

For the dashboard:
```bash
jupyter notebook Dashboard/dashboard.ipynb
# Run the cell that calls interface.launch()
```

---

## Author

**Amama** — Roll No. 23F-6014  
FAST NUCES, Chiniot-Faisalabad Campus  
Data Science Course
