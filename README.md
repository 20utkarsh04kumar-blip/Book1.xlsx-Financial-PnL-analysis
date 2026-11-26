# Financial P&L & Variance Tracker (Excel)

![Executive Dashboard](Screenshot%20(2).png)

## Business Problem & Dataset
Analyzed a 700-row corporate P&L dataset ($118.7M Net Sales, $16.89M Net Profit across 5 countries and 6 products) to evaluate budget variances, discount erosion, and segment profitability.

## Technical Implementation
* **ETL & Data Cleaning:** Used Power Query to trim leading/trailing whitespace, standardize text fields, and enforce strict currency/date data types.
* **Data Audit Controls:** Built automated reconciliation checks verifying row counts (700) and flagging an immaterial -$0.06 cent-rounding variance across $118.7M in gross sales.
* **Dynamic Modeling:** Constructed a product-level Actual vs. Target P&L (`SUMIFS`) and a 4-table `Pivot_Engine` connected to an interactive dashboard via global Slicers.

## Key Findings & Recommendations
1. **Product Target Variance:** Overall net profit missed target by -$406,298 (-2.3%). Montana (+5.7%) and Velo (+4.8%) exceeded targets, while Carretera (-13.0%) drove the primary shortfall.
2. **Segment Loss Driver:** Government ($11.39M) and Small Business ($4.14M) carry profitability, whereas Enterprise generated a -$614,546 net loss due to heavy discounting against high COGS.
3. **Discount Band Erosion:** High-tier discounts consumed $5.32M while yielding only $3.39M in net profit. **Recommendation:** Cap Enterprise discounts at the Medium tier (under 10%) to restore segment profitability.
4. **Seasonality & Geography:** Revenue peaks in Q4 (October and December). France ($3.78M) and Germany ($3.68M) lead profit generation.
