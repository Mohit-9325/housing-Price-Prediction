# Housing Price Prediction Case Study

## Problem Statement
To build a Multiple Linear Regression model that identifies the most significant features influencing real estate valuation and creates a reliable mathematical equation for price forecasting.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, Statsmodels

## Key Workflow & Methodology
* **Data Preprocessing:** Cleaned the raw dataset, performed Exploratory Data Analysis (EDA) to understand distributions, and scaled features using `MinMaxScaler` for normalization.
* **Feature Selection:** Implemented Recursive Feature Elimination (RFE) via Scikit-Learn to eliminate noise and strictly isolate the top 6 most impactful predictors.
* **Model Building:** Constructed an Ordinary Least Squares (OLS) Linear Regression model using `statsmodels`.
* **Statistical Evaluation:** Extracted detailed statistical metrics, including p-values and Variance Inflation Factor (VIF), to verify the absence of multicollinearity and evaluated overall accuracy using the R-squared (`r2_score`) metric.

## Key Insights & Results
* **Core Drivers:** Discovered that a property's Area, Bathrooms, Stories, Air Conditioning, Parking, and Preferred Area are the primary drivers of its market price.
* **Predictive Formula:** Successfully derived a clear, interpretable mathematical formula for business forecasting:

$$Price=0.10+(0.35\times area)+(0.20\times bathrooms)+(0.19\times stories)+(0.10\times airconditioning)+(0.10\times parking)+(0.11\times prefarea)$$g.
