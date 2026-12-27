# Telecom Customer Churn Prediction System

## 1. Introduction

Customer churn in the telecommunications industry extends beyond customers completely discontinuing a service or switching to another provider. It can also occur through changes in subscription preferences, service usage, and spending behaviour.

## 2. Types of Customer Churn

Some common forms of customer churn include:

- **Tariff Plan Churn:** Customers switching to lower-priced tariff plans.
- **Service Churn:** Customers downgrading to smaller service or subscription packages.
- **Product Churn:** Customers switching from postpaid to prepaid services.
- **Usage Churn:** Customers becoming inactive or exhibiting little to no service usage.

## 3. Understanding Customer Behaviour

Such behavioural changes can indicate declining customer engagement, dissatisfaction, or a potential reduction in the customer's long-term value.

## 4. Project Objective

This project focuses on developing a machine learning-based system to identify and predict different forms of customer churn using historical customer data, behavioural patterns, subscription details, and service usage.

The objective is to help telecommunications companies identify customers who are likely to churn, understand potential churn patterns, and take proactive measures to improve customer retention.


## 5. Categorical Feature Overview

The dataset contains several categorical features describing customer demographics, subscribed services, account preferences, and payment details.

An initial examination of their frequency distributions reveals the following:

### A. Customer Demographics
- **Gender:** The dataset has a nearly balanced distribution of male (3,549) and female (3,483) customers.
- **SeniorCitizen:** Represents whether a customer is a senior citizen (0 or 1).
- **Partner:** 3,393 customers have a partner, while 3,639 do not.
- **Dependents:** 2,099 customers have dependents, whereas 4,933 do not.

### B. Services Subscribed
- **PhoneService:** Most customers (6,352) have phone service.
- **MultipleLines:** 2,967 customers have multiple lines, 3,385 do not, and 680 do not have phone service.
- **InternetService:** Fiber optic (3,096) and DSL (2,416) are the two internet service types, while 1,520 customers do not have internet service.
- **OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies:** These features describe the additional internet-related services subscribed to by customers. The dataset also distinguishes customers without internet service.

### C. Account & Billing Preferences
- **Contract:** Month-to-month contracts (3,875) are the most common, followed by two-year (1,685) and one-year contracts (1,472).
- **PaperlessBilling:** 4,168 customers use paperless billing, compared to 2,864 who do not.
- **PaymentMethod:** Electronic check (2,365) is the most frequently used payment method, followed by mailed check (1,604), bank transfer (1,542), and credit card (1,521).

### Initial Observations
- Gender distribution is relatively balanced.
- A majority of customers do not have dependents.
- Month-to-month contracts represent the largest contract category.
- Electronic check is the most frequently used payment method.
- Several internet-related service features contain a separate *No internet service* category, which is important to preserve during analysis.

These observations describe the overall customer composition. Further analysis will investigate how these characteristics relate to customer churn.


### Churn Class Distribution

The target variable exhibits an imbalance between the two classes:

- **Non-Churners:** 73.42%
- **Churners:** 26.58%

This indicates that the dataset contains a considerably higher proportion of non-churning customers than churning customers.

The class imbalance will be addressed during the data preprocessing stage. Upsampling will be considered to increase the representation of the minority class and help the model learn from both classes more effectively.

The appropriate resampling strategy will be evaluated before model training.


We will address class imbalance during the preprocessing stage by developing two separate pipelines:

- **Pipeline 1:** It will retain the original class distribution without applying any resampling technique.
- **Pipeline 2:** This one will incorporate an upsampling technique to improve the representation of the minority class.

And the, both pipelines will be evaluated and compared to understand the impact of upsampling on model performance.


## Categorical Features vs Customer Churn

The categorical features were analysed against the target variable, `Churn`, to understand how customer characteristics, subscribed services, and account preferences relate to customer attrition.

### Key Observations

**1. Customer Demographics**
- Gender does not show any substantial difference in churn counts between male and female customers.
- Customers without a partner or dependents appear more frequently among churners.

