# Walmart-Sales-Analysis

## Problem Statement

This project helps Walmart understand customer payment preferences, identify top-performing product categories and branches, and detect early revenue decline — using SQL as the primary analysis tool across both MySQL and PostgreSQL dialects.

Since Credit Card is the most-used payment method (4,256 of 9,969 transactions) and 5 branches show a measurable year-over-year revenue decline, Walmart has clear, queryable evidence to act on both payment infrastructure and branch-level performance issues.

## Steps Followed

- **Step 1**: Loaded the raw `Walmart.csv` (10,051 rows) into a Python/pandas environment for initial cleaning.
- **Step 2**: Removed currency symbols (`$`) from the `unit_price` column and converted it to a numeric type.
- **Step 3**: Checked for and handled missing/duplicate rows, exporting the cleaned result as `walmart_clean_data.csv` (9,969 rows).
- **Step 4**: Loaded the cleaned CSV into both MySQL and PostgreSQL databases as a `walmart` table, to demonstrate cross-dialect SQL competency.
- **Step 5**: Ran baseline checks — `SELECT COUNT(*)`, distinct branch count, min quantity — to validate the load.
- **Step 6**: **Q1 — Payment methods**: Grouped by `payment_method` to get transaction count and total quantity sold per method.
- **Step 7**: **Q2 — Highest-rated category per branch**: Used `RANK() OVER (PARTITION BY branch ORDER BY AVG(rating) DESC)` to find the top-rated category in each branch.
- **Step 8**: **Q3 — Busiest day per branch**: Converted the `date` string to a proper date (`STR_TO_DATE` in MySQL / `TO_DATE` in PostgreSQL), extracted day name, and ranked by transaction count per branch.
- **Step 9**: **Q4 — Quantity sold by payment method**: Aggregated `SUM(quantity)` grouped by payment method.
- **Step 10**: **Q5 — Category ratings by city**: Calculated `MIN`, `MAX`, and `AVG` rating grouped by city and category.
- **Step 11**: **Q6 — Total profit by category**: Calculated `SUM(unit_price * quantity * profit_margin)` grouped by category, ordered descending.
- **Step 12**: **Q7 — Most common payment method per branch**: Used a CTE with `RANK() OVER (PARTITION BY branch ORDER BY COUNT(*) DESC)` and filtered to rank = 1.
- **Step 13**: **Q8 — Sales by shift**: Used a `CASE` statement on the extracted hour from `time` to bucket transactions into Morning / Afternoon / Evening, then counted invoices per branch per shift.
- **Step 14**: **Q9 — YoY revenue decline**: Built two CTEs (2022 revenue, 2023 revenue) per branch, joined them, and calculated the % decrease — filtering to branches where revenue dropped, ranked to the top 5.
- **Step 15**: Documented all 9 queries in parallel MySQL and PostgreSQL versions to account for syntax differences (`DAYNAME` vs `TO_CHAR`, `YEAR()` vs `EXTRACT(YEAR FROM ...)`).

## Key Metrics

| Metric | Value |
|---|---|
| Total Transactions (cleaned) | 9,969 |
| Branches | 100 |
| Cities | 98 |
| Product Categories | 6 |
| Payment Methods | 3 |
| Total Items Sold | 23,483 |
| Total Revenue | $1.21M |
| Total Profit | $476.1K |

## Insights

### [1] Payment Method Split
- Credit Card — 4,256 transactions (largest share)
- Ewallet — 3,881 transactions
- Cash — 1,832 transactions

### [2] Category Profitability (Top 3 by profit)
1. Fashion Accessories
2. Home and Lifestyle
3. Electronic Accessories

### [3] Other Insights
- Branch-level "highest-rated category" and "preferred payment method" queries reveal that customer preference varies meaningfully by location, supporting branch-specific rather than blanket strategy.
- The Q9 YoY analysis flags 5 specific branches with the sharpest revenue decline from 2022 to 2023, giving management a starting list for investigation.
- Sales-by-shift analysis (Q8) can guide staffing schedules around each branch's actual peak hours rather than a fixed company-wide shift plan.

These results will differ slightly between the MySQL and PostgreSQL query files due to minor date-parsing and function-syntax differences, though the underlying logic and output match.
