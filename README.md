# Retail Analytics: Inventory, Demand Planning & Customer Insights (SQL)

A PostgreSQL portfolio project spanning two analytical domains for a retail/apparel business: **inventory optimization & demand forecasting** (stock levels, sell-through, fulfillment) and **customer & marketing analytics** (RFM segmentation, churn, acquisition economics).

The analysis moves through fifteen business questions that a retail analytics team would realistically field — from "what's overstocked?" to "which channel has the best CAC-to-CLV ratio?" — using progressively more advanced SQL techniques (chained CTEs, window functions, statistical aggregates, and conditional aggregation).

---

## Business Questions Answered

**Inventory & Demand Planning**

1. Which SKUs/categories are overstocked vs. understocked by warehouse/region?
2. What's the stock-to-sales ratio by category — what's not moving?
3. What % of revenue comes from the top 10% of products (revenue concentration)?
4. What's the on-time delivery rate by carrier, region, and warehouse?
5. Is there a correlation between product rating and return rate?
6. How many days of inventory remain per product, based on recent sales velocity?
7. Which sizes sell out fastest (size-curve analysis)?
8. Which SKUs are markdown/clearance candidates (aged stock, low sell-through)?
9. How accurate were seasonal demand forecasts vs. actual sales?
10. How has actual-vs-estimated delivery performance trended month over month?
11. How do warehouses compare on fulfillment efficiency (processing time, on-time rate, shipping cost, damage rate)?

**Customer & Marketing Analytics**

12. How do customers segment by Recency, Frequency, and Monetary value (RFM)?
13. What's the churn rate by acquisition channel?
14. What's the conversion rate between first-time and repeat purchasers?
15. Which marketing channel/campaign drove each order, and how does Customer Acquisition Cost (CAC) compare to Customer Lifetime Value (CLV) by channel?

## Schema Overview

| Table | Role |
|---|---|
| `products` / `product_categories` | Product catalog and category hierarchy |
| `product_skus` | SKU-level detail (size, creation date) under each product |
| `customers` | Customer profile and acquisition channel |
| `orders` / `order_items` | Order headers and line-item sales |
| `inventory` | Stock quantity by SKU/warehouse, restock dates |
| `warehouses` | Warehouse name, city, state per fulfillment location |
| `shipments` | Carrier, shipping cost, damage flag, and delivery tracking per order |
| `returns` | Returned order items |
| `reviews` | Product ratings |
| `demand_forecast` | Forecasted monthly demand by product |
| `marketing_campaigns` | Campaign, channel, and budget detail |

## Key SQL Techniques Demonstrated

- **Multi-CTE pipelines** — breaking multi-step business logic (sales → stock → ratio) into readable, chained CTEs
- **Window functions** — `NTILE()` for decile-based revenue concentration analysis
- **Statistical aggregates** — `CORR()` to quantify the rating/return-rate relationship
- **Conditional aggregation** — `FILTER (WHERE ...)` for on-time delivery rate instead of `CASE WHEN` inside `SUM`
- **Safe division** — `NULLIF()` guarding every ratio calculation against divide-by-zero
- **Correlated date logic** — `(SELECT MAX(order_purchase_timestamp) FROM orders) - INTERVAL '90 days'` to build a rolling recency window without hardcoding dates
- **Type precision** — explicit `::numeric` and `::date` casts before rounding or subtracting timestamps
- **NULL-safe joins** — `COALESCE()` to zero-fill products/SKUs with no sales, returns, or stock activity
- **Sample-size guards** — minimum sales/review thresholds before computing rates, to avoid noisy small-sample outliers
- **Business-metric derivation** — stock-to-sales ratio, sell-through %, days-of-inventory-remaining, and forecast absolute-error % as reusable analytical patterns
- **RFM scoring** — three independent `NTILE(5)` window functions (recency, frequency, monetary) computed in a single pass over the same customer base
- **First-touch attribution** — joining each order back to a customer's *first* order timestamp to correctly credit acquisition to the originating campaign, rather than crediting every later order too
- **Anchored "as-of" date logic** — using a fixed reference date tied to the dataset's generation point (documented inline) instead of `CURRENT_DATE`, so churn/recency results stay reproducible on static data
- **Duration math via `EXTRACT(EPOCH FROM ...)`** — converting a timestamp difference into hours for processing-time metrics, since PostgreSQL interval subtraction alone isn't directly usable in arithmetic
- **Multi-dimension `GROUP BY`** — rolling on-time delivery up by warehouse, region, and carrier simultaneously instead of one dimension at a time
- **Trend analysis with `DATE_TRUNC`** — bucketing delivery performance by month to expose whether fulfillment is improving or degrading over time, rather than reporting one static aggregate

