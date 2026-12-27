# Telecom Customer Churn Prediction System

## 1. Introduction

Customer churn in the telecommunications industry extends beyond customers completely discontinuing a service or switching to another provider. It can also occur through changes in subscription preferences, service usage, and spending behaviour.

### Types of Customer Churn

Some common forms of customer churn include:

- **Tariff Plan Churn:** Customers switching to lower-priced tariff plans.
- **Service Churn:** Customers downgrading to smaller service or subscription packages.
- **Product Churn:** Customers switching from postpaid to prepaid services.
- **Usage Churn:** Customers becoming inactive or exhibiting little to no service usage.

Such behavioural changes can indicate declining customer engagement, dissatisfaction, or a potential reduction in the customer's long-term value.

## 2. Project Objective

This project focuses on developing a machine learning-based system to identify and predict customer churn using historical customer data, behavioural patterns, subscription details, and service usage.

The objective is to help telecommunications companies identify customers who are likely to churn, understand potential churn patterns, and take proactive measures to improve customer retention.

## 3. Dataset Overview

The dataset contains customer-level information covering several aspects of telecommunications services and customer relationships.

The available features can broadly be classified into:

- **Customer Demographics:** Gender, senior citizen status, partner status, and dependents.
- **Subscribed Services:** Phone service, multiple lines, internet service, and additional internet-related services.
- **Account and Billing Preferences:** Contract type, paperless billing, and payment method.
- **Numerical Features:** Customer tenure, monthly charges, and total charges.
- **Target Variable:** Customer churn, indicating whether a customer discontinued the service.

## 4. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the overall customer distribution, identify patterns in customer behaviour, and investigate relationships between different features and customer churn.

The analysis includes:

- Univariate analysis of categorical features.
- Bivariate analysis of categorical and numerical features against customer churn.
- Correlation analysis among numerical features.
- Multivariate analysis to investigate interactions between selected features and customer churn.

For detailed observations, numerical summaries, and visualisations, refer to the [EDA Documentation](EDA.md).

## 5. Class Imbalance

The target variable exhibits an imbalance between the two classes:

- **Non-Churners:** 73.42%
- **Churners:** 26.58%

This indicates that the dataset contains a considerably higher proportion of non-churning customers than churning customers.

The impact of class imbalance will be investigated during preprocessing by developing two separate pipelines:

- **Pipeline 1:** Retains the original class distribution without applying any resampling technique.
- **Pipeline 2:** Incorporates an upsampling technique to improve the representation of the minority class.

Both pipelines will be evaluated and compared to understand the impact of upsampling on model performance.

## 6. Project Workflow

The project follows a structured machine learning workflow:

1. Data Understanding and Exploratory Data Analysis
2. Data Preprocessing and Feature Engineering
3. Handling Class Imbalance
4. Model Development and Training
5. Model Evaluation and Comparison
6. Model Deployment