# Apple-Retail-Sales_Analysis_and_Revenue_Forecasting
Apple Retail Sales Analysis & Revenue Forecasting

An end-to-end data analysis project on Apple product retail sales — combining sales channel, product, and transaction data into a unified dataset, then forecasting future revenue using time series and regression models.

📊 Overview

This project merges three separate Apple retail datasets (sales channels, product/pricing details, and transaction/location info) into a single master dataset, cleans and explores it, then builds forecasting models to project revenue 5 and 10 years into the future.

📁 Files


trail_1.ipynb — Main Jupyter notebook containing all data processing, analysis, and modeling code.
Apple_New_.xlsx — Sales channel data (payment method, customer segment, age group, rating, return status).
Products_and_sales.xlsx — Product-level data (product name, category, storage, color, pricing, units sold, revenue).
Sales_only.xlsx — Transaction data (sale date, year, quarter, month, country, region, city).


🔧 Workflow

1. Preprocessing


Merged all three datasets on sale_id into a master dataframe
Handled missing values (N/A → NaN, imputed with median/mode where appropriate)
Dropped high-missing/noise columns


2. Exploratory Data Analysis (EDA)


Missing value analysis
Correlation heatmaps (before and after cleaning)
Outlier detection via boxplots (revenue, units sold, by segment/category)
Log transformation of revenue to handle skew


3. Encoding


Label-encoded categorical features (sales channel, category, customer segment, payment method, region, age group, return status)


4. Forecasting Models


Holt-Winters Exponential Smoothing — 5-year monthly, quarterly, and yearly revenue forecast (captures trend + seasonality)
Polynomial Regression (degree 2) — 10-year revenue forecast (captures longer-term growth curve)


5. Model Evaluation


Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
Mean Absolute Percentage Error (MAPE)
Actual vs. fitted revenue comparison plot


🛠️ Tools & Libraries


Python: pandas, numpy
Visualization: matplotlib, seaborn, plotly
Machine Learning: scikit-learn (LabelEncoder, PolynomialFeatures, LinearRegression)
Time Series: statsmodels (Holt-Winters Exponential Smoothing)


📈 Key Outputs


master_retail_data.csv — merged raw dataset
master_df_clean.csv — cleaned and encoded dataset ready for modeling
5-year and 10-year revenue forecasts (monthly, quarterly, yearly views)
Forecast accuracy metrics (MAE, RMSE, MAPE)
