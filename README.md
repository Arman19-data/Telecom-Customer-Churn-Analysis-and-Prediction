## 📉 Customer Churn Analysis & Prediction (SQL + Power BI + Python + Machine Learning)

## 📊 Dashboard Preview

### Page 1: Churn Analysis Summary
Demographic, geographic, payment/account, and services-level analysis with
slicers for Monthly Charge Range and Marital Status.

![Churn Analysis Summary Dashboard](images/dashboard_summary.png)

### Page 2: Churn Prediction
Profile of the 383 predicted churners among new joiners, plus a
"Customers at Risk" table for proactive retention outreach.

![Churn Prediction Dashboard](images/dashboard_prediction.png)

An end-to-end analytics project for a telecom company covering the full pipeline:
**ETL in SQL Server → interactive Power BI dashboards → ML-based churn prediction.**

## 🎯 Business Problem
The company wanted to understand why customers leave, identify where to focus
retention campaigns, and predict which newly joined customers are likely to churn.

**Goals**
1. Analyze customers at the Demographic, Geographic, Payment/Account, and Services levels
2. Profile churners and identify areas for marketing campaigns
3. Build a method to predict future churners

**Required metrics:** Total Customers, Total Churn & Churn Rate, New Joiners

## 🛠️ Tech Stack
| Layer | Tools |
|---|---|
| Database / ETL | SQL Server (T-SQL), staging → production tables, views |
| Transformation | Power Query (M) |
| Visualization | Power BI, DAX |
| Machine Learning | Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn |

## 📂 Repository Structure
| File | Description |
|---|---|
| `Customer_Data.csv` | Raw dataset: 6,418 customers, 32 attributes |
| `SQL_Queries.sql` | Data exploration, null handling, prod table + Power BI views |
| `Power_Query_and_Measures.md` | Power Query steps and DAX measures |
| `Churn_Prediction_RF.ipynb` | Random Forest model training, evaluation, prediction |
| `Prediction.xlsx` | Model input (`vw_ChurnData`, `vw_JoinData` views) |
| `Predicted.csv` | Output: 383 new joiners predicted to churn |
| `Churn_Analysis_and_prediction_Dashboard.pdf` | Dashboard snapshot (Summary + Prediction pages) |
| `Project_Requirements.pdf` | Project goals and required metrics |

## ⚙️ Methodology

### 1. ETL (SQL Server)
- Loaded raw data into a staging table (`stg_Churn`) and profiled distinct values and category distributions
- Ran a null-check across all 32 columns
- Cleaned nulls with `ISNULL` (e.g., service flags → `'No'`, Internet_Type → `'None'`, Churn_Category/Reason → `'Others'`) and loaded `prod_Churn`
- Created `vw_ChurnData` (Churned + Stayed, for training) and `vw_JoinData` (Joined, for prediction)

### 2. Transformation & Modeling (Power BI)
- Created `Churn Status` (0/1) and `Monthly Charge Range` columns
- Built mapping tables for Age Group and Tenure Group with sort-order columns
- Unpivoted service columns into a `prod_Services` table for service-level analysis
- DAX measures: Total Customers, New Joiners, Total Churn, Churn Rate, Count of Predicted Churners

### 3. Churn Prediction (Python)
- Label-encoded 19 categorical features; target: Stayed = 0, Churned = 1
- 80/20 train-test split, Random Forest (100 trees)
- Scored the 411 new joiners and exported predicted churners to `Predicted.csv`

**Model performance (test set, 1,202 records)**
| Metric | Value |
|---|---|
| Accuracy | **84.4%** |
| Precision (Churn) | 0.80 |
| Recall (Churn) | 0.60 |
| F1 (Churn) | 0.69 |

## 📊 Key Insights
- **6,418 customers, 1,732 churned, overall churn rate 27.0%**, with 411 new joiners
- **Contract:** Month-to-month churn is **46.5%**, vs 11.0% (one year) and 2.7% (two year)
- **Internet type:** Fiber Optic churn is **41.1%**, far above DSL (19.4%)
- **Payment method:** Mailed Check (37.8%) and Bank Withdrawal (34.4%) churn far more than Credit Card (14.8%)
- **Age:** Churn rises with age, reaching **31%** for customers over 50
- **Geography:** Jammu & Kashmir (57.2%) and Assam (38.1%) have the highest churn
- **Reasons:** Competitor-related reasons are the top churn category (**761** customers), followed by Attitude (301) and Dissatisfaction (300)
- **Gender:** Women account for 64% of churned customers
- **Predicted churners:** 383 of the 411 new joiners are flagged, mostly on month-to-month contracts (357)

## 💡 Recommendations
- Offer incentives to move month-to-month customers onto 1- or 2-year contracts
- Investigate Fiber Optic service quality and pricing versus competitors
- Run targeted retention campaigns in high-churn states
- Review the customer-support experience (attitude/dissatisfaction churn)
- Prioritize the "Customers at Risk" list for proactive outreach

## 🚀 How to Run
1. Load `Customer_Data.csv` into SQL Server as `stg_Churn` and run `SQL_Queries.sql`
2. Export the views to Excel (`Prediction.xlsx`) and update the file path in the notebook
3. Run `Churn_Prediction_RF.ipynb` to generate `Predicted.csv`
4. Connect Power BI to `prod_Churn` / `Predicted.csv` and apply the Power Query + DAX steps
