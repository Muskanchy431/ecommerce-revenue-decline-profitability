# E-Commerce Revenue Leakage & Recovery Analysis

This project investigates a 2025 revenue drop for an e-commerce business using transactional, behavioral, and product data. The goal was to move past surface-level sales reporting, isolate the actual cause of the decline, and identify where the business is losing margin or customers.

The exploratory analysis and data validation were done in Python (`ecommerce_analysis.ipynb`), and the interactive reporting layer was built in Power BI using Power Query and DAX.

---

## How I Approached the Problem

When revenue drops, it is easy to jump straight to blaming marketing or pricing. Instead, I broke revenue down into its core components first:

`Revenue = Active Customers × Orders per Active Customer × Average Order Value (AOV)`

From there, I worked through seven specific questions across the dataset:
1. Is the 2025 drop coming from fewer buyers, lower order frequency, or smaller baskets?
2. Is the decline isolated to a specific category or channel, or is it happening across the board?
3. Are higher discounts actually lifting order value, or just eating into margin?
4. Which product categories and acquisition channels drive real profit (not just top-line sales)?
5. How dependent is the business on a handful of top-selling SKUs?
6. Where are shoppers dropping out of the purchase funnel (`Page View → Add to Cart → Checkout → Purchase`)?
7. How well is the business holding onto repeat buyers?

---

## Key Findings

**1. The revenue drop is a volume problem, not a pricing or basket-size problem**
In 2025, active customers fell by 14% and total orders dropped by 16%. Over the same period, AOV actually increased from ~$141 to ~$146, and orders per active customer stayed fairly stable. Customers who are buying are spending slightly more than before—there are simply fewer of them coming through.

**2. The slowdown is broad-based**
Breaking the decline down by product category and acquisition source showed the same downward trend across the board. This points to a broader customer acquisition or retention issue rather than a single broken channel or underperforming product line.

**3. Heavy discounting is leaking margin without lifting AOV**
Comparing discount tiers showed a clear trade-off problem: profit margin drops from ~35.5% at 0% discount down to ~19.4% at a 20% discount. Despite giving away nearly half the margin, AOV stayed mostly flat across discount levels.

**4. Profit is well-distributed, led by Home & Kitchen and Organic traffic**
- **Categories:** Home & Kitchen brought in the highest profit at ~$0.30M, with Sports and Fashion right behind it.
- **Acquisition:** Organic was the strongest channel overall, generating ~$1.50M in revenue and ~$0.46M in profit.
- **Product concentration (Pareto check):** The top 5 products generated ~$19.5K in profit. That is a relatively small slice of total earnings, which is good news—the business is not overly exposed to a few hero SKUs.

---

## Business Recommendations

Based on what the numbers show, the recovery effort should focus on volume and margin discipline rather than blanket promotions:

- **Shift focus to acquisition and reactivation:** Since AOV is healthy (~$146), running promos to push basket size will not fix the core issue. Marketing effort should go toward winning back lapsed buyers and bringing in new customers to reverse the 14% active-buyer drop.
- **Cut back on 15%–20% flat discounts:** These tiers cut margin down to ~19.4% without meaningfully increasing what customers spend per order. If promos are needed for reactivation, test minimum-spend thresholds or targeted bundles instead of flat percentage cuts.
- **Double down on Organic and Direct:** Organic is already delivering the strongest revenue and profit (~$0.46M profit). Protect SEO/content investment and audit lower-performing paid channels to see if spend should be reallocated.
- **Fix mid-funnel drop-offs:** Track conversion friction between `Page View`, `Add to Cart`, `Checkout`, and `Purchase` so existing site traffic converts at a higher rate before scaling acquisition spend.
- **Defend core categories:** Keep inventory and pricing competitive in Home & Kitchen, Sports, and Fashion while reviewing why lower-tier categories are lagging.

---

## Dataset & Workflow

The analysis combines 7 related tables:

| Table | Approximate Volume |
| :--- | :--- |
| Customers | ~20K |
| Orders | ~33K |
| Order Items | ~59K |
| Sessions | ~120K |
| Customer Events | ~760K |
| Products | 1K+ |
| Reviews | 10K+ |

**Tools used:** Python (Pandas, NumPy), Power BI, Power Query, DAX.

1. **Python (`ecommerce_analysis.ipynb`):** Data inspection, cleaning, metric validation, and exploratory checks across tables.
2. **Power BI:** Data modeling, Power Query transformations, custom DAX measures (funnel conversion, Pareto concentration, margin by discount tier, retention), and multi-page dashboard design.

## Dashboard

### Overview

![Overview](Screenshots/overview.png)

### Revenue Root Cause Analysis

![Revenue Root Cause](Screenshots/root_cause.png)

### Profitability Analysis

![Profitability Analysis](Screenshots/profitability_analysis.png)

### Funnel Analysis

![Funnel Analysis](Screenshots/funnel_analysis.png)

### Discount Impact

![Discount Impact](Screenshots/discount_impact.png)

### Product & Source Analysis

![Product Analysis](Screenshots/product_analysis.png)

### Customer Retention

![Customer Retention](Screenshots/customer_retention.png)

## Project Outcome

This project demonstrates an end-to-end analytical workflow:

**Data Preparation → Exploratory Analysis → Business Diagnosis → DAX Modeling → Power BI Dashboard → Business Insights**

The analysis focuses on moving beyond descriptive reporting to identify the underlying drivers of business performance and translate them into actionable insights.

## Business Recommendations

Based on the analysis:

- Focus on customer acquisition and reactivation to address the decline in active customers and order volume.
- Reassess high-discount campaigns, particularly 15–20% discounts, as they significantly reduce profit margins without materially increasing AOV.
- Prioritize high-performing acquisition channels such as Organic and Direct while evaluating the efficiency of lower-contributing sources.
- Monitor funnel drop-offs to identify opportunities to improve conversion from product engagement to purchase.
- Maintain focus on profitable product categories while monitoring lower-contributing categories for improvement opportunities.

## Skills Demonstrated

- Data Cleaning & Preparation
- Exploratory Data Analysis
- Business & Diagnostic Analysis
- Customer & Revenue Analytics
- Profitability Analysis
- Funnel Analysis
- Pareto Analysis
- Customer Retention Analysis
- DAX & Power BI
- Data Visualization
- Business Insight Generation
