# Task 3: Telecom Customer Churn & Retention Analysis

## 🎯 Business Problem & Goal

Telecom and subscription providers lose recurring revenue when customers cancel early, especially before long-term loyalty is established. Using the Telco Customer Churn dataset (`telco_customer_churn.csv`, 7,043 customer records), this project analyzes customer retention behavior and churn probability across tenure cohorts, contract types, internet service tiers, tech support, and payment methods[cite: 1, 2, 7].

The goal is to establish a baseline churn rate, track retention across tenure cohorts from `0-12m` through `61-72m`, pinpoint high-risk customer segments, and present an interactive dark-themed Power BI dashboard (`#0E141B`) with strategic retention recommendations[cite: 1, 2, 3, 5].

---

## 💡 5 Executive Takeaways

1. **Overall Churn & Retention Baseline:** Across the 7,043 customers analyzed, overall churn stands at **26.54%** (`2K` churned customers) against a **73.46%** retention rate (`7K` total customers) and an average monthly charge of **$64.76**[cite: 1, 2, 5].
2. **Month-to-Month Contracts Drive Early Risk:** Month-to-month customers experience the steepest churn—reaching **51.35%** in the `0-12m` tenure cohort—whereas `One year` and `Two year` contracts maintain much lower churn rates and stronger multi-year retention[cite: 5].
3. **Early Tenure Is Critical:** Customers in their first year (`0-12m`) face the highest churn exposure before stabilizing as tenure progresses toward `61-72m`[cite: 5].
4. **Service Tier & Support Matter:** Evaluating churn across `InternetService` tiers (such as `Fiber optic`, `DSL`, and `No` internet service) and support/payment attributes helps isolate segments paying higher monthly charges that are more vulnerable to leaving[cite: 2, 5, 6, 7].
5. **Targeted Retention Focus:** Prioritizing onboarding and contract-upgrade incentives for new `Month-to-month` and high-risk service/payment segments offers the clearest lever to lift long-term retention.

---

## 📂 Deliverables & Repository Links

* **Power BI Dashboard (`.pbix`):** [Telco Customer Churn.pbix](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_3/Telco%20Customer%20Churn.pbix)[cite: 8]
* **Dashboard Preview (`.png`):** [Screenshot (1621).png](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_3/Screenshot%20(1621).png)[cite: 8]

---

## 🛠️ Tech Stack & Key Terminologies

### Tools & Environment
* **Power BI Desktop:** Data modeling, DAX measures, conditional formatting heatmap matrix, retention curve line chart, service-tier chart, and interactive slicer filtering on a `#0E141B` dark canvas[cite: 1, 2, 3, 5, 7].
* **Dataset & Data Prep:** `telco_customer_churn.csv` (7,043 records) with data cleaning, cohort grouping, and sort-order configuration; Python (Pandas, Plotly) and Excel are also standard companions in the workflow[cite: 1, 2].

### Key Terminologies & Measures
* **Churn Rate %:** Percentage of total customers who churned (`Churned Customers / Total Customers`), reported at **26.54%** overall[cite: 2, 5].
* **Retention Rate %:** Share of customers retained, reported at **73.46%** overall and tracked across tenure cohorts by contract type[cite: 2, 5].
* **Tenure Cohort & Cohort Sort:** Customer lifetime grouped into monthly brackets (`0-12m`, `13-24m`, `25-36m`, `37-48m`, `49-60m`, `61-72m`) using a dedicated sort column (`Cohort Sort`) so visuals display in chronological order[cite: 2, 5].
* **Contract & Risk Dimensions:** Contract commitment (`Month-to-month`, `One year`, `Two year`), `InternetService` (`Fiber optic`, `DSL`, `No`), `TechSupport`, and `PaymentMethod` used to segment churn risk and filter the report[cite: 2, 5, 6, 7].
* **Churn Heatmap Gradient:** Color-coded matrix cells highlighting low-to-high churn intensity from green (`#065F46`) through amber (`#B45309`) to red (`#B91C1C`)[cite: 2].
