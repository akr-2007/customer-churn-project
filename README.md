# Customer Churn Intelligence System

### Predicting Customer Churn and Segmenting Customers using Random Forest & K-Means Clustering

## Overview

Customer retention is a key business challenge in subscription-based industries. This project develops an end-to-end machine learning solution that predicts customer churn and segments customers into meaningful groups to support targeted retention strategies.

Using the Telco Customer Churn dataset, the project combines supervised and unsupervised machine learning techniques to identify at-risk customers and uncover behavioral patterns within the customer base.

---

## Problem Statement

Customer churn leads to significant revenue loss for businesses. Identifying customers who are likely to leave and understanding their characteristics can help organizations implement proactive retention strategies.

This project aims to:

* Predict whether a customer is likely to churn.
* Identify the most influential factors affecting churn.
* Segment customers based on behavioral and financial characteristics.
* Generate actionable business insights for customer retention.

---

## Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer demographic information, subscription details, billing information, tenure, service usage, and churn status.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

### Machine Learning Algorithms

* Random Forest Classifier
* K-Means Clustering

---

## Project Workflow

### 1. Data Preprocessing

* Loaded customer churn dataset.
* Converted Total Charges to numeric format.
* Handled missing values using median imputation.
* Removed irrelevant columns.
* Encoded categorical variables using binary and one-hot encoding.

### 2. Exploratory Data Analysis (EDA)

Performed extensive visual analysis to understand churn patterns.

Key analyses included:

* Overall churn distribution
* Contract type vs churn
* Payment method vs churn
* Internet service usage vs churn
* Monthly charges distribution
* Tenure distribution
* Total charges distribution

---

### 3. Churn Prediction Model

A Random Forest Classifier was trained using:

* 300 Decision Trees
* Maximum Depth = 10
* Balanced Class Weights

Train-Test Split:

* Training Data: 80%
* Testing Data: 20%

---

## Model Performance

| Metric                  | Score |
| ----------------------- | ----- |
| Accuracy                | 78%   |
| ROC-AUC                 | 0.85  |
| Precision (Churn Class) | 56%   |
| Recall (Churn Class)    | 74%   |
| F1-Score (Churn Class)  | 63%   |

### Interpretation

* The model correctly classifies approximately 78% of customers.
* ROC-AUC of 0.85 indicates strong discrimination between churners and non-churners.
* Recall of 74% demonstrates the model's ability to identify most customers at risk of leaving.
* This makes the model suitable for customer retention initiatives where detecting potential churners is a priority.

---

## Feature Importance Analysis

Random Forest feature importance was used to identify the strongest churn predictors.

Major influencing factors include:

* Contract Type
* Customer Tenure
* Monthly Charges
* Total Charges
* Service Subscription Patterns

These insights help businesses understand the key drivers behind customer attrition.

---

## Customer Segmentation

To gain deeper customer insights, predicted churn probabilities were combined with customer financial and behavioral attributes.

### Segmentation Features

* Monthly Charges
* Tenure Months
* Total Charges
* Predicted Churn Probability

### Methodology

* Standardized features using StandardScaler.
* Applied K-Means Clustering.
* Used the Elbow Method to determine the optimal number of clusters.
* Generated 3 customer segments.

---

## Business Value

This solution can help organizations:

* Identify high-risk customers before they churn.
* Prioritize retention campaigns.
* Improve customer lifetime value.
* Create targeted marketing strategies.
* Allocate resources more effectively.

By combining churn prediction and customer segmentation, businesses gain both predictive and behavioral insights into their customer base.

---

## Visualizations

The project includes:

* Churn Distribution Analysis
* ROC Curve (AUC = 0.85)
* Feature Importance Plot
* Elbow Method Plot
* Customer Segmentation Pairplot
* 3D Cluster Visualization

---

## Future Improvements

* Hyperparameter tuning using GridSearchCV.
* Comparison with XGBoost and LightGBM.
* Deployment using Streamlit.
* Real-time churn prediction API.
* SHAP-based model explainability.
* Advanced customer profiling dashboards.

---

## Conclusion

This project demonstrates a complete machine learning workflow, from data preprocessing and exploratory analysis to predictive modeling and customer segmentation.

The hybrid approach of combining Random Forest Classification with K-Means Clustering enables both churn prediction and customer intelligence, providing actionable insights that support data-driven business decisions and customer retention strategies.
