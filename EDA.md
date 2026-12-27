# Exploratory Data Analysis – Telecom Customer Churn

## 1. Categorical Feature Overview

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

### C. Account and Billing Preferences

- **Contract:** Month-to-month contracts (3,875) are the most common, followed by two-year (1,685) and one-year contracts (1,472).
- **PaperlessBilling:** 4,168 customers use paperless billing, compared to 2,864 who do not.
- **PaymentMethod:** Electronic check (2,365) is the most frequently used payment method, followed by mailed check (1,604), bank transfer (1,542), and credit card (1,521).

### Initial Observations

- Gender distribution is relatively balanced.
- A majority of customers do not have dependents.
- Month-to-month contracts represent the largest contract category.
- Electronic check is the most frequently used payment method.
- Several internet-related service features contain a separate *No internet service* category, which is important to preserve during analysis.

These observations describe the overall customer composition. Further analysis investigates how these characteristics relate to customer churn.

## 2. Churn Class Distribution

The target variable exhibits an imbalance between the two classes:

- **Non-Churners:** 73.42%
- **Churners:** 26.58%

This indicates that the dataset contains a considerably higher proportion of non-churning customers than churning customers.

The impact of class imbalance will be investigated during the data preprocessing stage by developing two separate pipelines:

- **Pipeline 1:** Retains the original class distribution without applying any resampling technique.
- **Pipeline 2:** Incorporates an upsampling technique to improve the representation of the minority class.

Both pipelines will be evaluated and compared to understand the impact of upsampling on model performance.

## 3. Categorical Features vs Customer Churn

The categorical features were analysed against the target variable, `Churn`, to understand how customer characteristics, subscribed services, and account preferences relate to customer attrition.

### Key Observations

**A. Customer Demographics**

- Gender does not show any substantial difference in churn counts between male and female customers.
- Customers without a partner or dependents appear more frequently among churners.

**B. Senior Citizen Status**

Senior citizens account for a relatively higher proportion of churn cases compared to non-senior citizens, despite representing a smaller segment of the customer base.

**C. Phone and Internet Services**

- Phone service and multiple-line subscriptions do not show an immediately noticeable difference in churn counts.
- Fiber optic internet customers account for a considerable proportion of churners.
- Customers without Online Security or Tech Support have noticeably higher churn counts than customers subscribed to these services.
- Online Backup and Device Protection also show differences in churn counts across subscription categories.

**D. Streaming Services**

Streaming TV and Streaming Movies show relatively similar churn patterns across their respective subscription categories.

**E. Contract and Billing Preferences**

- Month-to-month contract customers account for the largest number of churners.
- Customers with one-year and two-year contracts show considerably lower churn counts.
- Paperless billing customers account for a higher number of churners.
- Electronic check users have a noticeably higher churn count compared to customers using other payment methods.

**F. Customer Tenure**

- Customers with 1–12 months of tenure account for the highest number of churners.
- Churn counts decrease progressively across the longer tenure groups.
- Customers with 61–72 months of tenure show comparatively fewer churn cases.

### Initial Findings

The categorical analysis highlights contract type, tenure, internet service, payment method, and certain additional internet services as potentially important features for understanding customer churn.

These observations will be investigated further during subsequent analyses. Since the comparisons above are based primarily on customer counts, they do not necessarily represent the churn rate within each category.

## 4. Correlation Analysis – Numerical Features

A Pearson correlation analysis was performed to examine the linear relationships between the numerical features: `tenure`, `MonthlyCharges`, and `TotalCharges`.

### Key Observations

- **Tenure and TotalCharges (0.83):** A strong positive correlation was observed. However, this is an expected relationship rather than a particularly significant or surprising finding, since customers with longer tenures generally accumulate higher total charges over more billing periods. It is therefore a natural outcome of how these two features are related.

- **MonthlyCharges and TotalCharges (0.65):** A moderately strong positive correlation was identified, suggesting that higher monthly charges are generally associated with higher accumulated total charges.

- **Tenure and MonthlyCharges (0.25):** A relatively weak positive correlation was observed, indicating a limited linear relationship between these two features.

### Initial Findings

`tenure` and `TotalCharges` exhibit the strongest correlation among the numerical features, which was expected. Their relationship will be examined further during multivariate analysis.


![Heatmap Image](./images/Correlation_heatmap.png)

## 5. Numerical Features vs Customer Churn

### A. Tenure vs Customer Churn

The boxplot reveals a noticeable difference in tenure distributions between churners and non-churners.

- **Non-Churning Customers:** Have a considerably higher median tenure of approximately 38 months.
- **Churning Customers:** Have a much lower median tenure of approximately 10 months, with most customers concentrated in the lower tenure range.

This suggests that customers with shorter tenures exhibit a higher tendency to churn, while longer-tenured customers generally demonstrate greater retention.

A few long-tenured customers are also observed among the churners, indicating that churn is not exclusive to newly acquired customers.

### B. MonthlyCharges vs Customer Churn

The numerical summary reveals noticeable differences in monthly charges between churners and non-churners.