---

## Queries

### 1. Overstocked vs. Understocked SKUs by Category

```sql
WITH stock_sales AS (
    SELECT
        p.product_id,
        pc.category_name,
        SUM(oi.quantity) AS sales
    FROM products AS p
    LEFT JOIN product_categories AS pc
        ON p.category_id = pc.category_id
    LEFT JOIN order_items AS oi
        ON p.product_id = oi.product_id
    GROUP BY
        p.product_id,
        pc.category_name
)
SELECT
    category_name,
    SUM(i.stock_quantity) AS stock,
    SUM(sales) AS sales,
    ROUND(
        SUM(i.stock_quantity)::numeric / NULLIF(SUM(sales), 0),
        2
    ) AS stock_to_sales_ratio
FROM stock_sales AS ss
LEFT JOIN inventory AS i
    ON ss.product_id = i.product_id
GROUP BY
    category_name
ORDER BY
    stock_to_sales_ratio DESC;
```

### 2. Stock-to-Sales Ratio by Category

```sql
WITH sales_per_product AS (
    SELECT product_id, SUM(quantity) AS sales
    FROM order_items
    GROUP BY product_id
),
stock_per_product AS (
    SELECT product_id, SUM(stock_quantity) AS stock
    FROM inventory
    GROUP BY product_id
)
SELECT
    pc.category_name,
    SUM(st.stock) AS total_stock,
    SUM(sp.sales) AS total_sales,
    ROUND(SUM(st.stock)::numeric / NULLIF(SUM(sp.sales), 0), 2) AS stock_to_sales_ratio
FROM products p
JOIN product_categories pc ON p.category_id = pc.category_id
LEFT JOIN sales_per_product sp ON p.product_id = sp.product_id
LEFT JOIN stock_per_product st ON p.product_id = st.product_id
GROUP BY pc.category_name
ORDER BY stock_to_sales_ratio DESC;
```

### 3. Revenue Concentration — Top 10% of Products

```sql
WITH product_sales AS (
    SELECT
        p.product_id,
        p.product_name,
        SUM(oi.price * oi.quantity) AS revenue,
        NTILE(10) OVER (ORDER BY SUM(oi.price * oi.quantity)) AS decile
    FROM order_items oi
    JOIN products p ON p.product_id = oi.product_id
    JOIN orders o   ON o.order_id   = oi.order_id
    WHERE o.order_status <> 'cancelled'
    GROUP BY p.product_id, p.product_name
),
top AS (
    SELECT
        (SELECT SUM(revenue) FROM product_sales) AS total,
        (SELECT SUM(revenue) FROM product_sales WHERE decile = 10) AS top_10
    FROM product_sales
    LIMIT 1
)
SELECT
    ROUND((top_10 / total * 100), 2) AS top_10_pct_of_revenue
FROM top;
```

### 4. On-Time Delivery Rate by Carrier, Region & Warehouse

