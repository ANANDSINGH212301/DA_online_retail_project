# Online Retail Sales Analysis — Exploratory Data Analysis

## Overview
This project analyzes ~540K UK e-commerce transactions from the **Online Retail II** dataset (UCI Machine Learning Repository) to uncover revenue trends, top-performing products, geographic sales distribution, and order cancellation patterns.

The focus of this project is **realistic data cleaning and validated business insight** — not just producing charts. Every cleaning decision is investigated and documented with evidence, and every insight is checked for common analysis traps (like partial-month data or outlier-driven metrics) before being reported.

**Dataset:** [Online Retail II — UCI ML Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
**Period covered:** December 2010 – December 2011 (UK-based online retailer)
**Tools used:** Python, Pandas, Matplotlib, Jupyter Notebook

---

## Data Cleaning Process

The raw dataset (541,910 rows, 8 columns) had several real-world data quality issues. Each was investigated with evidence before deciding how to handle it — rather than defaulting to blind deletion.

### 1. Duplicate Rows
- Found **10,147 exact duplicate rows** (identical Invoice, Product, Quantity, Price, Customer, and Timestamp).
- Investigation showed these represent genuine repeat line items (e.g., the same product added twice within one order), not system errors.
- Dropping them would have understated revenue by **~£21,741 (0.22% of total)**.
- **Decision: Kept** as valid transactions.

### 2. Negative Quantities (Cancellations vs. Internal Adjustments)
- 10,624 rows had negative quantity. Of these:
  - **9,288 rows** had an Invoice number prefixed with `'C'` — confirmed customer **cancellations/returns**, worth £896,812 in returned value. **Kept**, and flagged with an `is_cancelled` column for separate analysis.
  - **1,336 rows** were *not* cancellations — all had £0 price, no customer ID, and no product description. These were identified as **internal stock adjustments/write-offs**, not customer transactions. **Removed** from the dataset.

### 3. Zero-Price Rows
- 2,515 rows had a price of £0. These split into two distinct groups:
  - Rows with placeholder/internal notes as the "description" (e.g., `"damages"`, `"check"`, `"amazon"`, `"?"`) — identified as internal bookkeeping entries. **Removed** (65 rows).
  - Rows with real product names and plausible quantities — identified as **genuine free/promotional items**. **Kept**, flagged with an `is_promotional` column, and excluded from revenue totals.

### 4. Missing Customer ID
- 135,080 rows (24.9% of data) had no Customer ID, but represented **£1,447,682 in real revenue** (14.8% of total).
- Likely guest checkouts. **Kept** for revenue/sales-trend analysis, flagged with an `is_guest` column, and excluded from customer-level/segmentation analysis.

### 5. Other Fixes
- `Customer ID` converted from float to nullable integer type.
- 1,454 missing `Description` values filled with `"UNKNOWN"`.
- Added a calculated `Revenue` column (`Quantity × Price`) to power all downstream analysis.

**Result:** 540,509 clean, analysis-ready rows (1,401 rows removed as non-transactional noise), with three boolean flags (`is_cancelled`, `is_promotional`, `is_guest`) preserving business context instead of deleting it.

---

## Key Insights

### 1. Revenue Trend
Revenue shows strong seasonality: relatively flat from Dec 2010–Aug 2011 (£520K–£823K/month), then a clear ramp-up from September, peaking in **November 2011 at £1.51M** (~3x the February low of £524K) — consistent with holiday shopping demand.

> **Validation catch:** December 2011 initially appeared to show a sharp decline (£638K), but the dataset only contains data through Dec 9, 2011 — this reflects a partial month, not an actual downturn. Excluded from trend conclusions.

### 2. Top Products
Top revenue drivers: Regency Cakestand 3 Tier (£174K), Paper Craft Little Birdie (£168K), White Hanging Heart T-Light Holder (£106K), Party Bunting (£100K), and Jumbo Bag Red Retrospot (£94K). Several top sellers are decorative/seasonal items, consistent with the Sept–Nov revenue spike.

> **Validation catch:** "DOTCOM POSTAGE," "POSTAGE," and "Manual" initially ranked in the top 10 by revenue — these are shipping charges and internal adjustment entries, not real products, and were excluded.

### 3. Revenue by Country
The UK accounts for **84.6%** of total revenue, as expected for a UK-based retailer. The Netherlands, Ireland, Germany, and France form a meaningful international tail (£200K–£285K each), suggesting some concentrated international demand worth further investigation (e.g., wholesale vs. retail buyers).

### 4. Cancellation Rate
**15.66%** of orders (3,836 of 24,499) are cancelled, representing **8.43%** of gross revenue (£896,812 of £10.6M) — cancelled orders tend to be smaller on average than kept orders.

> **Validation catch:** The raw "most cancelled products by quantity" list was skewed by two single bulk wholesale cancellations (-80,995 units on one invoice, -74,215 units on another). Excluding these outlier invoices, cancellations are spread thinly across many products with no single "problem product."

---

## Repository Structure
```
├── online_retail_II.xlsx          # Raw source data
├── online_retail_cleaned.csv      # Cleaned, analysis-ready dataset
├── retail_analysis.ipynb          # Full analysis notebook (cleaning + EDA)
└── README.md                      # This file
```

## How to Run
1. Clone this repository
2. Install dependencies: `pip install pandas matplotlib openpyxl`
3. Open `retail_analysis.ipynb` in Jupyter Notebook
4. Run all cells sequentially

## Author
Anand Singh
[GitHub](https://github.com/ANANDSINGH212301)
