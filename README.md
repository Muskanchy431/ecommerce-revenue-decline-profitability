# E-Commerce Revenue Decline & Profitability Analysis

## Executive Summary & Business Problem

An end-to-end commercial analytics case study diagnosing a **2025 revenue slowdown** and **discount-driven margin compression** across a multi-year e-commerce dataset (`2020–2025`, `$4.84M` cumulative revenue, `33,580` orders, `20,000` customers).

After five years of stable annual revenue (`$0.81M–$0.85M` from `2020–2024`), **2025 revenue fell from `$0.81M` to `$0.71M`** and **annual profit dropped from `$289K` to `$252K` (`-12.80%`)**. Management needed clear answers to four commercial questions:

1. **What drove the 2025 revenue decline?** Was it lost customers, lower purchase frequency, or smaller baskets?
2. **Are current discount tiers commercially viable?** Does higher order volume offset margin erosion at `15%–20%` discounts?
3. **Where is conversion or customer value breaking down** across the purchase funnel, acquisition channels, categories, and repeat retention?
4. **What measurable actions should management prioritize** to stabilize volume and protect profit?

---

## Analytical Approach

- **Data Preparation & Validation ([ecommerce_analysis.ipynb](ecommerce_analysis.ipynb)):** Profiled `7` relational tables (`20,000` customers, `120,000` sessions, `760,958` events, `33,580` orders, `59,163` order items, `1,197` products, `10,780` reviews) in Python (`Pandas`, `NumPy`), validated primary keys, date types, and arithmetic integrity (`unit_price_usd × quantity == line_total_usd`, `price_usd - cost_usd == margin_usd`), and staged the data for Power BI / SQL modeling.
- **Diagnostic Modeling (`Power BI` & `DAX`):** Evaluated YoY performance (`2024` vs `2025`), category/product profit concentration (Pareto), session funnel conversion, discount-tier economics, acquisition source contribution, and customer repeat behavior.
- **Commercial Reconciliation & Decomposition:** Applied a multiplicative revenue driver framework (`Revenue = Active Customers × Purchase Frequency × Average Order Value`) using **Logarithmic Mean Divisia Index (LMDI)** decomposition so all driver contributions reconcile with zero residual.

> **Methodology Transparency:** Throughout this case study, figures printed directly on the dashboard are labeled **Reported**, while figures computed from those reported metrics (such as the revenue bridge and profit-by-discount-tier dollars) are labeled **Derived**.

---

## 2025 Revenue Decline & Driver Bridge

### Key Reported Metrics (2024 vs. 2025)

| Metric | 2024 | 2025 | Change | Source / Status |
| :--- | :---: | :---: | :---: | :--- |
| **Annual Revenue (Headline)** | `$0.81M` | `$0.71M` | `~-$0.10M` (`-12.3%`) | Reported (`Overview`) |
| **Annual Profit** | `$289K` | `$252K` | `-$37K` (`-12.80%`) | Reported (`Overview`) |
| **Total Orders** (sum across sources) | `5,774` (`5.8K`) | `4,878` (`4.9K`) | `-896` (`-15.52%`) | Reported (`Root Cause`) |
| **Active Customers** | `~5.0K` | `~4.3K` | `-14.14%` | Reported (`Root Cause`) |
| **Purchase Frequency** (Orders / Active Customer) | `1.15` | `1.13` | `-1.60%` implied (`-1.74%` rounded) | Reported (`Root Cause`) |
| **Average Order Value (AOV)** | `$141` | `$146` | `+$5` (`+3.55%`) | Reported (`Root Cause`) |

### Revenue Driver Framework & Bridge (LMDI Decomposition)

$$\text{Revenue} = \text{Active Customers} \times \text{Purchase Frequency} \times \text{Average Order Value}$$

