# Customer Shopping Behaviour Analysis

An end-to-end data analysis project on 3,900 customer purchase records
from a fashion and accessories retailer — covering data cleaning in **Python**,
SQL analysis in **PostgreSQL**, and an interactive **Power BI** dashboard.

![Dashboard Overview](images/dashboard_overview.png)

---

## The Business Problem

Management wanted to know which factors — discounts, subscriptions, reviews,
seasons, or payment preferences — actually drive customer spending and repeat
purchases, so they could optimise marketing and product strategy.

## The Dataset

- **3,900 customer records**, 18 fields, one row per customer
- **USD 233,081** total revenue · **USD 59.76** average purchase
- **3.75 / 5** average review rating
- Fields: age, gender, item, category, purchase amount, location, size,
  colour, season, review rating, subscription, shipping, discount, previous
  purchases, payment method, purchase frequency

## Tech Stack

| Stage       | Tool              | Purpose                                          |
|-------------|-------------------|--------------------------------------------------|
| Cleaning    | Python (pandas)   | Missing values, feature engineering, EDA         |
| Analysis    | PostgreSQL        | 10+ business queries on segments & drivers       |
| Visualisation | Power BI        | Interactive stakeholder dashboard                |

## Key Findings

1. **Spending is remarkably uniform.** Average purchase is statistically
   indistinguishable across gender, age group, category, subscription,
   discount, shipping, payment method and frequency (all *p* > 0.18). Season's
   gap (Fall $61.56 vs Summer $58.41) does not survive multiple-testing correction.
2. **Revenue follows customer volume, not basket size.** Men generate 67.7% of
   revenue simply because they are 68% of customers (avg $59.54 vs $60.25).
3. **Discounts & subscriptions are gendered.** 100% of subscriber purchases are
   discounted, 0% of female customers are subscribed or discounted, 39% of male
   non-subscribers get a discount.
4. **Discounts do not lift spend.** Discounted avg $59.28 vs full-price $60.13,
   yet 42.7% of revenue is transacted at a discount.
5. **Subscription has one small benefit:** 91.0% of subscribers are repeat
   buyers vs 88.4% of non-subscribers (*p* = 0.028).
6. **Loyalty segments are uninformative.** 79.9% fall into "Loyal" under current rules.

## Recommendations

1. Investigate & fix the female exclusion from discounts/subscriptions
2. Test reducing discount depth (no uplift currently)
3. Reposition subscription around retention, not price
4. Redefine loyalty tiers using purchase quartiles
5. Capture dates, sales channel, margin, and pre/post-discount amounts in future data

## Project Structure

```
├── notebooks/        # Python cleaning + feature engineering
├── sql/              # PostgreSQL business queries
├── dashboard/        # Power BI .pbix file
├── data/             # Raw dataset
├── images/           # Charts used in this README
├── report/           # Findings report
└── README.md
```

## How to Reproduce

1. Clone the repo
   ```bash
   git clone https://github.com/lindokuhlemsibi325.ai/customer_signals.git
   ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook in `notebooks/customerShopping.ipynb`
4. Load the cleaned CSV into PostgreSQL and run `sql/customer_shopping_behaviour.sql`
5. Open `dashboard/customer_shopping_behaviour_dashboard.pbix` in Power BI Desktop
