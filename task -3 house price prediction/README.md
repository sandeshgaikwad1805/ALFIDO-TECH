
#  House Price Prediction Using Machine Learning

# Project Overview

This project focuses on predicting house prices using Machine Learning regression algorithms.

The project uses housing data containing information about property size, building type, zoning classification, construction year, basement area, exterior materials, and overall condition.

The main objective is to analyze housing features, perform Exploratory Data Analysis (EDA), train multiple regression models, and compare their performance to predict house selling prices.

#  Dataset Information

**Dataset Name:** HousePricePrediction.csv

- Total Records: 2,919
- Total Features: 13
- Target Variable: SalePrice
- Problem Type: Supervised Machine Learning (Regression)

The dataset contains 1,460 records with available SalePrice values and 1,459 records without SalePrice values.

Records without target values can be used for generating final predictions.

# Dataset Features

| Feature | Description |
|
| Id | Unique property identification |
| MSSubClass | Building class |
| MSZoning | General zoning classification |
| LotArea | Lot size |
| LotConfig | Lot configuration |
| BldgType | Type of building |
| OverallCond | Overall condition of the property |
| YearBuilt | Original construction year |
| YearRemodAdd | Remodeling year |
| Exterior1st | Exterior covering material |
| BsmtFinSF2 | Type 2 finished basement area |
| TotalBsmtSF | Total basement area |
| SalePrice | Selling price of the house (Target) |

# Project Objectives

- Understand and analyze housing data.
- Perform data cleaning and preprocessing.
- Handle missing values.
- Explore relationships between housing features and selling prices.
- Perform Exploratory Data Analysis.
- Build multiple Machine Learning regression models.
- Compare model performance using evaluation metrics.
- Predict house selling prices.

# Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn


# Exploratory Data Analysis (EDA)

The following visualizations can be performed:

1. SalePrice Distribution using Histogram.
2. SalePrice Outlier Detection using Box Plot.
3. LotArea vs SalePrice using Scatter Plot.
4. Correlation Heatmap.
5. Average SalePrice by Building Type.
6. SalePrice vs Overall Condition.
7. SalePrice vs Year Built.
8. Total Basement Area vs SalePrice.

# Machine Learning Models

The following regression algorithms are implemented:

1. Linear Regression
2. Decision Tree Regressor


# Project Structure

House-Price-Prediction/
│
├── HousePricePrediction.csv
│
├── House_Price_Prediction.ipynb
│
├── README.md
│
└── requirements.txt



# Future Improvements

- Perform hyperparameter tuning.
- Improve prediction accuracy through feature engineering.
- Develop an interactive prediction application using Streamlit.
- Experiment with additional regression algorithms.
- Generate predictions for unlabeled test records.


# Conclusion

This project demonstrates the application of Machine Learning regression algorithms to house price prediction.

It provides practical experience in data preprocessing, exploratory data analysis, feature engineering, regression modeling, and model evaluation.
