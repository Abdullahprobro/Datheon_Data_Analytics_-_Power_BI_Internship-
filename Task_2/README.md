## Task 2: Executive Sales & Profitability Dashboard

### Deliverables
- **Power BI Report File:** [Task 2.pbix](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_2/Task%202.pbix)
- **Exported PDF Report:** [Task 2.pdf](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_2/Task%202.pdf)
- **Dashboard Preview 1:** [Screenshot (1583).png](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_2/Screenshot%20(1583).png)
- **Dashboard Preview 2:** [Screenshot (1582).png](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_2/Screenshot%20(1582).png)

### Business Solution & Key Takeaways
- **Centralized Performance Monitoring:** Consolidates sales, profit, margin, order volume, and year-over-year growth into a single executive view so leadership can spot performance shifts immediately.
- **Targeted Filtering & Root-Cause Analysis:** Dynamic slicers for **Date**, **Region**, and **Category** allow stakeholders to isolate specific segments (such as `2018`, `Central`, and `Office Supplies`) and inspect monthly momentum alongside sub-category profit contribution.
- **Chronological Trend Clarity:** Sorting months in true calendar sequence (`Jan`–`Dec`) prevents misreading seasonality or revenue spikes across the year.
- **High-Contrast Executive UI:** Uses a dark theme (`#0E141B`) with transparent visual backgrounds, cyan (`#06B6D4`) and emerald (`#10B981`) highlights, and clean hierarchy to keep focus on numbers rather than chart clutter.

### Technical Implementation & Key Terminologies
- **Star Schema:** Data modeling structure separating transactional events (`Fact_Orders`) from descriptive lookup tables (`Dim_Date`, `Dim_Product`, `Dim_Customer`) for faster calculations and cleaner filtering.
- **Fact Table (`Fact_Orders`):** Stores quantitative transactional metrics and foreign keys (such as sales, profit, discount, quantity, and order/date IDs).
- **Dimension Tables (`Dim_Date`, `Dim_Product`, `Dim_Customer`):** Provide context attributes used for slicing, grouping, and labeling visuals.
- **DAX (Data Analysis Expressions):** Formula language used in Power BI to create custom business calculations and KPI measures.
- **Key Measures:**
  - **`[Total Sales]` & `[Total Profit]`:** Core top-line revenue and bottom-line profit aggregations.
  - **`[Profit Margin %]`:** Profitability ratio calculated via `DIVIDE([Total Profit], [Total Sales], 0)` to safely avoid divide-by-zero errors.
  - **`[YoY Sales Growth %]`:** Year-over-Year sales growth comparing current-period performance against the prior year.
- **Sort by Column:** Data-modeling setting used so text labels (`Month Name`) order chronologically by a numeric column (`Month Number`, `1`–`12`) instead of alphabetically.
- **Slicers:** Interactive on-canvas filters enabling dynamic cross-filtering across visuals by time period, region, or product category.
