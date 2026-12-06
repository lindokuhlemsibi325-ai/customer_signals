# Data — Customer Shopping Behaviour

## Source & Scope
- **File:** `customer_shopping_behavior.csv`
- **Size:** 3,900 rows × 18 columns — one row per customer
- **Granularity:** Each row is a single customer's transaction record
  (`Customer ID` is unique; no duplicate rows)
- **Context:** Appears to be a US-based fashion and accessories retailer
- **Licence / provenance:** public Kaggle dataset

## What's in the file

| Group | Variables |
|---|---|
| Identifier | `Customer ID` (1–3900, index only — do not model on it) |
| Demographics | `Age` (18–70), `Gender` (Male 2,652 / Female 1,248), `Location` (50 US states) |
| Product | `Item Purchased` (25), `Category` (4: Clothing, Accessories, Footwear, Outerwear), `Size` (S/M/L/XL), `Color` (25), `Season` (4) |
| Transaction | `Purchase Amount (USD)` (20–100), `Previous Purchases` (1–50), `Frequency of Purchases` (7 ordinal levels), `Review Rating` (2.5–5.0) |
| Pricing & membership | `Subscription Status` (Yes/No), `Discount Applied` (Yes/No), `Promo Code Used` (Yes/No) |
| Fulfilment & payment | `Shipping Type` (6), `Payment Method` (6) |

Full variable-by-variable definitions are in
[`../report/Data_Description.pdf`](../report/Data_Description.pdf).

## Data quality notes

- **Missing values:** Only `Review Rating` is incomplete — 37 rows (~0.95%).
  Imputed with the **median of the customer's own product category** during
  cleaning (see notebook), because the rating distribution is skewed.
- **Redundant column:** `Promo Code Used` is identical to `Discount Applied`
  in every row, so it was **dropped** in the cleaned table.
- **`Location` cardinality:** ~76–96 customers per state. Consider grouping
  into regions before any modelling.
- **Class imbalance:** Gender is ~68% male / 32% female. Any gender-based
  conclusion should be reported as a proportion, not a count.
- **No date column:** The dataset has no transaction date, so time-series and
  seasonality analyses are limited to the categorical `Season` field.

## How this data was used

1. **Python (pandas):** cleaned, imputed, feature-engineered. see
   [`../notebooks/`](../notebooks/)
2. **PostgreSQL:** loaded as table `customer`, 10+ business queries.
   see [`../sql/`](../sql/)
3. **Power BI:** interactive dashboard. see [`../dashboard/`](../dashboard/)

## Caveats for reuse

- `Purchase Amount` is capped at 100, treat as a bounded variable, not raw spend.
- `Previous Purchases` and `Frequency of Purchases` are self-reported-style
  ordinal fields; they may not reflect true recency.
- Season is the only temporal dimension — no month/year available.

## Headline numbers (for quick reference)

| Metric | Value |
|---|---|
| Total records | 3,900 |
| Total revenue | USD 233,081 |
| Average purchase | USD 59.76 |
| Median review rating | 3.8 / 5 |
| Subscribers | 1,053 (~27%) |
| Discounted purchases | 1,677 (~43%) |
