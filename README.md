# Customer Churn Prediction and Customer Segmentation

## Project Overview

Customer retention is a major challenge for subscription-based businesses. This project focuses on predicting customer churn using supervised machine learning and segmenting customers using unsupervised learning techniques.

The project uses the Telco Customer Churn dataset to identify customers at risk of leaving and groups customers into meaningful segments for targeted retention campaigns.

## Objectives

* Predict customer churn with machine learning.
* Identify the most influential factors affecting churn.
* Segment customers based on spending behavior, tenure, and churn probability.
* Generate actionable business insights for customer retention.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

## Project Workflow

### 1. Data Preprocessing

* Loaded Telco Customer Churn dataset.
* Converted Total Charges into numeric format.
* Handled missing values using median imputation.

### 2. Exploratory Data Analysis

* Analyzed churn distribution.
* Studied customer demographics and service usage patterns.
* Visualized relationships between churn and key customer attributes.

### 3. Feature Engineering

* Binary encoding of Yes/No variables.
* Gender encoding.
* One-hot encoding for categorical variables.

### 4. Churn Prediction

* Train-Test Split (80:20).
* Random Forest Classifier implementation.
* Hyperparameter tuning using:

  * 300 Trees
  * Maximum Depth = 10
  * Balanced Class Weights

### 5. Model Evaluation

* Classification Report
* ROC-AUC Score
* 5-Fold Cross Validation
* Feature Importance Analysis

### 6. Customer Segmentation

* Generated churn probability scores using Random Forest.
* Standardized numerical features.
* Applied K-Means Clustering.
* Determined optimal cluster count using the Elbow Method.
* Created 3 customer segments.

### 7. Visualization

* ROC Curve
* Feature Importance Chart
* Elbow Method Graph
* Cluster Pairplots
* 3D Customer Segmentation Visualization

## Business Impact

The solution helps businesses:

* Identify customers likely to churn.
* Prioritize retention campaigns.
* Understand customer behavior patterns.
* Improve customer lifetime value.
* Make data-driven marketing decisions.

## Future Improvements

* Hyperparameter optimization using GridSearchCV.
* Compare multiple classification algorithms.
* Deploy as a web application using Streamlit.
* Build real-time churn prediction pipelines.
* Add SHAP explainability for model interpretation.

## Conclusion

This project demonstrates a complete machine learning pipeline combining predictive analytics and customer segmentation. By integrating churn prediction with clustering techniques, organizations can better understand customer behavior and implement targeted retention strategies.