- **Mean Monthly Charges:** Churning customers have a higher average monthly charge (74.44) compared to non-churning customers (61.31).
- **Median Monthly Charges:** The median is also higher among churners (79.65) than non-churners (64.45).
- **First Quartile:** The first quartile for churners (56.15) is considerably higher than that of non-churners (25.10).

These observations suggest that customers with higher monthly charges exhibit a greater tendency to churn. However, the distributions overlap, indicating that monthly charges alone cannot explain customer churn.

### C. TotalCharges vs Customer Churn

Churning customers exhibit considerably lower mean and median total charges compared to non-churning customers.

However, this observation is largely expected given the shorter tenure of churning customers. Since `TotalCharges` represents accumulated charges over the subscription period, customers with shorter tenures generally accumulate lower total charges.

Therefore, this finding is closely related to the previously observed relationship between `tenure` and `Churn`, rather than an entirely independent observation.

## 6. Multivariate Analysis

Multivariate analysis was performed to investigate how combinations of selected features relate to customer churn.

### A. Contract Type and Tenure vs Customer Churn

The relationship between contract type, customer tenure, and churn was analysed to understand how contractual commitments and customer retention duration jointly relate to churn behaviour.

**Note:** Churn rates are expressed as proportions (ranging from 0 to 1) rather than percentages. For example, a churn rate of 0.51 represents 51% of customers churning within a particular group.

### Key Observations

- **Contract Type:** Month-to-month customers consistently exhibit higher churn rates than customers on one-year or two-year contracts across all tenure groups.
- **Month-to-month Contracts:** Churn rates generally decline with increasing tenure, from 0.51 in the 1–12 month group to 0.22 in the 61–72 month group.
- **One-year Contracts:** Churn rates remain relatively stable across tenure groups, ranging from 0.08 to 0.14.
- **Two-year Contracts:** These customers exhibit the lowest churn rates across all tenure groups, with observed rates remaining below 

![TenureGroup_Contract vs Churn](./images/TenureGroup_ContractVchurn.png)


**Initial Findings**

Contract type appears to have a strong relationship with customer churn. Month-to-month customers, particularly those with shorter tenures, exhibit considerably higher churn rates. In contrast, customers with longer contractual commitments demonstrate substantially lower churn rates.

The combined analysis suggests that contract type and tenure provide useful information for understanding customer churn. However, these observations indicate associations rather than causal relationships, and combinations with relatively few customers should be interpreted cautiously.

### B. Internet Service and Monthly Charges vs Customer Churn

The relationship between internet service type, monthly charges, and customer churn was analysed to understand how service categories and their associated charges relate to churn behaviour.

**Key Observations**

- **Internet Service:** Fiber optic customers exhibit the highest churn rate (0.4189), followed by DSL customers (0.1900). Customers without internet service have the lowest churn rate (0.0743).
- **Monthly Charges:** Fiber optic customers have considerably higher monthly charges than DSL customers and those without internet service.
- **Within-category Comparison:** Interestingly, churners exhibit lower median monthly charges than non-churners across all three internet service categories.
- **DSL Customers:** The median monthly charge is 60.20 for non-churners and 49.08 for churners.
- **Fiber optic Customers:** The corresponding medians are 93.93 and 88.13, respectively.
- **No Internet Service:** Both groups have nearly identical median monthly charges (21.13 and 20.37).

**Initial Findings**

Fiber optic customers demonstrate the highest churn rate and also have the highest monthly charges. However, within each internet service category, churners have lower median monthly charges than non-churners.

This indicates that the relationship between monthly charges and customer churn varies when customers are examined within their respective internet service categories. The observed differences represent associations and should not be interpreted as evidence of causation.


### C. Senior Citizen Status and Contract Type vs Customer Churn

The relationship between Senior Citizen status, contract type, and customer churn was analysed to investigate whether churn behaviour across different contract types varies between senior and non-senior customers.

**Key Observations**

- **Contract Type:** Month-to-month customers exhibit the highest churn rates across both Senior Citizen groups. One-year and two-year contract customers demonstrate considerably lower churn rates.
- **Senior Citizen Status:** Senior citizens consistently exhibit higher churn rates than non-senior citizens across all three contract types.
- **Month-to-month Contracts:** Senior citizens have a churn rate of 0.55, compared to 0.40 among non-senior citizens. This is the highest churn rate observed across all six combinations.
- **Longer Contracts:** Churn rates are considerably lower among customers with one-year and two-year contracts, irrespective of Senior Citizen status.
- **Lowest Churn:** Non-senior citizens with two-year contracts exhibit the lowest churn rate (0.03), closely followed by senior citizens with two-year contracts (0.04).

**Initial Findings**

Contract type appears to have a strong relationship with customer churn, with longer contractual commitments associated with lower churn rates. Additionally, senior citizens exhibit consistently higher churn rates than non-senior citizens within each contract category.

The combined analysis suggests that senior citizens on month-to-month contracts represent a customer segment with particularly high churn incidence.

However, combinations with relatively few churn cases, particularly senior citizens with two-year contracts, should be interpreted cautiously. These observations indicate associations rather than causal relationships.


