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
| 06 | [Supervised Regression Comparison](./06-supervised-regression-comparison) | Regression | Comparing 6 algorithms, GridSearchCV, model selection by cross-validation, bootstrap uncertainty | Pandas, scikit-learn, Matplotlib |
| 07 | [Supervised Classification Comparison](./07-supervised-classification-comparison) | Classification | Comparing 7 algorithms, GridSearchCV, threshold analysis, ROC-AUC, bootstrap uncertainty | Pandas, scikit-learn, Matplotlib |

## Project Summaries

### 01. Training Center Management System
A console-based system for managing trainees, courses, enrollment, attendance, and scores. It includes input validation, custom exceptions, JSON save/load, NumPy-based course statistics, certificate eligibility rules, per-trainee and per-course reports, and unit tests.

### 02. Credit Risk: Exploratory Data Analysis
An analyst-style investigation of the Kaggle *Credit Risk Dataset*, which contains simulated credit bureau data. The central question is which borrower and loan characteristics are linked to default. The notebook documents the quality issues found (missing values, duplicate rows, impossible ages and employment lengths) and the reasoning behind each cleaning decision.

### 03 to 07. Customer Spending Challenge
Projects 03 to 07 are five tasks on the **same two raw datasets** (stored once in [`data/`](./data)): customer profiles and customer transactions (420 customers). The datasets contain real-world-style quality problems such as mixed date formats, duplicate transactions, invalid values, and inconsistent categories. All five projects use the same prediction setup:

- **Feature window:** June to September 2026
- **Prediction date:** 30 September 2026
- **Target window:** October 2026, used only to build the target

| # | Task | Target |
|---|------|--------|
| 03 | Regression | Net spend in October (SAR) |
| 04 | Binary classification (Logistic Regression) | High spender next month: 1 if October net spend is at least 250 SAR |
| 05 | Random Forest, both regression and classification | Same targets as 03 and 04 |
| 06 | Regression, 6 algorithms compared | Same target as 03 |
| 07 | Classification, 7 algorithms compared | Same target as 04 |

Each notebook cleans the raw data, builds one row per customer from transaction history, and checks for data leakage. Project 05 was assigned to my group (Group 3, Random Forest) and implemented individually. It reuses the data pipeline and train/test splits from 03 and 04 so the models can be compared fairly.

**Projects 06 and 07** complete the supervised-learning assignment. They reuse the same cleaning, feature engineering, and train/test split as 03 to 05, so any difference in results comes from the algorithm and not from the data. Every model is tuned with `GridSearchCV` using cross-validation on the training set only, and the test set is used once. The best model is chosen by cross-validation score, not by test score.

| # | Algorithms compared | Best model (by cross-validation) | Test result |
|---|---------------------|----------------------------------|-------------|
| 06 | Linear Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVR | Random Forest | MAE 197.4 SAR, RMSE 260.2, R² 0.395 |
| 07 | Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVC, Naive Bayes | Logistic Regression (L1) | ROC-AUC 0.767, accuracy 0.667, F1 0.588 |

With only 84 customers in the test set, the top four models in each project are statistically close. Each notebook's conclusion discusses this, which metric favors which model, and the limitations.

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── customer_profiles_challenge.csv
│   └── customer_transactions_challenge.csv
├── 01-python-capstone-training-center/
├── 02-eda-credit-risk/
├── 03-customer-spending-regression/
├── 04-logistic-regression/
├── 05-random-forest/
├── 06-supervised-regression-comparison/
└── 07-supervised-classification-comparison/
```

Projects 03 to 07 read the shared Customer Spending data from `data/`. Projects 01 and 02 keep their own data files in their folders.

## Running the Notebooks

1. Clone the repository:
   ```bash
   git clone https://github.com/Emad404/Building-and-developing-AI-models-bootcamp-Tuwaiq-Academy.git
   cd Building-and-developing-AI-models-bootcamp-Tuwaiq-Academy
   ```
2. Install the dependencies (Python 3.9 or later recommended):
   ```bash
   pip install -r requirements.txt
   ```
3. Open a project folder, launch `jupyter notebook`, and run the notebook from top to bottom. Notebooks for projects 03 to 07 read the shared data with the relative path `../data/`, so keep the folder layout above. Project 06 takes about 7 minutes to run because of its grid searches.

## Author

**Emad Alaskar**
Computer Science, King Saud University
GitHub: [@Emad404](https://github.com/Emad404)
