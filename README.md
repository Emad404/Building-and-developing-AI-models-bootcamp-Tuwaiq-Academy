# AI Models Bootcamp Projects | Tuwaiq Academy

Projects from the **Building and Developing AI Models** bootcamp at Tuwaiq Academy. The work progresses from Python fundamentals to exploratory data analysis and supervised machine learning, with each project in its own folder.

## Projects

| # | Project | Type | Key Topics | Tools |
|---|---------|------|------------|-------|
| 01 | [Training Center Management System](./01-python-capstone-training-center) | Python capstone | OOP, validation, custom exceptions, JSON persistence, unit tests | Python, NumPy, Matplotlib |
| 02 | [Credit Risk: Exploratory Data Analysis](./02-eda-credit-risk) | Data analysis | Data quality assessment, cleaning, loan default patterns | Pandas, NumPy, Matplotlib, Seaborn |
| 03 | [Customer Spending Prediction](./03-customer-spending-regression) | Regression | Target engineering, feature engineering, linear regression | Pandas, scikit-learn |
| 04 | [High-Spender Classification](./04-logistic-regression) | Classification | Logistic regression, pipelines, data-leakage checks | Pandas, scikit-learn, Seaborn |
| 05 | [Random Forest: Regression and Classification](./05-random-forest) | Regression and classification | Hyperparameter tuning, cross-validation, threshold selection, leakage audit | Pandas, scikit-learn |

## Project Summaries

### 01. Training Center Management System
A console-based system for managing trainees, courses, enrollment, attendance, and scores. It includes input validation, custom exceptions, JSON save/load, NumPy-based course statistics, certificate eligibility rules, per-trainee and per-course reports, and unit tests.

### 02. Credit Risk: Exploratory Data Analysis
An analyst-style investigation of the Kaggle *Credit Risk Dataset*, which contains simulated credit bureau data. The central question is which borrower and loan characteristics are linked to default. The notebook documents the quality issues found (missing values, duplicate rows, impossible ages and employment lengths) and the reasoning behind each cleaning decision.

### 03 to 05. Customer Spending Challenge
Projects 03, 04, and 05 are three tasks on the **same two raw datasets**: customer profiles and customer transactions (420 customers). The datasets contain real-world-style quality problems such as mixed date formats, duplicate transactions, invalid values, and inconsistent categories. All three projects use the same prediction setup:

- **Feature window:** June to September 2026
- **Prediction date:** 30 September 2026
- **Target window:** October 2026, used only to build the target

| # | Task | Target |
|---|------|--------|
| 03 | Regression | Net spend in October (SAR) |
| 04 | Binary classification (Logistic Regression) | High spender next month: 1 if October net spend is at least 250 SAR |
| 05 | Random Forest, both regression and classification | Same targets as 03 and 04 |

Each notebook cleans the raw data, builds one row per customer from transaction history, and checks for data leakage. Project 05 was assigned to my group (Group 3, Random Forest) and implemented individually. It reuses the data pipeline and train/test splits from 03 and 04 so the models can be compared fairly.

## Repository Structure

```
.
├── README.md
├── 01-python-capstone-training-center/
├── 02-eda-credit-risk/
├── 03-customer-spending-regression/
├── 04-logistic-regression/
└── 05-random-forest/
```

Each project folder contains its notebook and the data files it reads.

## Running the Notebooks

1. Clone the repository:
   ```bash
   git clone https://github.com/Emad404/Building-and-developing-AI-models-bootcamp-Tuwaiq-Academy.git
   cd Building-and-developing-AI-models-bootcamp-Tuwaiq-Academy
   ```
2. Install the dependencies (Python 3.9 or later recommended):
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Open a project folder, launch `jupyter notebook`, and run the notebook from top to bottom. Notebooks read their data files by relative path, so keep each notebook next to its data.

## Author

**Emad Alaskar**
Computer Science, King Saud University
GitHub: [@Emad404](https://github.com/Emad404)
