# Telecom Customer Churn Analytics — Power BI Dashboard

An interactive Power BI dashboard analyzing customer behavior, churn patterns, and retention drivers using the public **Telco Customer Churn** dataset.

> *Practice project built for portfolio and learning purposes using public telecom customer data.*

![Telecom Customer Churn Dashboard Preview](Telecom_Image.png)

---

## Executive Summary
- **Total Customers:** ~7K
- **Churned Customers:** 1,869 (~2K)
- **Retained Customers:** ~5K (73.46%)
- **Churn Rate:** 26.54%
- **Avg. Monthly Charges:** $64.76

---

## Key Insights
1. **Contract lock-in matters most:** Month-to-month contracts account for **1,655** of the 1,869 churned customers (~88.6%, **42.71%** churn rate), compared to **166** for One-year and **48** for Two-year contracts (**2.83%** churn rate).
2. **Fiber optic risk:** Fiber optic customers churn at **41.89%** versus **18.96%** for DSL.
3. **Highest-risk segment:** Month-to-month Fiber optic customers hit the highest churn rate at **54.61%**.
4. **Payment friction:** Electronic check accounts for the highest volume of churned customers (**1,071**), ahead of Mailed check (**308**), Bank transfer (**258**), and Credit card (**232**).

---

## Dashboard Architecture
- **Slicers (5):** `Contract`, `InternetService`, `PaymentMethod`, `Gender`, `SeniorCitizen`
- **KPI Cards (5):** Total Customers, Churned Customers, Churn Rate, Retained Customers, Avg. Monthly Charges
- **Visualizations (6):**
  - **Churn by Tenure** — Column chart showing early-lifecycle drop-off
  - **Churn by Payment Method** — Treemap with exact churned counts
  - **Contract × Internet Service** — Matrix of churn rates (%) across segments
  - **Churn by Contract** — Horizontal bar chart comparing contract tiers
  - **Monthly Charges by Tenure** — Trend line tracking billing across tenure
  - **Churn Distribution** — Donut chart comparing **Retained** vs. **Churned**
- **Key Insights Strip (4 Cards):** Dynamic summary cards driven by DAX measures

---

## Data Preparation & DAX Modeling
- **Power Query:** Standardized `Churn` values to **`Churned`** and **`Retained`** for consistent legends, tooltips, and filtering.
- **Formatting:** Formatted currency metrics (`Avg. Monthly Charges` and `MonthlyCharges`) as `$ English (United States)` to two decimal places.

### Core KPI Measures
```dax
Total Customers = DISTINCTCOUNT('Telco_Churn'[customerID])

Churned Customers =
CALCULATE(
    COUNT('Telco_Churn'[customerID]),
    'Telco_Churn'[Churn] = "Churned"
)

Retained Customers = [Total Customers] - [Churned Customers]

Churn Rate = DIVIDE([Churned Customers], [Total Customers], 0)

Avg. Monthly Charges = ROUND(AVERAGE('Telco_Churn'[MonthlyCharges]), 2)
```

### Dynamic Insight Card Measures (4 Cards)
```dax
Insight 1 =
FORMAT([Churn Rate], "0.00%") &
" of customers" & UNICHAR(10) &
"have churned."

Insight 2 =
FORMAT(1 - [Churn Rate], "0.00%") &
" of customers" & UNICHAR(10) &
"are retained."

Insight 3 =
VAR TopContract =
    TOPN(
        1,
        VALUES('Telco_Churn'[Contract]),
        [Churned Customers], DESC
    )
RETURN
    CONCATENATEX(TopContract, 'Telco_Churn'[Contract]) &
    UNICHAR(10) &
    "has the most churned customers (" &
    FORMAT(MAXX(TopContract, [Churned Customers]), "#,0") &
    ")."

Insight 4 =
VAR TopPayment =
    TOPN(
        1,
        VALUES('Telco_Churn'[PaymentMethod]),
        [Churned Customers], DESC
    )
RETURN
    CONCATENATEX(TopPayment, 'Telco_Churn'[PaymentMethod]) &
    UNICHAR(10) &
    "has the most churned customers (" &
    FORMAT(MAXX(TopPayment, [Churned Customers]), "#,0") &
    ")."
```

---

## Repository Contents
- `README.md` — Project documentation and DAX measures
- `Telecom_Image.png` — Final dashboard screenshot
- `Telecom_Final.pdf` — Exported report preview
- `Telecom.pbix` — Power BI report file

## Author
**Janvi Pandav** — B.Tech AI & Data Science, K. J. Somaiya Institute of Technology (KJSIT) · [GitHub](https://github.com/Janvi25-stack)
