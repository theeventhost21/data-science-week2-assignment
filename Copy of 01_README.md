 Online Retail Data Science Project

End-to-end data science workflow on the Online Retail dataset (189,484 cleaned rows), covering data preparation, exploratory analysis, and daily sales forecasting.


 Task 1: Data Cleaning & Preparation
Objective
Load the raw Online Retail dataset, clean noisy or invalid records, handle missing values and data types, and produce a reliable dataset (189,484 cleaned rows) ready for analysis and modeling.

 Workflow & Steps Completed
1. Data Loading & Initial Inspection: Loaded the raw dataset and inspected row/column counts, column names, data types, and sample records.
2. Missing Values & Duplicate Handling: Checked missing values across columns, removed or imputed incomplete records where appropriate, and dropped duplicate entries.
3. Invalid & Outlier Record Filtering:* Filtered out invalid transaction quantities, negative/zero prices, or canceled/corrupted entries inconsistent with valid sales.
4. Date & Revenue Formatting: Parsed invoice/transaction timestamps into proper datetime format and computed line-item/transaction revenue fields.
5. Final Dataset Verification: Verified final shape (189,484 rows), zero critical data issues, and clean column types before saving/passing to downstream tasks.

---

 Task 2: Exploratory Data Analysis (EDA)
Objective
Explore patterns, trends, and distributions in the cleaned Online Retail dataset to uncover business insights and guide feature engineering for sales forecasting.

Workflow & Steps Completed
1. Summary Statistics & Distributions: Examined numerical distributions (revenue, quantity, unit price) and summary metrics to understand central tendency and spread.
2. Temporal Sales Trends: Aggregated sales over time (daily/monthly/day-of-week/weekend patterns) to spot seasonality, growth trends, and peak trading days.
3. Customer, Product & Market Breakdown: Analyzed top-performing products, categories, countries/regions, and order volume patterns.
4. Correlation & Relationship Analysis: Checked relationships among numerical variables and time-based sales behavior.
5. Key Insights & Modeling Takeaway: Identified strong day-of-week/weekend effects and recent sales momentum, which directly shaped the lag, rolling, and calendar features used in Task 3.


---

Task 3: Sales Prediction Model Overview
Built a daily sales regression workflow using the cleaned Online Retail dataset (189,484 rows) to predict daily sales.

 Workflow & Steps Completed
1. Loaded and explored the dataset (189,484 rows, 50 columns).
2. Engineered date components (year, month, day, day_of_week, day_name, is_weekend), lag features (sales_lag_1, sales_lag_7, sales_lag_14), and rolling statistics (sales_rolling_mean_*, sales_rolling_std_*) on aggregated daily sales.
3. Encoded categorical day features and handled missing values (115 daily rows with 0 missing values remaining).
4. Split data 80% train (92 rows) and 20% test (23 rows) across 20 features without shuffling.
5. Trained a baseline Linear Regression model.
6. Trained a Random Forest Regressor model.
7. Evaluated both models on the test set using RMSE, MAE, and R2.
8. Visualized Random Forest feature importance (sales_lag_14, day_of_week, sales_rolling_mean_7, is_weekend, day_name_Sunday in top 5).
9. Plotted Actual vs. Predicted values for the Random Forest model.
10. Tuned Random Forest hyperparameters using GridSearchCV with TimeSeriesSplit.
11. Documented model performance, business interpretation, and limitations.

Model Evaluation Results (Test Set)
| Model | RMSE | MAE | R2 |
| :--- | :---: | :---: | :---: |
| Linear Regression (Baseline) | 10575.363002 | 7471.197041 | 0.140664 |
| Random Forest (Default) | 10330.365679 | 7342.627652 | 0.178749 |
| Random Forest (Tuned) | 10238.117515 | 7437.382747 | 0.194598 |

Best Hyperparameters:{'max_depth': None, 'min_samples_leaf': 2, 'min_samples_split': 5, 'n_estimators': 200}

Business Interpretation & Limitations
- Recent 7-to-14-day sales momentum (sales_lag_14, sales_rolling_mean_7) and day-of-week/weekend patterns (day_of_week, is_weekend, day_name_Sunday) help guide inventory planning, staffing, and promotions.
- Daily aggregation with lag/rolling features leaves 115 rows, tree models smooth extreme sales spikes, and external factors like promotions, holidays, or stockouts are not in the dataset.

 Deliverables
- Task 3 Notebook (.ipynb) and exported .pdf
- Master README.md