Using exact order counts from the Root Cause channel breakdown (`5,774` in 2024; `4,878` in 2025) and reported AOV (`$141` in 2024; `$146` in 2025), reconciled baseline revenue moved from **`$814,134`** (rounds to `$0.81M`) to **`$712,188`** (rounds to `$0.71M`)—an absolute change of **`-$101,946` (`-12.52%`)**.

Because revenue is multiplicative, simply summing driver percentage changes (`-14.14% - 1.60% + 3.55% = -12.19%`) leaves an interaction gap. Using symmetric **LMDI decomposition**, the exact `-$101,946` change reconciles cleanly across the three drivers:

| Revenue Bridge Component | Driver Change | Financial Contribution | Share of Net Decline | Commercial Role |
| :--- | :---: | :---: | :---: | :--- |
| **2024 Revenue (Derived Baseline)** | — | **`$814,134`** | — | Prior-year base (`$0.81M` reported) |
| Active Customers | `-14.14%` | **`-$116,172`** | `113.95%` | **Largest negative contributor** |
| Purchase Frequency | `-1.60%` (implied) | **`-$12,328`** | `12.09%` | Secondary volume drag |
| Average Order Value (AOV) | `+3.55%` (`$141 → $146`) | **`+$26,554`** | `-26.05%` | **Only positive contributor** (offset `20.7%` of volume loss) |
| **Net Revenue Change (Reconciled)** | **`-12.52%`** | **`-$101,946`** | **`100.00%`** | `-$116,172 - $12,328 + $26,554` |
| **2025 Revenue (Derived Baseline)** | — | **`$712,188`** | — | Current-year base (`$0.71M` reported) |

> **Precision Limitation:** In the dashboard screenshots, annual revenue is displayed to `$0.01M` (`$0.81M` vs `$0.71M`) and AOV to whole dollars (`$141` vs `$146`). Consequently, `$814,134`, `$712,188`, and the LMDI dollar contributions are **reconciled estimates** consistent with the dashboard figures rather than unrounded ledger totals (the raw CSV exports are not stored in this repository).

### Broad-Based Slowdown Across Channels and Categories (2024 vs. 2025)

The `15.52%` order contraction (`-896` orders) was not isolated to one channel or product line—every source and category declined:

- **By Acquisition Source (exact orders):**
  - **Organic:** `1,937 → 1,646` (`-291`, `-15.02%`) — largest absolute order loss.
  - **Direct:** `1,424 → 1,245` (`-179`, `-12.57%`) — most resilient channel.
  - **Paid:** `699 → 593` (`-106`, `-15.16%`).
  - **Social:** `686 → 571` (`-115`, `-16.76%`).
  - **Email:** `543 → 450` (`-93`, `-17.13%`).
  - **Referral:** `485 → 373` (`-112`, `-23.09%`) — steepest percentage decline.
- **By Product Category (orders containing category):**
  - Steepest drops in **Beauty** (`1,410 → 1,141`, `-19.08%`) and **Fashion** (`1,093 → 897`, `-17.93%`), followed by **Books** (`1,663 → 1,420`, `-14.61%`), **Toys** (`1,504 → 1,304`, `-13.30%`), **Electronics** (`485 → 426`, `-12.16%`), **Sports** (`918 → 811`, `-11.66%`), and **Home & Kitchen** (`1,007 → 909`, `-9.73%`).

---

## Discount & Profitability Analysis

### Performance by Discount Level (All Years Combined)

