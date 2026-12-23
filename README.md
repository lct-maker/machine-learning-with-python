# Machine Learning with Python

## Overview

A collection of four Python projects demonstrating
the application of data analytics, statistical
modeling and machine learning to business problems.

The projects cover the analytical workflow from
raw data preparation and exploratory analysis to
supervised and unsupervised machine learning.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Project 1: Data Cleaning and Preprocessing

[View Project](Luke_Tollenaar%20%281%29.ipynb)

Developed a data cleaning workflow for a fictional
outdoor equipment retailer.

### Techniques
- Missing-value treatment and median imputation
- Outlier identification
- Duplicate removal
- Data type conversion
- Product code validation
- Feature engineering
- Data aggregation

### Results
- Cleaned 198 original records into 180 orders
- Calculated revenue, return rates and delivery metrics
- Identified an overall product return rate of 10%

## Project 2: Exploratory Data Analysis

[View Project](Luke_Tollenaar_PJ2%20%281%29.html)

Analyzed a bike retailer's dataset containing 113,036
sales records and 15 original variables.

Developed 12 analytical visualizations addressing
business questions related to customer demographics,
revenue, profitability and product performance.

### Techniques
- Exploratory data analysis
- Correlation analysis
- Histograms and boxplots
- Scatterplots and regression plots
- Time-series visualizations
- Pivot tables and data aggregation
- Correlation heatmaps

## Project 3: Customer Segmentation and Churn Prediction

[View Project](BANA308_Project3_Luke_Tollenaar%20%281%29.html)

Applied supervised and unsupervised machine learning
to a simulated telecommunications dataset containing
1,200 customer records.

### Unsupervised Learning
- K-means clustering
- StandardScaler feature standardization
- Elbow method for cluster selection
- Customer segmentation and centroid interpretation

### Supervised Learning
- Decision tree classification
- Confusion matrix analysis
- Feature importance
- Customer churn probability prediction
- Model depth comparison

### Results

| Metric | Result |
|---|---:|
| Customer segments | 3 |
| Baseline accuracy | 71.25% |
| Decision tree training accuracy | 78.75% |
| Improvement over baseline | 7.50 percentage points |

Monthly charges and customer support calls were
the most important features in the depth-2
decision tree.

Classification accuracy was measured on the
training dataset, not an independent test set.

## Project 4: Electricity Bill Prediction

[View Project](BANA308_Project4_Regression%20%281%29.html)

Developed a multiple linear regression model to
predict monthly household electricity bills using
1,200 observations.

### Techniques
- One-hot encoding
- Train-test splitting (70/30)
- Variance inflation factor (VIF)
- Multicollinearity analysis
- Feature selection
- Ordinary least squares regression
- Statistical significance testing
- Five-fold cross-validation
- Out-of-sample model evaluation

### Results

| Evaluation Metric | Result |
|---|---:|
| Cross-validation R-squared | 0.7897 |
| Cross-validation RMSE | $21.41 |
| Test R-squared | 0.7966 |
| Test RMSE | $21.47 |

The final model uses home size, number of residents
and pool ownership to predict electricity bills.

## Technical Skills Demonstrated

- Data preprocessing and feature engineering
- Exploratory data analysis
- Supervised learning
- Unsupervised learning
- Classification and regression
- Model evaluation and validation
- Statistical analysis
- Business-oriented interpretation

## Academic Context

- University of Delaware
- BANA308 - Machine Learning with Python
- Fall 2026
