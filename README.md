# Retail Transaction Analysis: Inventory, Customer Loyalty & Demand Forecast

An end-to-end analysis of ~1.07 million online retail transaction lines (Dec 2009 – Dec 2011). The project cleans the raw data, explores sales behaviour, forecasts the next 6 months of demand with **Prophet**, and segments customers with **RFM scoring + K-Means** to recommend retention campaigns.

> by **Amar Ma'ruf**

<!-- 📷 COVER IMAGE: a summary visual of the project (e.g. the total demand forecast chart from notebook cell 84) -->

<!--![Project cover](assets/cover.png)-->


## Table of Contents

- [Business Objectives](#business-objectives)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Exploratory Data Analysis & Insights](#exploratory-data-analysis--insights)
- [Demand Forecast](#demand-forecast)
- [Customer 360: RFM Segmentation](#customer-360-rfm-segmentation)
- [Unregistered (Guest) Customers](#unregistered-guest-customers)
- [Recommendations Summary](#recommendations-summary)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)
- [Assumptions & Limitations](#assumptions--limitations)
- [References](#references)
- [Author](#author)


## Business Objectives

Analyze the transaction data to help the company:

1. **Manage inventory stock**: know which products to stock up on and which to order just-in-time
2. **Keep customers loyal**: understand customer segments and recommend retention actions
3. **Predict future order items**: forecast demand for the next 6 months

## Dataset

Raw file: `data/raw/retail_transaction_data.csv` ([UK-based online retail transactions](https://www.kaggle.com/datasets/lakshmi25npathi/online-retail-dataset))

| Column | Description |
|---|---|
| `order_id` | Order identifier (prefix `C` = cancelled order) |
| `product_id` | Product identifier |
| `product_description` | Product name |
| `quantity` | Units ordered (negative = cancellation/return) |
| `order_date` | Order timestamp |
| `unit_price` | Price per unit |
| `customer_id` | Customer identifier (missing for guest checkouts) |
| `country` | Customer country |

**Overview (raw data)**

| Metric | Value |
|---|---|
| Rows | 1,067,371 |
| Columns | 8 |
| Unique products | 5,305 |
| Unique customers | 5,942 |
| Unique countries | 43 |
| Unique orders | 53,628 |
| Date range | 2009-12-01 to 2011-12-09 |
| Cancelled lines | 22,951 |
| Missing `customer_id` | 243,007 rows (~22.8%) |
| Missing `product_description` | 4,382 rows |

<!-- 📷 IMAGE (optional): dataset summary tables from notebook cell 8 (numerical & categorical summary) -->
![Dataset summary](/documentation/dataset%20summary.png)

## Project Structure

```
Stock Forecast/                                 
├── data/
│   ├── raw/
│   │   └── retail_transaction_data.csv     # original data
│   └── processed/
│       └── final_retail_transaction.csv    # cleaned & enriched data
│
├── documentation/                          # All image captured for EDA
│
├── src/
│   └── main.ipynb                          # main program
└── README.md
```

## Methodology

All steps live in [`src/main.ipynb`](src/main.ipynb).

### 1. Data cleaning

| Step | Detail |
|---|---|
| Flag cancelled orders | `order_id` starts with `C` **or** `quantity < 0` → `is_cancelled = True` (22,951 lines) |
| Remove corrupted descriptions | Keep only descriptions with at least two upper-case words (regex), removing null/junk entries. 1,067,371 → **1,057,376** rows |
| Standardize product names | 651 product IDs had multiple descriptions. The **longest description** per `product_id` is used as the canonical name |
| Standardize countries | `EIRE` → Ireland, `RSA` → South Africa |
| Missing `customer_id` | **Kept** and treated as a separate *guest* segment instead of dropping 20%+ of the data |
| Fix data types | `order_date` → datetime, `customer_id` → nullable integer |

### 2. Feature engineering

- `continent`: country mapped to Europe, Asia, Oceania, North America, Africa, South America or Unknown
- `hour_bucket`: 4-hour windows (`00:00-03:59` … `20:00-23:59`)
- `order_time`: time extracted from the timestamp
- `revenue = quantity × unit_price`

The cleaned data is exported to `data/processed/final_retail_transaction.csv`.

### 3. Analysis pipeline

```
Clean data → EDA → Demand forecast (Prophet) → Customer 360 (RFM + K-Means) → Recommendations
```

## Exploratory Data Analysis & Insights

### Orders over time and holiday seasons

Successful orders peak in two holiday windows (**Oct–Jan** each year).

<!-- 📷 IMAGE: weekly successful vs cancelled orders, holiday windows highlighted (notebook cell 57) -->
![Orders over time](/documentation/successful%20order.png)

### Top products: 2010 vs 2011 holiday season

Compares the top 10 products in Oct–Dec 2010 vs Oct–Dec 2011.

- **6 products appear in both seasons**: proven evergreen sellers
- In 2011 demand concentrated heavily into just **2 products** (a winner-takes-most pattern), so the rest of the catalog is more trend-dependent and harder to predict
- **Action:** guarantee inventory for the 6 recurring items each holiday season; move one-season products to a lean just-in-time ordering model

<!-- 📷 IMAGE: top 10 products 2010 vs 2011, common products highlighted (notebook cell 54) -->
![Top products by season](/documentation/top%20product%202010-11.png)

### Revenue and revenue per customer by country

- The **UK** generates by far the highest total revenue (**£17.7M**) but a low revenue per customer (**£3,308**)
- **Ireland** has the highest revenue per customer (**£132,886**, ~40x the UK): a tiny base of very high-value bulk buyers
- **Netherlands** shows the same pattern at a smaller scale (£25,192 per customer); **Australia** sits in a sweet spot of volume and spend (£11,331 per customer)
- **Actions:** protect Irish accounts with dedicated account managers, look for buyers with a similar profile, reduce dependence on UK volume, and re-evaluate low-revenue, low-spend markets such as Spain and Sweden

<!-- 📷 IMAGE: revenue vs revenue per customer, top 10 countries (notebook cell 58) -->
![Revenue by country](/documentation/rev%20per%20cust%20vs%20rev%20total.png)

### Average Order Value (AOV)

- Overall AOV: **517.40** (the UK alone: 485.57 across 36,198 orders)
- Distant markets have much higher AOV: **Australia (£1,789)** and **Asia (£1,256)**, versus North America (£501) and Europe (£491). Africa (£824) and South America (£705) also show spending willingness
- Countries with fewer than 10 orders (e.g. Bermuda, n=1) are too small to draw conclusions from
- **Actions:** invest in high-AOV markets, use bundles or minimum-order incentives ("free shipping over £600") in Europe and North America, resolve fulfilment friction in Africa and South America, and retain European volume with loyalty programs

<!-- 📷 IMAGE: orders & AOV over time, AOV by country and by continent (notebook cell 62) -->
![AOV analysis](/documentation/aov.png)

### Peak order hours

There are **no orders between 00:00 and 03:59**. The peak ordering window is highlighted in the chart.

<!-- 📷 IMAGE: orders by hour bucket (notebook cell 66) -->
![Peak order hours](/documentation/peak%20hour.png)

### Top products by continent

The top 3 products per continent with their share of that continent's quantity are tabulated in the notebook (cell 67).

<!-- 📷 IMAGE (optional): styled top-3 products per continent table (notebook cell 67) -->
![Top products by continent](/documentation/top%203%20product%20each%20continent.png)

## Demand Forecast

**Goal:** predict demand for the next 6 months (26 weeks: **2011-12-18 → 2012-06-10**).

### Approach

1. Aggregate successful (non-cancelled) quantity into **weekly** totals
2. Check stationarity (ADF test, p-value = 0.967 → **not stationary**)
3. Use **Prophet** because it handles non-stationary data, trend, seasonality and holidays with little configuration
4. Hold out the last 26 weeks as a test set, evaluate, then refit on the full history and forecast ahead
5. Distribute the total weekly forecast to each product by its **historical share of quantity**

<!-- 📷 IMAGE: weekly quantity with rolling mean and std (notebook cell 73) -->
![Quantity over time](/documentation/quantity%20overtime.png)

### Model tuning

| Version | Setup | MAE | RMSE | MAPE |
|---|---|---|---|---|
| Baseline | Prophet, yearly seasonality | 25,540 | 32,342 | 19.9% |


![Demand forecast](/documentation/demand%20forecast.png)

<!-- 📷 IMAGE: total demand forecast with train/test split and confidence band (notebook cell 84) -->

| Version | Setup | MAE | RMSE | MAPE |
|---|---|---|---|---|
| **Tuned** | UK holidays (±7 day window), `changepoint_prior_scale = 0.05`, yearly seasonality `fourier_order = 5` | **16,971** | **24,552** | **12.36%** |

![Demand forecast](/documentation/demand%20forecast%20tuned.png)

The tuned model came from a grid search over `changepoint_prior_scale` (0.01, 0.05, 0.1, 0.5) and `fourier_order` (5, 10, 15, 20).
### Stock-up output

| | Items |
|---|---|
| Products forecasted | 4,699 |
| Products that need to be **stocked up** (forecast > 0) | **4,068** |
| Products to **stop restocking** (forecast = 0) | **631** |

The top 10 forecasted products are compared with the same period of the previous year (2010-12-18 → 2011-06-10).

## Customer 360: RFM Segmentation

**Goal:** understand customer behaviour to increase retention.

### RFM definition

| Metric | Meaning |
|---|---|
| **Recency** | Days since the last purchase (snapshot = last order date + 1 day) |
| **Frequency** | Number of distinct orders |
| **Monetary** | Total spend |

Customers with zero or negative monetary value (refund/return only) are separated. **5,836** customers have positive spend. A `cancel_rate` (share of cancelled lines) is added as a fourth feature.

### Distribution and outliers

- Over **60% of customers made only 1–2 purchases** (a one-time buyer problem)
- Recency shows two groups: recently active (0–100 days) and dormant (~300–400 days)
- Monetary has extreme outliers (up to ~$600,000). The distributions are log-transformed (`log1p`) to reduce skew

<!-- 📷 IMAGE: RFM distributions before and after log transform (notebook cell 99) -->
![RFM distributions](/documentation/rfm%20distribution.png)

### B2B / wholesale customers

Customers above the **99th percentile of monetary** value (**59 customers**) behave like wholesale buyers:

- ~**8x** more units per order
- ~**6x** more unique products
- ~**15x** more orders than normal customers

They are modelled as a separate **B2B / Wholesale** segment. The remaining **5,777** retail customers go into K-Means.

<!-- 📷 IMAGE: high-monetary vs normal customer profile (notebook cell 104) -->
![B2B vs normal customers](/documentation/b2b%20customers.png)

### K-Means clustering

Features (`recency`, `frequency`, `monetary`, `cancel_rate`) are standardized. The elbow method suggests **K = 4** (silhouette score is highest at K = 2).

<!-- 📷 IMAGE: elbow method and silhouette score (notebook cell 111) -->
![Elbow and silhouette](/documentation/elbow.png)

| Segment | Description |
|---|---|
| **Champions** | Recent buyers, but with low-to-medium frequency |
| **Loyal Customers** | Repeat buyers |
| **At Risk** | Historically high frequency and spend but now disengaging (**435 customers**) |
| **B2B / Wholesale** | Top 1% by spend, bulk buyers |
| **Refund / Return** | Customers with net-negative spend |

<!-- 📷 IMAGE: RFM segment scatter plots (notebook cell 115) -->
![RFM segments](/documentation/customer%20distribution.png)

<!-- 📷 IMAGE: number of customers per segment (notebook cell 119) -->
![Customers per segment](/documentation/number%20of%20customer.png)

### Campaign priority

| Priority | Segment | Action |
|---|---|---|
| 1 | **At Risk** | Immediate, time-sensitive win-back. A 14-day personalized campaign, highest monetary value first |
| 2 | **Loyal** | Convert to Champions (highest growth potential) |
| 3 | **Champions** | Protect and reward (highest revenue at stake) |
| 4 | **B2B** | Dedicated account management |
| 5 | **Refund** | Investigate first, act second |

Recommended tactics:
- A win-back offer that references each customer's purchase history, rather than a generic discount
- Loyalty points that expire after 60–90 days of inactivity
- Subscriptions, replenishment reminders and seasonal campaigns for Champions

### Product recommendations per segment

Products bought by Champions but not by other segments are recommended to them, ranked by revenue potential.

| Segment | Exclusive products | Products recommended from Champions |
|---|---|---|
| Champions | 127 | n/a |
| Loyal Customers | 34 | 845 |
| At Risk | 56 | 250 |

Paper-craft items appear for both Loyal and At Risk customers because neither segment has ever bought them.

<!-- 📷 IMAGE: top products per segment (notebook cell 128) -->
![Product recommendations by segment](/documentation/product%20recomendation.png)

## Unregistered (Guest) Customers

Rows with no `customer_id` (**236,922 rows** after cleaning) are analysed as a guest segment and compared with registered customers by continent.

- Europe dominates volume, but Oceania, Asia, North America and Africa show that spend quality matters more than quantity
- In **North America and Africa, guests spend more per transaction than registered customers**: likely high-intent one-time bulk buyers who never create accounts
- **Actions:**
  1. Offer a registration incentive right after a guest purchase
  2. Investigate why Oceania has zero guest orders (registration may be forced at checkout)
  3. Add region-specific member perks in North America and Africa
  4. Upsell related products to registered users in Europe and Asia
  5. Open guest checkout in South America (zero guest orders suggests friction)

<!-- 📷 IMAGE: guest vs registered AOV and orders by continent (notebook cell 131) -->
![Guest vs registered](/documentation/unregistered%20customer.png)

## Recommendations Summary

| Objective | Key recommendation |
|---|---|
| **Inventory** | Keep guaranteed stock of the 6 evergreen holiday items; use just-in-time ordering for one-season products; stock up on 4,068 forecasted items and stop restocking 631 |
| **Customer loyalty** | Win back At Risk customers first, grow Loyal into Champions, give B2B customers dedicated account management |
| **Revenue growth** | Protect high-value Irish accounts, invest in high-AOV regions (Australia, Asia), reduce reliance on UK volume |
| **Acquisition** | Convert guest buyers into registered customers, especially in North America and Africa |

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels prophet colorama jupyter

# 3. Put the raw data in data/raw/retail_transaction_data.csv

# 4. Run the notebook
jupyter notebook src/main.ipynb
```

> The notebook reads `data/raw/...` and writes `data/processed/...`. Run it with the **project root** as the working directory, or adjust the paths to `../data/...` when running from `src/`.

## Tech Stack

- **Python**: pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Forecasting**: Prophet, statsmodels (ADF test, decomposition)
- **Machine learning**: scikit-learn (StandardScaler, K-Means, silhouette score)
- **Jupyter Notebook**

## Assumptions & Limitations

- Missing `customer_id` is *assumed* to be guest checkout. This cannot be confirmed from the data alone.
- The dataset has ~2 years of history, so the model cannot confidently predict extreme demand peaks.
- Product-level forecasts distribute the **total** weekly forecast by each product's historical share. They do not model each product separately, so they will not capture product-specific trends.
- Weekly totals and counts in the order charts are based on transaction **lines** (rows), not distinct orders.
- Countries with very few orders (e.g. Bermuda) give unreliable AOV figures.
- Currency: charts and insights are shown in £, while some notebook printouts use `$`.

## References

- Pandas, Matplotlib / Seaborn, Prophet and Scikit-Learn documentation
- [Time Series Analysis: A Complete Guide (Kaggle)](https://www.kaggle.com/code/andreshg/timeseries-analysis-a-complete-guide)
- [Getting Started: Predicting Time Series Data with Facebook Prophet (Medium)](https://medium.com/data-science/getting-started-predicting-time-series-data-with-facebook-prophet-c74ad3040525)

## Author

**Amar Ma'ruf**: Data Scientist, Jakarta, Indonesia

<!-- Add your LinkedIn / GitHub links here -->