| Discount Tier | Orders *(Reported)* | Order Share *(Derived)* | Revenue *(Reported)* | Revenue Share *(Derived)* | AOV *(Reported)* | Profit Margin *(Reported)* | Derived Profit *(Rev × Margin)* | Profit Share *(Derived)* | Derived Profit / Order |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0%** | `14,253` | `42.44%` | `$2,063,167.21` | `42.67%` | `$144.75` | `35.53%` | `~$733,043` | `50.46%` | `$51.43` |
| **5%** | `4,910` | `14.62%` | `$720,888.24` | `14.91%` | `$146.82` | `31.92%` | `~$230,108` | `15.84%` | `$46.87` |
| **10%** | `4,880` | `14.53%` | `$705,088.08` | `14.58%` | `$144.49` | `27.94%` | `~$197,002` | `13.56%` | `$40.37` |
| **15%** | `4,730` | `14.09%` | `$669,116.72` | `13.84%` | `$141.46` | `24.04%` | `~$160,856` | `11.07%` | `$34.01` |
| **20%** | `4,807` | `14.32%` | `$677,347.97` | `14.01%` | `$140.91` | `19.43%` | `~$131,609` | `9.06%` | `$27.38` |
| **Total** | **`33,580`** | **`100.00%`** | **`$4,835,608.22`** | **`100.00%`** | **`$144.00`** | **`30.51%`** *(table)* | **`~$1,452,617`** | **`100.00%`** | **`$43.26`** |

### Analytical Notes, Discrepancies & Limitations

- **Reporting Discrepancy & Scope Limitation:** Multiplying each tier's reported revenue by its reported margin yields `~$1,452,617` (`30.04%` revenue-weighted margin), whereas the Discount Impact table's Total row prints `30.51%`, and the Overview KPI card prints `$1.71M` total profit (`35.43%`). Because the Power BI `.pbix` DAX measure definitions and raw CSV datasets are not included in this repository, the exact cause of the `30.51%` vs `30.04%` vs `35.43%` difference cannot be verified and is documented transparently without adjustment.
- **Category-Level Discount Profitability Limitation:** Neither the dashboard views nor the notebook provide a cross-tabulation of discount tier by product category; therefore, category-level discount profitability cannot be determined from the available evidence.

### Commercial Implications: Does Volume Compensate for Margin Loss?

1. **No—higher discounts do not generate offsetting order volume or larger baskets:** Across the four promotional tiers (`5%`, `10%`, `15%`, `20%`), order volume is virtually flat (`4,730–4,910` orders per tier). In fact, `20%` discounts (`4,807` orders, `$677.3K` revenue) generated **fewer orders** and **lower AOV (`$140.91`)** than `5%` discounts (`4,910` orders, `$720.9K` revenue, `$146.82` AOV).
2. **Steep unit-profit erosion:** Moving from `0%` to `20%` discount reduces profit margin by **`16.10` percentage points** (`35.53% → 19.43%`, a `45.3%` relative margin drop) and cuts derived profit per order nearly in half (`$51.43 → $27.38`, `-46.8%`). To generate the same gross profit dollars as one full-price order, a `20%`-discounted order requires **`~88%` more order volume (`1.88×`)**—an uplift absent from the tier distribution.
3. **Disproportionate drag from `15%–20%` tiers:** Together, `15%` and `20%` discounts account for **`28.40%` of orders (`9,537`)** and **`27.84%` of revenue (`$1.35M`)**, but contribute only **`20.13%` (`~$292.5K`) of derived profit**.
4. **Correlation vs. Causation:** These figures reflect **observational associations across completed orders**, not a controlled experiment. Deeper discounts may have been targeted at clearance items or price-sensitive cohorts that would not have converted at full price. However, flat volume and slightly lower AOV across `5%–20%` indicate that blanket deep discounting is eroding unit margins without expanding basket size, warranting structured holdout tests.

---

## Key Commercial Insights

