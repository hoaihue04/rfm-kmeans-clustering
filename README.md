# Online Retail Customer Segmentation with RFM + K-Means

> From raw transaction data to a Power BI dashboard: clustering customers, extracting insights and recommending business actions.

**Tech stack:** Python (pandas, scikit-learn) · PostgreSQL · Star Schema · Power BI (DAX)

---

## 1. Business Problem

An online retailer (United Kingdom) has thousands of customers but does not yet know:

1. Which customer group generates most of the revenue?
2. Which group is at risk of churning but is still worth retaining?
3. Which group has growth potential?
4. Which campaigns to run, when, and with which products?

**Goal:** split customers into clusters with similar behavior so that each cluster gets its own engagement strategy.

## 2. Data

- Source: the **Online Retail II** dataset (transactions from 12/2009 – 12/2011). https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci
- After cleaning: **779,425 transaction rows**, **5,878 customers**, total revenue **≈ 17.37 million**.

**Data quality notes**

| Issue | Handling / impact |
|---|---|
| ~22.8% of raw rows are missing Customer ID | Removed (cannot be attributed to any customer) |
| Some orders are duplicated | Removed to avoid double-counting values |
| Drop `Quantity <= 0` or `Price <= 0` | Stock adjustments, free items, data entry errors. This step also removes all cancelled invoices (codes starting with "C"), since cancellation rows always have a negative `Quantity` |

## 3. Solution Architecture

```
Notebook (Python)            PostgreSQL                         Power BI
┌──────────────────┐   ┌────────────────────────┐   ┌─────────────────────┐
│ Data cleaning    │   │ schema staging         │   │ Import mode         │
│ RFM calculation  │──▶│  transactions_clean    │   │ Star Schema         │
│ K-Means          │   │  customer_rfm_clusters │   │ DAX measures        │
│                  │   ├────────────────────────┤──▶│ 3 dashboard pages   │
└──────────────────┘   │ schema dw (Star Schema)│   └─────────────────────┘
                       │  fact_sales            │
                       │  dim_customer          │
                       │  dim_product           │
                       │  dim_date              │
                       └────────────────────────┘
```

**Design decisions**

- **ELT:** the notebook loads raw data into `staging`, and SQL transforms it into `dw`.
- **Model:** 1 fact table and 3 dimension tables.


### Data Model (Star Schema)

| Table | Key | Main columns |
|---|---|---|
| `fact_sales` | — | invoice_no, invoice_date, customer_id, stock_code, country, quantity, unit_price |
| `dim_customer` | customer_id | recency, frequency, monetary, cluster_id |
| `dim_product` | stock_code | description |
| `dim_date` | date | year, quarter, month_number, month_name, year_month, day_of_week, day_name, is_weekend |

Relationships: `fact_sales` joins `dim_customer` on `customer_id`, `dim_product` on `stock_code`, and `dim_date` on `invoice_date = date`. All three are foreign keys in PostgreSQL.

![Data Model](images/Data%20Model.png)

## 4. Clustering Method

1. Compute **RFM** per customer with a reference date of 2011-12-10:
   - **R**ecency: days since the most recent purchase
   - **F**requency: number of orders
   - **M**onetary: total spend
2. Apply a **Box-Cox** transformation to reduce skewness, then **StandardScaler**.
3. **K-Means with k = 4**.


## 5. Results: 4 Customer Clusters

| Cluster | Name | Recency (days) | Frequency (orders) | Monetary | Role |
|:--:|---|--:|--:|--:|---|
| 2 | Active VIPs | 32 | 15.6 | 8,358 | Core revenue |
| 3 | Lapsed high-value | 287 | 4.4 | 1,564 | Win-back target |
| 0 | New / promising | 40 | 2.4 | 665 | Growth opportunity |
| 1 | Churned | 431 | 1.2 | 284 | Low value |

## 6. Key Insights

1. **Cluster 2 accounts for 28% of customers but generates ~80% of revenue.** They bought recently and very frequently. Retaining this group is the top priority.
2. **Cluster 3 is the best win-back opportunity.** They have not purchased in a long time (~287 days) but used to spend well and placed 4–5 orders.
3. **Cluster 0 is the growth opportunity.** Still buying, but only 2–3 orders so far. The goal is to move them up to cluster 2.
4. **Cluster 1 is low value.** ~431 days without a purchase, mostly one-time buyers; 27% of customers but only ~2.6% of revenue.
5. **27.6% of customers bought only once**, meaning roughly a quarter of customers never came back.
6. **Market:** the UK accounts for ~83% of revenue.

### Seasonality (September–November)

- **In 2010, all four clusters** peaked. **In 2011, only clusters 2 and 0 did** (cluster 2: 83%, cluster 0: 15% of September–November revenue), because customers in clusters 1 and 3 had not returned.
- Best-selling products this season: Regency Cakestand 3 Tier, White Hanging Heart T-Light Holder, Jumbo Bag Red Retrospot, Paper Chain Kit 50's Christmas, Assorted Colour Bird Ornament.


## 7. Recommended Actions

**Overall timeline:** August: prepare inventory and customer lists → September: launch campaigns → October–November: peak season → December–January: post-season follow-up.

| Cluster | Goal | Actions | Timing | Suggested KPIs |
|:--:|---|---|---|---|
| 2 | Retain, increase volume | Direct outreach, pre-orders, prioritize stock for key SKUs, pricing policy for wholesale customers | August–September | Retention rate, revenue per customer |
| 3 | Win back | Remind them of the exact items they bought last season, new-arrival alerts, time-limited offers | August–September (before the peak) | Return rate, recovered revenue |
| 0 | 2nd–3rd purchase, move up to cluster 2 | Cross-sell suggestions, second-order discount, reminders after 30–60 days | October–November | Second-purchase rate, frequency |
| 1 | Low-cost reactivation | One email in early September to the highest-spending subset, no further investment | September | Response rate |

## 8. Power BI Dashboard

| Page | Content | Question answered |
|---|---|---|
| 1. Overview | Revenue KPIs, customer count, revenue over time (with YoY), revenue by country | How is the business doing overall? |
| 2. Customer Segments | Size and revenue by cluster, Recency–Frequency–Monetary scatter | How do the clusters differ? |
| 3. Cluster Detail | Per-cluster drill-down: best-selling products, customer list, trends | Who should we target, and with which products? |

![Overview](images/Overview.png)

![Customer segments](images/Customer%20segments.png)

![Detail](images/Detail.png)
