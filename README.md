# 📊 Advanced Excel: Sales & Customer Insights Dashboard

> **Business Case:** Developed an end-to-end data analytics and business intelligence workflow to diagnose margin erosion, track seasonal revenue leakage, and map customer concentration metrics.

---

## 🎯 Executive Summary
*   **The Challenge:** The company was witnessing significant top-line sales data growth, but the business owner faced a declining overall Profit Margin with no visibility into which product categories were leaking revenue, why Q3 margins crashed, and how dependent the business was on a small cluster of customers.
*   **The Solution:** Executed a comprehensive data quality audit on transaction logs, engineered advanced financial tracking KPIs, mined trends via Pivot Tables, and built a fully automated, interactive executive-level dashboard.
*   **The Financial & Operational Impact:** Isolated a critical **Discount Leakage problem** where flat Q3 promotions crashed net margins to 5%, and mapped a dangerous **Customer Concentration risk** proving that 40% of the entire corporate revenue depends on just the top 10% of loyal buyers.

---

## 🛠️ Tech Stack & Methodology
*   **Data Quality Auditing & Cleaning:** Microsoft Excel (Power Query, `TRIM`, `CLEAN`, Text-to-Columns, Advanced Deduplication)
*   **Advanced Analytical Formulas:** `XLOOKUP`, `INDEX-MATCH`, `Nested IF`, `SUMIFS`, `COUNTIFS`
*   **Business Intelligence Reporting:** Interactive Pivot Tables, Top-N Value Filters, Conditional Formatting, Dynamic Slicers, Report Connections

---

## 🔄 Project Execution Methodology (Step-by-Step)

### 1. Data Simulation & Quality Auditing
Conducted a rigorous data hygiene pipeline on transaction matrices to establish strict data integrity:
*   **Deduplication:** Identified and purged overlapping transaction logs (e.g., `TR_1002`, `TR_1016`).
*   **Anomalous Text Parsing:** Reparsed corrupt string values within financial entries (e.g., converted string 'Three_Hundred' to numeric integer `300`).
*   **Text Standardization:** Homogenized regional and consumer categorical syntax inconsistencies (e.g., mapped 'consumer' to 'Consumer' and 'B'lore' to 'Bengaluru').
*   **Outlier Resolution:** Intercepted and normalized operational logistics anomalies (e.g., corrected an impossible 120-day delivery lag down to `12` days and inverted negative counts back to logical values).
*   **Missing Value Imputation:** Handled structural null values by applying business logic (imputed blank shipping/delivery costs with standard base baselines).

### 2. Feature Engineering & Commercial Modeling
Transformed raw operational records into high-value business metrics using advanced logical formulas:
*   `Gross Sales` = $\text{Quantity} \times \text{Unit Price}$
*   `Discount Leakage Tracker` = Modeled an automated conditional variable mimicking Q3 (July-September) seasonal high-discount trends (40%-50% markdown rates).
*   `Discount Amount` = $\text{Gross Sales} \times \text{Discount \%}$
*   `Net Revenue` = $\text{Gross Sales} - \text{Discount Amount}$ (The exact actual cash entering corporate reserves).

### 3. Customer Concentration & Root Cause Analysis (RCA)
*   **The 80/20 Rule Extraction:** Leveraged Advanced Pivot Table Top-10 Value Filters to extract high-value accounts. Proved massive structural risk by identifying that three core accounts—**Sanjay Dutt** (85,500), **Ramesh Kumar** (40,500), and **Kunal Shah** (28,800)—drive a disproportionate share of enterprise revenue.
*   **Discount Leakage Analysis:** Mapped product categories directly against markdown margins to expose heavy financial bleed points caused by unvetted flat discounting.

### 4. Interactive Dashboard Design & Visual Storytelling
*   **Executive Charts:** Engineered multi-dimensional visualizations capturing **Top High-Value Customers by Net Revenue** and **Total Discount Leakage by Product Category**.
*   **Dashboard Interactivity:** Deployed dynamic `City` and `Segment` Slicers, wired together using advanced **Report Connections** to enable seamless, one-click exploratory analysis for leadership.

---

## 📈 Key Insights & Strategic Recommendations

*   **💡 Insight 1 (VIP Customer Dependency):** 40% of the company's financial stability rests upon the retention of a narrow 10% loyal tier. Losing even one major account represents an immediate threat to the bottom line.
    *   *🚀 Actionable Recommendation:* Launch an exclusive "VIP Premium Club" retention program tailored around these high-value accounts to insulate them from competitor poaching.
*   **💡 Insight 2 (Q3 Markdown Degradation):** Flat, unvetted Q3 discounting strategies trigger a massive revenue leak, suppressing net profit margins down to an unsustainable 5%.
    *   *🚀 Actionable Recommendation:* Overhaul the seasonal promotional framework; transition away from flat site-wide discounts to targeted, margin-protected loyalty rewards to lift the baseline net margin to 12%.
*   **💡 Insight 3 (Technology Category Returns):** While Office Supplies move high volume, the Technology sector experiences a critical 25%+ product return rate, eroding logistics efficiency.
    *   *🚀 Actionable Recommendation:* Implement strict upstream quality assurance protocols with tech vendors or renegotiate supply contracts to minimize return processing costs.

---

## 📁 Repository Structure
```text
├── data/                  # Simulated E-commerce Raw & Processed Datasets
├── analysis_notebooks/    # Excel analytical workflows and calculated models
├── dashboard/             # Fully wired, interactive Excel (.xlsx) Dashboard File
└── README.md              # Executive Case Study Project Documentation