```sql
WITH on_time AS (
    SELECT
        w.warehouse_name,
        w.state                AS region,
        s.carrier_name,
        o.order_id,
        (o.order_estimated_delivery_date::date - o.order_delivered_customer_date::date) AS delivery_day
    FROM orders o
    LEFT JOIN warehouses w ON o.warehouse_id = w.warehouse_id
    LEFT JOIN shipments s  ON o.order_id = s.order_id
    WHERE o.order_delivered_customer_date IS NOT NULL
)
SELECT
    warehouse_name,
    region,
    carrier_name,
    COUNT(delivery_day)                                        AS total_delivered,
    COUNT(delivery_day) FILTER (WHERE delivery_day >= 0)       AS on_time_delivered,
    ROUND(
        COUNT(delivery_day) FILTER (WHERE delivery_day >= 0) * 100.0
        / NULLIF(COUNT(delivery_day), 0)
    , 1) AS on_time_pct
FROM on_time
GROUP BY warehouse_name, region, carrier_name
ORDER BY on_time_pct DESC;
```

### 5. Correlation Between Rating and Return Rate

```sql
WITH sold_items AS (
    SELECT
        oi.order_item_id,
        p.product_id,
        p.product_name,
        oi.quantity
    FROM products p
    INNER JOIN product_skus ps ON p.product_id = ps.product_id
    INNER JOIN order_items oi  ON ps.sku_id    = oi.sku_id
),
product_sales AS (
    SELECT product_id, product_name, SUM(quantity) AS total_sales
    FROM sold_items
    GROUP BY product_id, product_name
),
product_returns AS (
    SELECT si.product_id, COUNT(r.return_id) AS total_returns
    FROM sold_items si
    LEFT JOIN returns r ON si.order_item_id = r.order_item_id
    GROUP BY si.product_id
),
product_ratings AS (
    SELECT product_id, ROUND(AVG(rating), 2) AS avg_rating, COUNT(*) AS review_count
    FROM reviews
    GROUP BY product_id
),
product_stats AS (
    SELECT
        ps.product_id,
        ps.product_name,
        ps.total_sales,
        pr.total_returns,
        ROUND(pr.total_returns::numeric / ps.total_sales * 100, 1) AS return_rate_pct,
        rt.avg_rating,
        rt.review_count
    FROM product_sales ps
    INNER JOIN product_returns pr ON pr.product_id = ps.product_id
    INNER JOIN product_ratings rt ON rt.product_id = ps.product_id
    WHERE ps.total_sales >= 5      -- sample-size guard
      AND rt.review_count >= 3
)
SELECT
    COUNT(*) AS products_in_sample,
    ROUND(CORR(avg_rating, return_rate_pct)::numeric, 3) AS correlation_coefficient
FROM product_stats;
```

### 6. Days-of-Inventory-Remaining Forecast

```sql
WITH recent_sales AS (
    SELECT
        ps.product_id,
        SUM(quantity) AS units_sold_last_90d
    FROM order_items oi
    INNER JOIN product_skus ps ON oi.sku_id = ps.sku_id
    INNER JOIN orders o        ON o.order_id = oi.order_id
    WHERE o.order_purchase_timestamp >= (SELECT MAX(order_purchase_timestamp) FROM orders) - INTERVAL '90 days'
      AND o.order_status <> 'cancelled'
    GROUP BY product_id
),
current_stock AS (
    SELECT
        ps.product_id,
        SUM(i.stock_quantity) AS total_stock
    FROM inventory i
    JOIN product_skus ps ON ps.sku_id = i.sku_id
    GROUP BY ps.product_id
)
SELECT
    p.product_id,
    p.product_name,
    total_stock,
    COALESCE(units_sold_last_90d, 0) AS units_sold_last_90d,
    ROUND(COALESCE(units_sold_last_90d, 0)::numeric / 90, 2) AS daily_avg,
    CASE
        WHEN COALESCE(units_sold_last_90d, 0) = 0 THEN NULL
        ELSE ROUND(total_stock / ROUND(COALESCE(units_sold_last_90d, 0)::numeric / 90, 2), 1)
    END AS days_of_inventory_remaining
FROM products p
JOIN current_stock cs     ON cs.product_id = p.product_id
LEFT JOIN recent_sales rs ON rs.product_id = p.product_id
ORDER BY days_of_inventory_remaining ASC NULLS LAST;
```

