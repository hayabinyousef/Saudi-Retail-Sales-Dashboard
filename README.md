#  Retail Sales Data Cleaning & Profitability Analytics - Power BI

A business intelligence project demonstrating rigorous ETL data cleaning in Power Query, semantic model optimization, and executive sales visualization across major Saudi Arabian retail branches.


##  Business Overview & Visual Analytics
The project transforms raw, unstandardized monthly sales spreadsheets (`Sales_Jan`, `Sales_Feb`) into an interactive analytical dashboard. Built around four core KPIs (**Total Net Sales, Total Cost, Total Profit, and Average Profit Margin**), Page 3 delivers deep-dive profitability analysis:
* **Total Profit by Category:** Clustered column analysis identifying top-performing product tiers (Electronics, Home Appliances, Furniture, Accessories).
* **Net Sales by Payment Method:** Proportional distribution tracking customer transaction preferences across Mada, Cash, Credit Card, and Apple Pay.
* **Net Sales by Promotion Analysis:** Horizontal bar tracking of revenue generated across seasonal marketing campaigns (*Ramadan Mega Sale*, *Back To School*, and *National Day*).
* **Total Profit by Product:** Optimized Top N product ranking designed to bypass high-cardinality visual clutter.

##  Complete ETL & Data Cleaning Pipeline (Power Query )

This project executed a strict 19-step data cleaning pipeline entirely upstream within **Power Query Editor**:

### 1. Data Staging & Structural Remediation
* **Dynamic Appending & Bug Resolution:** Loaded monthly sales tables and appended them into a unified `Sales` query.
  Diagnosed and resolved a structural misaligned append by enforcing upstream header promotion (`Use First Row as Headers`) on secondary tables, eliminating overflow ghost columns (`Column1`–`Column5`).
* **Data Hygiene:** Purged all blank rows across the appended dataset and trimmed trailing/leading whitespace from `BranchName`.

### 2. Standardisation & Text Transformations
* **Regional & Categorical Standardisation:** Bulk-cleaned and standardized inconsistent text values across **City**, **Category**, **PaymentMethod**, and **Promotion**.
* **Delimited Column Splitting:** Extracted clean `Phone` and `Email` fields from a unified `ContactInfo` string using the pipe (`|`) delimiter.
* **Name Merging:** Combined `FirstName` and `LastName` into a clean `fullName` column.

### 3. Data Integrity & Type Enforcement
* **Outlier Correction:** Identified and cleansed invalid product `Rating` values falling outside the logical 1–5 range.
* **Strict Typing & Rounding:** Standardized column data types across the schema, explicitly rounding `UnitPrice` to 2 decimal places and applying Fixed Decimal Number formatting (Currency `SAR`).
* **Date Parsing:** Extracted explicit `Year`, `Month`, and `Quarter` attributes from `OrderDate` to support dimensional time-series reporting.

### 4. Upstream Mathematical Modeling
* **Custom Profit Computation:** Engineered row-by-row `[Profit]` calculations (`[NetSales] - [Cost]`) natively using Power Query custom columns to minimize report RAM consumption and optimize render performance.
* **Percentage Formatting:** Formatted `Profit Margin` directly at the semantic model level to display as clean percentage metrics (`%`) on executive KPI cards.
