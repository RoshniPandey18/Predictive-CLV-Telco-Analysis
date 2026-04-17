# Predictive CLV Modeling for Strategic Retention
**Subtitle:** *Transitioning from Churn Prediction to Revenue-Based Customer Valuation*

---

## 1. Project Overview
In the subscription-based Telco industry, customer acquisition is significantly more expensive than retention. While traditional models focus on **if** a customer will leave (Churn), this project focuses on **what a customer is worth** (Customer Lifetime Value - CLV). 

By engineering CLV as a regression target ($MonthlyCharges \times tenure$), we provide the business with a tool to prioritize high-value retention and optimize marketing spend.

## 2. Business Problem
Losing a high-value, long-term customer is a major financial blow compared to losing a newly acquired, low-tier subscriber.
* **The Goal:** Predict the total historical and future value of a customer using Linear Regression.
* **The Objective:** Identify the key "Value Drivers" that contribute to long-term profitability.

## 3. Data Audit & Integrity
During the initial analysis, 11 rows were identified with missing `TotalCharges`. 
* **Finding:** These represented brand-new customers with a tenure of 0 months. 
* **Action:** These rows were excluded to prevent "Cold Start" bias, ensuring the model learns from established billing patterns.

## 4. Model Performance
I implemented a **Linear Regression** model to predict the continuous CLV target.
* **R² Score:** 0.70 (The model explains 70% of the variance in customer value).
* **Mean Absolute Error (MAE):** \$989.65.

## 5. Mathematical Insights & Value Drivers
The model's coefficients reveal exactly how specific behaviors impact revenue:

* **Primary Value Driver:** **Contract Type** is the strongest predictor. A Two-Year contract increases predicted CLV by **\$2,034** compared to Month-to-Month plans.
* **Monthly Charges:** For every \$1 increase in the monthly bill, the predicted CLV increases by approximately **\$72**, confirming that retention over the full 72-month lifecycle is the primary goal.
* **The Fiber Optic Warning:** Despite being a premium service, Fiber Optic has a negative coefficient (**-\$993**), indicating high churn instability in this segment.

## 6. Strategic Recommendations
Based on the data, I recommend the following three-pillar strategy:
1. **Retention over Pricing:** Focus on "Tenure-extending" activities. Keeping a customer for one additional year is 10x more valuable than a \$5 monthly price increase.
2. **Fiber Optic Stabilization:** Implement a "Concierge Tech Support" program for Fiber Optic users. Since Tech Support is a positive value driver, bundling it can mitigate the high churn risk identified in this segment.
3. **Incentivize Auto-Pay:** Customers using Electronic Checks have a lower CLV (**-\$479**). Transitioning these users to "Automatic Credit Card" payments will stabilize long-term revenue.

---