### 7. Size-Curve Analysis — Fastest-Selling Sizes

```sql
WITH sold AS (
    SELECT
        ps.size,
        SUM(oi.quantity) AS sold
    FROM order_items oi
    JOIN product_skus ps ON ps.sku_id = oi.sku_id
    GROUP BY ps.size
),
stock AS (
    SELECT
        ps.size,
        SUM(i.stock_quantity) AS in_stock
    FROM inventory i
    JOIN product_skus ps ON ps.sku_id = i.sku_id
    GROUP BY ps.size
)
SELECT
    s.size,
    st.in_stock,
    s.sold,
    ROUND(s.sold::numeric / (st.in_stock + s.sold) * 100, 3) AS rate
FROM sold s
JOIN stock st ON st.size = s.size
ORDER BY rate DESC;
```

### 8. Markdown/Clearance Candidates

```sql
WITH in_stock AS (
    SELECT sku_id, SUM(stock_quantity) AS stock
    FROM inventory
    GROUP BY sku_id
),
total_sold AS (
    SELECT sku_id, SUM(quantity) AS sold
    FROM order_items
    GROUP BY sku_id
)
SELECT
    ps.sku_id,
    ps.sku_code,
    p.product_name,
    ps.created_date,
    (SELECT MAX(restock_date) FROM inventory) - ps.created_date AS days_sitting,
    COALESCE(s.stock, 0) AS stock,
    COALESCE(ts.sold, 0) AS sold,
    ROUND(
        COALESCE(ts.sold, 0)::numeric
        / NULLIF(COALESCE(ts.sold, 0) + COALESCE(s.stock, 0), 0) * 100
    , 2) AS sell_through_pct
FROM product_skus ps
JOIN products p ON ps.product_id = p.product_id
LEFT JOIN in_stock s   ON s.sku_id  = ps.sku_id
LEFT JOIN total_sold ts ON ts.sku_id = ps.sku_id
WHERE (SELECT MAX(restock_date) FROM inventory) - ps.created_date > 60
  AND COALESCE(ts.sold, 0)::numeric
      / NULLIF(COALESCE(ts.sold, 0) + COALESCE(s.stock, 0), 0) < 0.20
ORDER BY sell_through_pct ASC NULLS FIRST;
```

### 9. Seasonal Buy Accuracy — Forecast vs. Actual

```sql
WITH actual_sales AS (
    SELECT
        ps.product_id,
        DATE_TRUNC('month', o.order_purchase_timestamp)::date AS sales_month,
        SUM(oi.quantity) AS actual_units
    FROM order_items oi
    JOIN product_skus ps ON ps.sku_id = oi.sku_id
    JOIN orders o        ON o.order_id = oi.order_id
    WHERE o.order_status <> 'cancelled'
    GROUP BY ps.product_id, DATE_TRUNC('month', o.order_purchase_timestamp)
)
SELECT
    df.product_id,
    p.product_name,
    df.forecast_month,
    df.forecast_units,
    COALESCE(a.actual_units, 0) AS actual_units,
    (COALESCE(a.actual_units, 0) - df.forecast_units) AS variance_units,
    ROUND(
        ABS(COALESCE(a.actual_units, 0) - df.forecast_units)::numeric
        / NULLIF(df.forecast_units, 0) * 100
    , 1) AS abs_error_pct
FROM demand_forecast df
JOIN products p          ON p.product_id = df.product_id
LEFT JOIN actual_sales a ON a.product_id = df.product_id AND a.sales_month = df.forecast_month
ORDER BY df.forecast_month, abs_error_pct DESC;
```

### 10. Actual vs. Estimated Delivery Time Performance (Trend Over Time)