- **Volume contraction—not basket size—is the primary commercial threat:** Lost active customers (`-14.14%`, `-$116,172`) caused over `100%` of the net 2025 revenue decline, while AOV (`$141 → $146`, `+$26,554`) partially cushioned the drop. Restoring customer activity is materially higher-leverage than chasing small AOV gains.
- **High-value retention gap (`2.7×` customer value spread):** Out of `20K` customers, **`50.23%` (`10.05K`)** are repeat buyers averaging **`$391.19` revenue / `$138.69` profit**, compared to **`$145.61` revenue / `$51.45` profit** for the **`31.12%` (`6.22K`)** one-time buyers (`~$87.24` incremental profit per repeat conversion). Another **`18.66%` (`3.73K`)** of registered customers have **zero orders**.
- **Checkout initiation is the sharpest funnel bottleneck:** Across `120K` sessions, **`67.93%` (`82K`)** add items to cart, but only **`55.09%` (`45K`)** reach checkout (`~37K` lost cart sessions). Once customers enter checkout, **`74.77%` (`34K`)** complete purchase—indicating friction before checkout rather than payment failure at the final step.
- **Acquisition dependence on Organic & Direct:** **Organic** (`$1.50M` revenue, `$0.46M` profit, `11.3K` purchase sessions) and **Direct** (`$1.12M` revenue, `$0.34M` profit, `8.4K` purchase sessions) deliver **`~58%` of source revenue** and **`~59%` of source profit**. Protecting these two channels while diagnosing the sharper 2025 drops in **Referral (`-23.09%`)**, **Email (`-17.13%`)**, and **Social (`-16.76%`)** is critical.
- **Broad product profit distribution lowers SKU concentration risk:** Across `1,195` sold products, the **top `20%` generate `36.25%` of total profit** and `~60%` of products are required to reach `80%` of profit (top 5 products = `~$19.5K`, or `1.14%` of total profit). Profit leadership sits in **Home & Kitchen (`$0.30M`)**, **Sports (`$0.29M`)**, and **Fashion (`$0.29M`)**, whereas **Books (`$0.14M`)** lags in profit despite ranking high in 2024–2025 order counts (`1,663 → 1,420`), and **Beauty (`-19.08%`)** and **Fashion (`-17.93%`)** saw the steepest 2025 order drops.
- **Analytical Scope Note (Revenue Leakage):** Available data does not include billing errors, failed payment logs, refund/chargeback records, or causal price-elasticity tests. Consequently, genuine operational "revenue leakage" and guaranteed recovery amounts cannot be verified from this dataset; the findings instead substantiate **customer-driven revenue decline**, **discount margin compression**, and **funnel/retention conversion opportunities**.

---

## Measurable Business Recommendations (Prioritized)

