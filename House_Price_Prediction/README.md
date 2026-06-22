# House Price Prediction using Linear Regression

## Project Overview

This project builds a Linear Regression model to predict house prices based on various features such as area, number of bedrooms, bathrooms, location, and amenities.

The objective is to understand how different factors influence house prices and develop a machine learning model capable of making price predictions.

---

## Dataset

Dataset: Housing Dataset

The dataset contains information about residential properties including:

- Area
- Bedrooms
- Bathrooms
- Stories
- Parking
- Location features
- Furnishing status

Target Variable:

- Price

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Exploration

Performed:

- Dataset structure analysis
- Statistical summary
- Missing value checking
- Duplicate checking

### 2. Data Preprocessing

Performed:

- Converted categorical variables into numerical format
- Applied one-hot encoding
- Prepared dataset for machine learning

### 3. Exploratory Data Analysis

Analyzed:

- Feature correlation with house prices
- Relationship between area and price
- Impact of facilities on price

### 4. Model Building

Algorithm used:

Linear Regression

Steps:

- Train-test split
- Model training
- Price prediction

### 5. Model Evaluation

Evaluation metrics:

- Mean Squared Error
- Root Mean Squared Error
- R² Score

Model Performance:

R² Score: 0.65

---

## Important Insights

- Bathrooms have the highest positive impact on house prices.
- Air conditioning significantly increases property value.
- Houses in preferred areas have higher prices.
- Unfurnished houses generally have lower predicted prices.
- Location and facilities play an important role in determining price.

---

## Visualizations

The project includes:

- Correlation Heatmap
- Actual vs Predicted Price Plot
- Feature Importance Plot

---

## Project Structure

House_Price_Prediction

│
├── Data
│ └── Housing.csv
│
├── images
│ ├── correlation_heatmap.png
│ ├── actual_vs_predicted.png
│ └── feature_importance.png
│
├── House_Price_Prediction.ipynb
│
└── README.md

---

## Conclusion

The Linear Regression model successfully predicts house prices and provides insights into the factors affecting property values. The project demonstrates the complete machine learning workflow from data preprocessing to model evaluation.