```sql
SELECT
    DATE_TRUNC('month', o.order_purchase_timestamp)::date AS order_month,
    COUNT(*) AS delivered_orders,
    ROUND(AVG(
        o.order_delivered_customer_date::date - o.order_estimated_delivery_date
    ), 2) AS avg_delivery_delta_days,
    ROUND(
        COUNT(*) FILTER (WHERE o.order_delivered_customer_date::date > o.order_estimated_delivery_date)::numeric
        / COUNT(*) * 100
    , 1) AS pct_late
FROM orders o
WHERE o.order_delivered_customer_date IS NOT NULL
GROUP BY order_month
ORDER BY order_month;
```

### 11. Warehouse-to-Warehouse Fulfillment Efficiency Comparison

```sql
WITH warehouse_fulfillment AS (
    SELECT
        w.warehouse_id,
        w.warehouse_name,
        w.city,
        w.state,
        COUNT(DISTINCT o.order_id) AS total_orders,
        ROUND(AVG(EXTRACT(EPOCH FROM (o.order_delivered_carrier_date - o.order_approved_at)) / 3600), 1) AS avg_processing_hours,
        COUNT(o.order_id) FILTER (WHERE o.order_delivered_customer_date IS NOT NULL) AS delivered_orders,
        COUNT(o.order_id) FILTER (WHERE o.order_delivered_customer_date::date <= o.order_estimated_delivery_date) AS on_time_orders,
        ROUND(AVG(s.shipping_cost), 2) AS avg_shipping_cost,
        ROUND(
            COUNT(*) FILTER (WHERE s.is_damaged)::numeric / NULLIF(COUNT(s.shipment_id), 0) * 100
        , 2) AS damage_rate_pct
    FROM warehouses w
    LEFT JOIN orders o     ON o.warehouse_id = w.warehouse_id
    LEFT JOIN shipments s  ON s.order_id = o.order_id
    GROUP BY w.warehouse_id, w.warehouse_name, w.city, w.state
)
SELECT
    warehouse_name,
    city,
    state,
    total_orders,
    avg_processing_hours,
    delivered_orders,
    ROUND(on_time_orders::numeric / NULLIF(delivered_orders, 0) * 100, 1) AS on_time_pct,
    avg_shipping_cost,
    damage_rate_pct
FROM warehouse_fulfillment
ORDER BY on_time_pct DESC;
```

### 12. RFM Segmentation (Recency, Frequency, Monetary)

```sql
-- Reference date DATE '2026-07-29' matches this dataset's generation anchor.
-- Swap for CURRENT_DATE when using live/production data.

WITH customer_orders AS (
    SELECT
        c.customer_id,
        CONCAT(c.first_name, ' ', c.last_name)   AS full_name,
        MAX(o.order_purchase_timestamp)::date    AS last_purchase_date,
        COUNT(DISTINCT o.order_id)               AS order_count,
        COALESCE(SUM(oi.price * oi.quantity), 0) AS total_spend
    FROM customers c
    LEFT JOIN orders o
        ON c.customer_id = o.customer_id
        AND o.order_status <> 'cancelled'
    LEFT JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY c.customer_id, CONCAT(c.first_name, ' ', c.last_name)
),
rfm_base AS (
    SELECT
        customer_id,
        full_name,
        last_purchase_date,
        COALESCE(DATE '2026-07-29' - last_purchase_date, 99999) AS days_since_last_purchase,
        order_count,
        total_spend
    FROM customer_orders
)
SELECT
    customer_id,
    full_name,
    last_purchase_date,
    days_since_last_purchase,
    order_count,
    total_spend,
    NTILE(5) OVER (ORDER BY days_since_last_purchase DESC) AS r_score,  -- 5 = most recent
    NTILE(5) OVER (ORDER BY order_count ASC)               AS f_score, -- 5 = most frequent
    NTILE(5) OVER (ORDER BY total_spend ASC)                AS m_score  -- 5 = highest spend
FROM rfm_base
ORDER BY total_spend DESC;
```