![SeniorCitizen_Contract v Churn](./images/Seniorcitizen_ContractVchrun.png)


### D. Payment Method and Contract Type vs Customer Churn

The relationship between payment method, contract type, and customer churn was analysed to investigate how payment preferences and contractual commitments jointly relate to churn behaviour.

**Key Observations**

- **Contract Type:** Across all payment methods, month-to-month customers consistently exhibit the highest churn rates, followed by one-year and two-year contract customers.
- **Payment Method:** Electronic check users exhibit higher churn rates than customers using other payment methods across all three contract types.
- **Highest Churn:** Customers using electronic checks with month-to-month contracts exhibit the highest churn rate (0.54).
- **Electronic Check Users:** Even among customers with longer contractual commitments, electronic check users demonstrate comparatively higher churn rates, with rates of 0.18 for one-year contracts and 0.08 for two-year contracts.
- **Automatic Payments:** Customers using automatic bank transfers and credit cards exhibit relatively similar and lower churn rates compared to electronic check users across all contract types.
- **Lowest Churn:** Customers using mailed checks with two-year contracts exhibit the lowest observed churn rate (0.01).

**Initial Findings**

Contract type and payment method both appear to have strong relationships with customer churn. Month-to-month contracts consistently exhibit higher churn rates, while electronic check users demonstrate comparatively higher churn rates irrespective of contract duration.

The combined analysis identifies customers using electronic checks with month-to-month contracts as a particularly high-churn segment. In contrast, customers with longer contractual commitments and payment methods other than electronic checks generally exhibit lower churn rates.

These observations indicate associations rather than causal relationships. Combinations with relatively few churn cases should also be interpreted cautiously.


![PayementMethod_Contract v Churn](./images/PaymentMethod_ContractVchurn.png)


### E. Online Security and Tech Support vs Customer Churn

The relationship between Online Security, Tech Support, and customer churn was analysed to investigate how the availability of these additional services jointly relates to churn behaviour.

**Key Observations**

- **Neither Service:** Customers without Online Security and Tech Support exhibit the highest churn rate (0.49), with nearly half of the customers in this group churning.
- **One Service:** Customers subscribing to only one of these services exhibit relatively similar churn rates, with 0.22 for customers having Tech Support and 0.21 for customers having Online Security.
- **Both Services:** Customers subscribing to both Online Security and Tech Support exhibit a considerably lower churn rate (0.09).
- **No Internet Service:** Customers without internet service demonstrate a churn rate of 0.07, the lowest among all combinations.

**Initial Findings**

Customers without Online Security and Tech Support demonstrate substantially higher churn rates than those subscribing to both services. Having either one of these services is also associated with lower churn rates compared to having neither.

These observations suggest that Online Security and Tech Support, particularly when considered together, provide useful information for understanding customer churn. However, the observed relationships indicate associations rather than causal effects.

![TechSupport_OnlineScurity vs Churn](./images/OnlineSec_TechSupportVchurn.png)



### F. Partner and Dependents vs Customer Churn

The relationship between partner status, dependent status, and customer churn was analysed to understand how family-related characteristics jointly relate to churn behaviour.

**Key Observations**

- **Neither Partner nor Dependents:** Customers without a partner and dependents exhibit the highest churn rate (0.34).
- **Dependents:** Customers with dependents exhibit lower churn rates than those without dependents, irrespective of their partner status.
- **Partner Status:** Customers having a partner demonstrate lower churn rates than those without a partner across both dependent categories.
- **Lowest Churn:** Customers having both a partner and dependents exhibit the lowest churn rate (0.14).

**Initial Findings**

Customers without a partner or dependents demonstrate comparatively higher churn rates. In contrast, customers having both a partner and dependents exhibit the lowest churn rate.

The combined analysis suggests that partner and dependent status provide useful information for understanding customer churn. However, these observations indicate associations rather than causal relationships.

![Partner_Dependent vs Churn](./images/Partner_DependentVchurn.png)


### G. Tenure, Monthly Charges and Customer Churn

The combined analysis of tenure and monthly charges reveals the following patterns:

- **Higher churn among newer customers:** Customers with shorter tenure generally exhibit higher churn rates across monthly charge groups.
- **Monthly charges and churn:** Within most tenure groups, higher monthly charges are associated with higher churn rates. This pattern is particularly evident among customers with shorter tenure.
- **Interaction between tenure and monthly charges:** The association between monthly charges and churn varies across tenure groups. Customers with short tenure and high monthly charges exhibit the highest churn rate (0.76), while the rate is considerably lower among long-tenure customers in the same charge group (0.12).
- **Higher charges among long-tenure customers:** Even among customers with 61–72 months of tenure, the high monthly charge group shows a relatively higher churn rate than the other charge groups.

Overall, shorter tenure and higher monthly charges, particularly when occurring together, are associated with greater customer churn. These findings indicate that the relationship between monthly charges and churn should be considered alongside customer tenure rather than in isolation.

![Tenure_MonthlyCharges vs Churn](./images/Tenure_MonthlyChargesVchurn.png)