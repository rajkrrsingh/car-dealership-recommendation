# Car Dealership Recommendation System

## Overview

A machine learning project for predicting used car prices and identifying key factors that influence pricing. The analysis uses a dataset of 426,000 vehicles to provide actionable insights for used car dealerships.

## Business Objective

Help used car dealerships understand customer preferences and price determinants to:
- Optimize inventory decisions
- Provide better value to customers
- Make data-driven pricing recommendations

## Methodology

This project follows the CRISP-DM (Cross-Industry Standard Process for Data Mining) framework.

### Technical Approach

- **Problem Type**: Supervised regression
- **Target Variable**: Vehicle price (continuous)
- **Features**: Year, odometer reading, manufacturer, condition, fuel type, transmission, drive type, vehicle type, paint color, etc.

### Analysis Pipeline

1. **Data Understanding**: Exploratory data analysis, missing value assessment, data quality checks
2. **Data Preparation**: Missing value handling, categorical encoding, feature scaling, polynomial feature engineering
3. **Modeling**: Linear Regression, Ridge Regression, Lasso Regression
4. **Evaluation**: RMSE, MAE, R² metrics with cross-validation

## Dataset

**Explore the Analysis:** Check out the notebook here: [prompt_II.ipynb](prompt_II.ipynb)



**Source**: Kaggle used car dataset

**Size**: 426,880 records

**Features**:
- id, region, price, year, manufacturer, model
- condition, cylinders, fuel, odometer, title_status
- transmission, VIN, drive, size, type, paint_color, state

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

## Setup

1. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Run notebook:
```bash
jupyter notebook prompt_II.ipynb
```

## Project Structure

```
.
├── data/
│   └── vehicles.csv
├── images/
│   ├── crisp.png
│   └── kurt.jpeg
├── prompt_II.ipynb
├── venv/
└── README.md
```

## Models

- **Linear Regression**: Baseline model for linear relationships
- **Ridge Regression**: L2 regularization for multicollinearity handling
- **Lasso Regression**: L1 regularization with feature selection capabilities

## Key Outputs

- Price prediction model
- Feature importance rankings
- Insights on which vehicle characteristics most impact pricing
- Recommendations for dealership inventory optimization