### 13. Churn Definition & Churn Rate by Segment

```sql
WITH last_activity AS (
    SELECT
        customer_id,
        MAX(order_purchase_timestamp) AS last_purchase_date
    FROM orders
    WHERE order_status <> 'cancelled'
    GROUP BY customer_id
),
churn_flagged AS (
    SELECT
        la.customer_id,
        acquisition_channel,
        la.last_purchase_date,
        DATE '2026-07-29' - la.last_purchase_date AS since_last_purchase_date,
        CASE
            WHEN DATE '2026-07-29' - la.last_purchase_date > INTERVAL '90 days' THEN 1
            ELSE 0
        END AS is_churned
    FROM last_activity la
    LEFT JOIN customers mc ON la.customer_id = mc.customer_id
)
SELECT
    acquisition_channel,
    COUNT(*) AS total_customers,
    SUM(is_churned) AS churned_customers,
    ROUND(SUM(is_churned)::numeric / COUNT(*) * 100, 1) AS churn_rate_pct
FROM churn_flagged
GROUP BY acquisition_channel;
```

### 14. First-Purchase vs. Repeat-Purchase Conversion Rate

```sql
WITH order_type AS (
    SELECT
        customer_id,
        COUNT(DISTINCT order_id) AS total_order
    FROM orders
    WHERE order_status <> 'cancelled'
    GROUP BY customer_id
)
SELECT
    CASE
        WHEN total_order = 1 THEN 'First-purchase'
        ELSE 'Repeat-purchase'
    END AS customer_type,
    COUNT(*) AS num_customer,
    SUM(COUNT(*)) OVER () AS total_cust,
    ROUND(COUNT(*) / SUM(COUNT(*)) OVER () * 100, 2) AS percentage
FROM order_type
GROUP BY
    CASE
        WHEN total_order = 1 THEN 'First-purchase'
        ELSE 'Repeat-purchase'
    END;
```

### 15. Channel Attribution & CAC vs. CLV by Channel

```sql
-- Which campaign/source drove the order?
WITH order_revenue AS (
    SELECT
        order_id,
        SUM((price - discount_amount) * quantity) AS revenue
    FROM order_items
    GROUP BY order_id
)
SELECT
    COALESCE(mc.channel, 'Organic / Direct')  AS channel,
    COALESCE(mc.campaign_name, 'No Campaign') AS campaign_name,
    COUNT(DISTINCT o.order_id)                AS total_orders,
    ROUND(SUM(orv.revenue), 2)                AS total_revenue,
    ROUND(AVG(orv.revenue), 2)                AS avg_order_value
FROM orders o
LEFT JOIN marketing_campaigns mc ON mc.campaign_id = o.campaign_id
LEFT JOIN order_revenue orv       ON orv.order_id = o.order_id
WHERE o.order_status <> 'cancelled'
GROUP BY channel, campaign_name
ORDER BY total_revenue DESC;
```

```sql
-- CAC vs. CLV by channel (first-touch attribution)
WITH first_order AS (
    SELECT
        customer_id,
        MIN(order_purchase_timestamp) AS first_order_ts
    FROM orders
    WHERE order_status <> 'cancelled'
    GROUP BY customer_id
),
-- a customer only counts as "acquired" by a campaign if that campaign
-- was tied to their very FIRST order (first-touch attribution)
acquired_customers AS (
    SELECT
        o.campaign_id,
        COUNT(DISTINCT o.customer_id) AS new_customers
    FROM orders o
    JOIN first_order fo
        ON fo.customer_id = o.customer_id
       AND fo.first_order_ts = o.order_purchase_timestamp
    WHERE o.campaign_id IS NOT NULL
      AND o.order_status <> 'cancelled'
    GROUP BY o.campaign_id
),
campaign_revenue AS (
    SELECT
        o.campaign_id,
        SUM((oi.price - oi.discount_amount) * oi.quantity) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_status <> 'cancelled'
      AND o.campaign_id IS NOT NULL
    GROUP BY o.campaign_id
)
SELECT
    mc.channel,
    SUM(mc.budget)                                                             AS total_spend,
    SUM(COALESCE(ac.new_customers, 0))                                         AS total_new_customers,
    SUM(COALESCE(cr.revenue, 0))                                               AS total_revenue,
    ROUND(SUM(mc.budget) / NULLIF(SUM(COALESCE(ac.new_customers, 0)), 0), 2)   AS cac,
    ROUND(SUM(COALESCE(cr.revenue, 0)) / NULLIF(SUM(COALESCE(ac.new_customers, 0)), 0), 2) AS clv
FROM marketing_campaigns mc
LEFT JOIN acquired_customers ac ON ac.campaign_id = mc.campaign_id
LEFT JOIN campaign_revenue cr   ON cr.campaign_id = mc.campaign_id
GROUP BY mc.channel
ORDER BY cac;
```