**2. Senior Citizen Status:** Senior citizens account for a relatively higher proportion of churn cases compared to non-senior citizens, despite representing a smaller segment of the customer base.

**3. Phone and Internet Services**
- Phone service and multiple-line subscriptions do not show an immediately noticeable difference in churn counts.
- Fiber optic internet customers account for a considerable proportion of churners.
- Customers without Online Security or Tech Support have noticeably higher churn counts than customers subscribed to these services.
- Online Backup and Device Protection also show differences in churn counts across subscription categories.

**4. Streaming Services**
- Streaming TV and Streaming Movies show relatively similar churn patterns across their respective subscription categories.

**5. Contract and Billing Preferences**
- Month-to-month contract customers account for the largest number of churners.
- Customers with one-year and two-year contracts show considerably lower churn counts.
- Paperless billing customers account for a higher number of churners.
- Electronic check users have a noticeably higher churn count compared to customers using other payment methods.

**6. Customer Tenure**
- Customers with 1–12 months of tenure account for the highest number of churners.
- Churn counts decrease progressively across the longer tenure groups.
- Customers with 61–72 months of tenure show comparatively fewer churn cases.

### Initial Findings

The categorical analysis highlights contract type, tenure, internet service, payment method, and certain additional internet services as potentially important features for understanding customer churn.

These observations will be investigated further during subsequent analyses. Since the comparisons above are based primarily on customer counts, they do not necessarily represent the churn rate within each category.



## Correlation Analysis – Numerical Features

A Pearson correlation analysis was performed to examine the linear relationships between the numerical features: `tenure`, `MonthlyCharges`, and `TotalCharges`.

### Key Observations

- **Tenure and TotalCharges (0.83):** A strong positive correlation was observed. However, this is an expected relationship rather than a particularly significant or surprising finding, since customers with longer tenures generally accumulate higher total charges over more billing periods. It is therefore a natural outcome of how these two features are related.

- **MonthlyCharges and TotalCharges (0.65):** A moderately strong positive correlation was identified, suggesting that higher monthly charges are generally associated with higher accumulated total charges.

- **Tenure and MonthlyCharges (0.25):** A relatively weak positive correlation was observed, indicating a limited linear relationship between these two features.

### Initial Findings

`tenure` and `TotalCharges` exhibit the strongest correlation among the numerical features, and that was expected. We'll look at more details while doing the tri/quad variate analysis.


### Tenure vs Customer Churn

The boxplot tells the difference in tenure distributions between churners and non-churners.

- **Non-Churning Customers:** Have a considerably higher median tenure of approximately 38 months.
- **Churning Customers:** Have a much lower median tenure of approximately 10 months, with most customers concentrated in the lower tenure range.

This suggests that customers with shorter tenures exhibit a higher tendency to churn, while longer-tenured customers generally demonstrate greater retention.

A few long-tenured customers are also observed among the churners, indicating that churn is not exclusive to newly acquired customers.


### MonthlyCharges vs Customer Churn

The numerical summary reveals a few noticeable differences in monthly charges between churners and non-churners. A few of those are:

- **Mean Monthly Charges:** Churning customers have a higher average monthly charge (74.44) compared to non-churning customers (61.31).
- **Median Monthly Charges:** The median is also higher among churners (79.65) than non-churners (64.45).
- **First Quartile:** The first quartile for churners (56.15) is considerably higher than that of non-churners (25.10).

These observations suggest that customers with higher monthly charges exhibit a greater tendency to churn. However, the distributions overlap, indicating that monthly charges alone cannot explain customer churn.

### TotalCharges vs Customer Churn

Churning customers exhibit considerably lower mean and median total charges compared to non-churning customers.

However, this observation is largely expected given the shorter tenure of churning customers. Since `TotalCharges` represents accumulated charges over the subscription period, customers with shorter tenures generally accumulate lower total charges.

Therefore, this finding is closely related to the previously observed relationship between `tenure` and `Churn`, rather than an entirely independent observation.