| Priority | Identified Problem | Supporting Evidence | Recommended Business Action | Success KPIs | Expected Impact / Target *(Calculation Basis)* |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1 (High)** | Active customer contraction driving 2025 revenue drop | `-14.14%` active customers (`-$116,172` impact); `3.73K` (`18.66%`) zero-order customers; `6.22K` (`31.12%`) one-time buyers (`$51.45` profit vs `$138.69` repeat) | Deploy lifecycle win-back campaigns for lapsed 2024 buyers and 30-day post-purchase second-order triggers for one-time buyers, starting with Organic & Direct cohorts | Active Customer YoY `%`; 90-day Repeat Rate; One-Time-to-Repeat Conversion `%` | At 2025 unit economics (`$146` AOV × `1.13` orders ≈ `$165`/customer), retaining/reactivating `~620` active customers offsets the `-$101,946` 2025 gap; converting `5%` of `6.22K` one-time buyers (`~311`) equates to `~$27.1K` incremental lifetime profit at historical `$87.24` differential *(before campaign costs)* |
| **2 (High)** | Severe pre-checkout funnel drop-off | `44.91%` of cart sessions drop before checkout (`55.09%` cart-to-checkout vs `74.77%` checkout-to-purchase across `120K` sessions) | Audit cart UX (upfront shipping/fee clarity, guest checkout, mobile flow—`55%` of orders are mobile) and trigger cart-abandonment recovery without defaulting to `20%` coupons | Cart-to-Checkout Conversion `%`; Cart Abandonment Rate; Mobile Checkout Initiation `%` | Sensitivity benchmark: lifting Cart-to-Checkout by `+3` to `+5` pp (`55.09% → 58%–60%`) on a `~20K` annual session base (`67.93%` view-to-cart, `74.77%` checkout-to-purchase, `$146` AOV) yields `~305–508` incremental orders (`~$44.5K–$74.2K` annual revenue), assuming stable checkout completion |
| **3 (High)** | Margin erosion from `15%–20%` discounts without volume or AOV lift | `15%–20%` tiers: `28.40%` of orders, `20.13%` of derived profit; margin drops `35.53% → 19.43%`; profit/order drops `$51.43 → $27.38`; AOV drops `$144.75 → $140.91` | Replace blanket `15%–20%` offers with minimum-spend thresholds (e.g., `10%` above `$160` order value) and run 90-day holdout A/B tests restricting `≥15%` codes to dormant/slow-SKU segments | Net Profit Margin `%`; `%` of Orders at `≥15%` Discount; Profit per Order (`$`); Holdout vs Test Net Margin | Holding conversion neutral, shifting `25%` of `15%–20%` orders (`~2,384` multi-year orders) to the `5%–10%` margin band (`~$43.63` vs `~$30.67` avg profit/order) saves `~$12.96`/order (`~$30.9K` cumulative); exact net impact must be validated via holdout elasticity testing |
| **4 (Medium)** | Steep acquisition drop in Referral, Email, Social & absolute loss in Organic | Organic/Direct drive `~59%` of source profit (`$0.46M` + `$0.34M`); 2025 orders fell `-23.09%` Referral, `-17.13%` Email, `-16.76%` Social, `-291` Organic | Protect Organic/Direct via technical SEO and branded retention; audit Referral incentive structure, Email deliverability/list fatigue, and Social funnel conversion | Orders & Active Customers by Source; Organic/Direct Profit Share; Channel Contribution Margin | Restoring Organic and Direct 2025 order losses (`-470` combined orders) to 2024 levels equates to `~$68.6K` annual revenue at `$146` AOV *(contingent on channel traffic/spend data outside current dataset)* |
| **5 (Medium)** | Steep 2025 order declines in Beauty/Fashion and low profit contribution in Books | Beauty `-19.08%`, Fashion `-17.93%` orders YoY; Books produces `$0.14M` profit despite high 2024–2025 order counts (`1,663 → 1,420`) | Review Beauty/Fashion pricing and assortment competitiveness; test bundling/cross-sell recommendations pairing Books with higher-margin Home & Kitchen or Sports SKUs | Category YoY Order `%`; Category Profit Margin `%`; Multi-Category Basket Share | Establish category-level margin & discount tracking in Power BI first *(specific profit target omitted because category-level discount/cost splits are unavailable in current outputs)* |

---

## Dashboard Screenshots

> **Note:** Existing Power BI dashboard screenshots are preserved as originally built; overall KPI cards reflect the multi-year dataset (`2020–2025`), while Root Cause comparisons isolate `2024` vs. `2025`.

### 1. Executive Overview
![Overview](Screenshots/overview.png)

### 2. Revenue Root Cause Analysis (2024 vs. 2025)
![Revenue Root Cause](Screenshots/root_cause.png)

### 3. Product Profitability Concentration (Pareto)
![Profitability Analysis](Screenshots/profitability_analysis.png)

### 4. Customer Conversion Funnel
![Funnel Analysis](Screenshots/funnel_analysis.png)

### 5. Discount Impact & Margin Erosion
![Discount Impact](Screenshots/discount_impact.png)

### 6. Top Products & Acquisition Source Performance
![Product Analysis](Screenshots/product_analysis.png)

### 7. Customer Retention & Repeat Value
![Customer Retention](Screenshots/customer_retention.png)

---

## Repository Structure & Tech Stack

- **Repository Files:**
  - [README.md](README.md) — Commercial case study, reconciled financial bridges, and measurable recommendations.
  - [ecommerce_analysis.ipynb](ecommerce_analysis.ipynb) — Python data profiling, validation, and MySQL/CSV preparation notebook.
  - [Screenshots/](Screenshots/) — Power BI dashboard exports (`7` views).
- **Tech Stack:** Python (`Pandas`, `NumPy`, `SQLAlchemy`), MySQL, Power Query, DAX, Power BI.