---

## Key Learnings

- **`NULLIF` before every ratio** — stock-to-sales, sell-through %, and forecast error % all divide by a value that can legitimately be zero; skipping the guard turns a business gap into a SQL error.
- **`FILTER (WHERE ...)` reads cleaner than `CASE WHEN ... THEN 1 END`** for conditional counts inside the same aggregation pass (used for on-time delivery rate).
- **Anchor "recent" windows to the data, not the clock** — `(SELECT MAX(order_purchase_timestamp) FROM orders) - INTERVAL '90 days'` keeps a rolling-90-day query correct even on a static/historical dataset, instead of hardcoding `NOW()`.
- **`COALESCE` after `LEFT JOIN`, not before** — SKUs/products with zero sales, zero returns, or zero stock need to resolve to `0`, not `NULL`, before they're used in downstream arithmetic.
- **`NTILE()` for concentration analysis** — a clean way to answer "top X% of Y" questions without manually computing percentile cutoffs.
- **Sample-size guards protect correlation results** — requiring a minimum sales count and review count before computing `CORR()` avoids a coefficient driven by one or two noisy low-volume products.
- **First-touch, not last-touch, for acquisition credit** — joining `orders` to a customer's `MIN(order_purchase_timestamp)` ensures CAC is calculated against the channel that actually brought the customer in, not whichever channel happened to touch their most recent order.
- **A documented "as-of" date beats `CURRENT_DATE` for reproducible portfolio work** — pinning RFM/churn calculations to a fixed reference date, with a one-line comment on how to swap it back for live data, keeps results stable for anyone reviewing the query later.
- **Window functions over `GROUP BY` for share-of-total** — `SUM(COUNT(*)) OVER ()` computes each segment's percentage of the whole without a second self-join or subquery.
- **`EXTRACT(EPOCH FROM ...)` to turn intervals into usable numbers** — `order_approved_at` to `order_delivered_carrier_date` is an interval; dividing its epoch seconds by 3600 gives a plain "processing hours" figure that's easy to average and compare across warehouses.
- **Monthly trend beats a single point-in-time average** — grouping delivery delta and late-rate by `DATE_TRUNC('month', ...)` surfaces whether fulfillment is getting better or worse, which a single overall average would hide.
- **One fact table, multiple grouping grains** — the same `warehouses` → `orders` → `shipments` join answers both a carrier/region/warehouse on-time breakdown and a warehouse-only efficiency scorecard, just by changing the `GROUP BY` columns.

## Tools

- **Database:** PostgreSQL
- **Techniques:** CTEs, window functions (`NTILE`, `SUM() OVER ()`), aggregate functions (`CORR`, `FILTER`), date/interval arithmetic (`EXTRACT(EPOCH ...)`, `DATE_TRUNC`), NULL-safe division, first-touch attribution logic

---

*Part of a SQL portfolio demonstrating query design, data cleaning, and business-metric derivation across retail, e-commerce, and OLTP datasets.*
