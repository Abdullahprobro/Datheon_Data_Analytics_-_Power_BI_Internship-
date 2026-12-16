# Financial Performance & KPI Dashboard (Task 4)

An interactive executive Power BI dashboard built on the Microsoft **Financial Sample** dataset to analyze revenue erosion, geographic profitability, segment and product performance, and interactive financial scenarios.

---

## Live Repository File
* **Power BI Report:** [`Financial Sample Task 4.pbix`](https://github.com/Abdullahprobro/Datheon_Data_Analytics_-_Power_BI_Internship-/blob/main/Task_4/Financial%20Sample%20Task%204.pbix)

---

## Objectives & Business Scope
* Track core top-line and bottom-line financial KPIs at a glance across a 16:9 dark-themed executive canvas.
* Visualize income statement erosion from **Gross Sales** through **Discounts** and **COGS** down to **Net Profit**.
* Evaluate geographic revenue and profitability distribution across key markets (`United States of America`, `Canada`, `France`, `Germany`, `Mexico`).
* Compare performance, cost structure, and margin efficiency across **Segments** and **Products**.
* Provide interactive parameter controls (`Sales Uplift %` and `COGS Change %`) for live sensitivity analysis.

---

## Data Modeling & DAX Architecture

### 1. Data Preparation & Schema Notes
* **`financials` Table:** Core transactional fact table containing `Segment`, `Country`, `Product`, `Discount Band`, `Units Sold`, `Manufacturing Price`, `Sale Price`, `Gross Sales`, `Discounts`, `Sales` (referenced with leading space as `'financials'[ Sales]`), `COGS`, `Profit`, `Date`, `Month Number`, `Month Name`, and `Year`.
* **`Income_Bridge` Disconnected Table:** Created via DAX `DATATABLE` with `Step` and `SortOrder` (`1` to `4`) to drive the ordered income statement waterfall bridge without affecting fact table filter context.
* **Geographic Categorization:** Set `financials[Country]` data category to **Country** for accurate map geocoding.

### 2. Core DAX Measures
```dax
Total Gross Sales = SUM('financials'[Gross Sales])
Total Discounts   = SUM('financials'[Discounts])
Net Sales         = SUM('financials'[ Sales])
Total COGS        = SUM('financials'[COGS])
Total Profit      = SUM('financials'[Profit])
Gross Profit %    = DIVIDE([Total Profit], [Net Sales], 0)
COGS Ratio        = DIVIDE([Total COGS], [Net Sales], 0)
