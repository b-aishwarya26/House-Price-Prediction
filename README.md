🏡 Surprise Housing Price Prediction

📌 Project Overview

This project develops a supervised machine learning model to predict residential property prices. It is designed to support Surprise Housing’s expansion into the Australian real estate market by providing accurate and interpretable property valuations.

🎯 Problem Statement

Predict the SalePrice of residential properties using structured housing data.
The goals are to:

Minimize predictive error on unseen data

Identify the most influential variables

Provide interpretable insights for investment decisions

📂 Dataset

Train Data: Housing-project-train-data.csv

Test Data: Hosuing-project-test-data.csv

Features: Mix of numerical and categorical variables (~81+ columns)
Target: SalePrice

⚙️ Data Preprocessing

Missing value imputation

One-hot encoding for categorical variables

Standard scaling for numeric features

Train-test split for validation

Data leakage prevention via pipelines

🔎 Exploratory Data Analysis (EDA)

Distribution analysis of SalePrice

Correlation heatmaps

Feature-target scatter/box plots

Outlier review

🛠️ Feature Engineering

Log transformations for skewed data

Ratio & interaction features

Polynomial terms where beneficial

🤖 Models Used

Linear Regression

Ridge Regression

Lasso Regression

ElasticNet

Random Forest Regressor

📌 Hyperparameter tuning with GridSearchCV

📊 Evaluation Metrics

MSE (Mean Squared Error)

RMSE (Root Mean Squared Error)

R² Score

🌟 Key Insights

Overall Quality, Living Area, Neighborhood, Garage Capacity are the most important drivers of price.

Linear models → reveal directional impact (positive/negative).

Random Forest → captures nonlinearities & feature interactions.

💼 Business Implications

Deal Screening: Identify undervalued properties

Bid Discipline: Avoid overpaying

Market Entry: Select profitable suburbs

Renovation Strategy: Assess upgrades impact

Portfolio Forecasting: Predict aggregate deal values

🚀 Future Work

Incorporate spatial/geographic features

Use gradient boosting models (XGBoost, LightGBM, CatBoost)

Quantile regression for uncertainty estimation

Stronger validation with nested CV

Deploy as a prediction API with monitoring
