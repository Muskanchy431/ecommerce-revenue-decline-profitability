# E-Commerce Revenue Decline & Profitability Analysis

## Business Problem

After maintaining relatively stable annual revenue between **$0.81M and $0.85M from 2020 to 2024**, the business experienced a noticeable slowdown in **2025**, with revenue dropping to **$0.71M** and profit falling from **$289K to $252K**.

This project investigates:

1. **What drove the 2025 revenue decline?**
2. **How do different discount levels relate to profit margins?**
3. **Where do shoppers drop off in the purchase funnel?**
4. **Which customer segments, acquisition channels, and product categories matter most for profitability?**

*Scope note: This analysis focuses on commercial revenue decline and margin opportunities—not verified operational revenue leakage (such as payment failures or billing errors), which fall outside the available dataset.*

---

## Tools Used

- **Python (`Pandas`, `NumPy`):** Data cleaning, validation, and exploratory analysis across 7 relational tables (`20K` customers, `33.6K` orders, `120K` sessions, `761K` events).
- **MySQL:** Data storage and structured dataset preparation.
- **Power BI, DAX & Power Query:** Data modeling, KPI calculations, and interactive dashboard reporting.

---

## Key Business Findings

- **Revenue declined broadly in 2025:** Revenue fell from `$0.81M` (2024) to `$0.71M` (2025), with order volume slowing down across every product category and acquisition source rather than in just one isolated area.
- **Fewer active customers were the main driver of the decline:** Breaking performance down into active customers, purchase frequency, and average order value showed that active customers dropped by `14.14%` (driving a `15.52%` drop in orders), while purchase frequency stayed nearly flat (`1.15` to `1.13` orders per customer).
- **Higher average order value partially offset the drop:** Average order value rose from `$141` in 2024 to `$146` in 2025, softening the impact of lower order volume, though it was not enough to offset the loss of active buyers.
- **Higher discounts reduced profit margins without lifting order volume:** Reported profit margin fell from **`35.53%` at 0% discount** to **`19.43%` at 20% discount**, while order volume and average order value did not increase at deeper discount tiers. Because this is an observed relationship across completed orders rather than proof of causation, controlled testing is needed before assuming discounts caused or failed to drive demand.
- **Repeat customers generated substantially more value:** Repeat buyers (`50.23%` of customers) produced roughly `2.7×` more revenue (`$391` vs. `$146`) and profit (`$139` vs. `$51`) per customer than one-time buyers, while `18.66%` of customers had not placed an order yet.
- **The largest funnel drop-off occurred before checkout:** Out of `120K` sessions, `67.93%` added a product to the cart, but only `55.09%` of cart sessions moved to checkout—whereas `74.77%` of checkout sessions completed a purchase.

---

## Business Recommendations

- **Improve customer retention and reactivate inactive customers:** Prioritize win-back campaigns for lapsed 2024 buyers and follow-up nudges for one-time buyers, since losing active customers was the biggest contributor to the 2025 decline and repeat buyers are much more profitable.
- **Investigate cart abandonment and simplify checkout:** Review friction between adding to cart and starting checkout—such as shipping cost transparency, guest checkout, or mobile usability—so more shoppers reach the final purchase step where conversion is already strong.
- **Review high-discount promotions to protect profit margins:** Re-evaluate blanket `15%–20%` discounts that cut profit margin down to `19.43%` without higher order volume, and test targeted incentives or minimum-spend thresholds instead.
- **Investigate declining acquisition channels and underperforming categories:** Protect core profit drivers like **Organic** (`$0.46M` profit) and **Direct** (`$0.34M` profit), while auditing sharper 2025 order drops in **Referral**, **Beauty**, and **Fashion**, as well as lower profit contribution in **Books** (`$0.14M`).

---

## Power BI Dashboard

### Executive Overview
High-level multi-year revenue, profit, order volume, and category profit contribution (`2020–2025`).

![Overview](Screenshots/overview.png)

### Revenue Root Cause Analysis
Year-over-year comparison (`2024` vs. `2025`) across orders, active customers, acquisition sources, and categories.

![Revenue Root Cause](Screenshots/root_cause.png)

### Product Profitability Concentration
Pareto view showing that profit is spread across the product catalog rather than concentrated in a few SKUs.

![Profitability Analysis](Screenshots/profitability_analysis.png)

### Customer Funnel Analysis
Session progression from `page_view` to `add_to_cart`, `checkout`, and `purchase`, plus completed orders by source.

![Funnel Analysis](Screenshots/funnel_analysis.png)

### Discount Impact Analysis
Comparison of order count, revenue, average order value, and profit margin across `0%` to `20%` discount levels.

![Discount Impact](Screenshots/discount_impact.png)

### Product & Acquisition Source Analysis
Top five products by profit alongside revenue and profit breakdown across acquisition channels.

![Product Analysis](Screenshots/product_analysis.png)

### Customer Retention Analysis
Breakdown of repeat, one-time, and non-purchasing customers along with average revenue and profit per customer.

![Customer Retention](Screenshots/customer_retention.png)

---

## Repository Structure

- [README.md](README.md) — Concise business case study summarizing the problem, findings, recommendations, and dashboard.
- [ecommerce_merged_dataset_analysis.ipynb](ecommerce_merged_dataset_analysis.ipynb) — Python notebook for data cleaning, validation, and database preparation.
- [Screenshots/](Screenshots/) — Exported Power BI dashboard views (`7` PNG images).
