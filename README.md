# Retail Inventory & Demand Planning Analysis (SQL)

A PostgreSQL portfolio project focused on **inventory optimization, demand forecasting accuracy, and fulfillment performance** for a retail/apparel business selling products across multiple SKUs, sizes, and warehouses.

The analysis moves through nine business questions that a retail analytics or merchandising team would realistically ask — from "what's overstocked?" to "how accurate were our seasonal forecasts?" — using progressively more advanced SQL techniques (chained CTEs, window functions, statistical aggregates, and conditional aggregation).

---

## Business Questions Answered

1. Which SKUs/categories are overstocked vs. understocked by warehouse/region?
2. What's the stock-to-sales ratio by category — what's not moving?
3. What % of revenue comes from the top 10% of products (revenue concentration)?
4. What's the on-time delivery rate by carrier?
5. Is there a correlation between product rating and return rate?
6. How many days of inventory remain per product, based on recent sales velocity?
7. Which sizes sell out fastest (size-curve analysis)?
8. Which SKUs are markdown/clearance candidates (aged stock, low sell-through)?
9. How accurate were seasonal demand forecasts vs. actual sales?

## Schema Overview

| Table | Role |
|---|---|
| `products` / `product_categories` | Product catalog and category hierarchy |
| `product_skus` | SKU-level detail (size, creation date) under each product |
| `orders` / `order_items` | Order headers and line-item sales |
| `inventory` | Stock quantity by SKU/warehouse, restock dates |
| `shipments` | Carrier and delivery tracking per order |
| `returns` | Returned order items |
| `reviews` | Product ratings |
| `demand_forecast` | Forecasted monthly demand by product |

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

### 4. On-Time Delivery Rate by Carrier

```sql
WITH on_time AS (
    SELECT
        carrier_name,
        o.order_id,
        order_estimated_delivery_date,
        order_delivered_customer_date,
        order_estimated_delivery_date::date - order_delivered_customer_date::date AS delivery_day
    FROM orders AS o
    LEFT JOIN shipments AS s ON o.order_id = s.order_id
    WHERE order_delivered_customer_date IS NOT NULL
)
SELECT
    carrier_name,
    COUNT(delivery_day) AS total_delivery,
    COUNT(delivery_day) FILTER (WHERE delivery_day >= 0) AS on_time_delivery,
    ROUND(
        COUNT(delivery_day) FILTER (WHERE delivery_day >= 0) * 100.0 / COUNT(delivery_day),
        2
    ) AS percentage
FROM on_time
GROUP BY carrier_name;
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

---

## Key Learnings

- **`NULLIF` before every ratio** — stock-to-sales, sell-through %, and forecast error % all divide by a value that can legitimately be zero; skipping the guard turns a business gap into a SQL error.
- **`FILTER (WHERE ...)` reads cleaner than `CASE WHEN ... THEN 1 END`** for conditional counts inside the same aggregation pass (used for on-time delivery rate).
- **Anchor "recent" windows to the data, not the clock** — `(SELECT MAX(order_purchase_timestamp) FROM orders) - INTERVAL '90 days'` keeps a rolling-90-day query correct even on a static/historical dataset, instead of hardcoding `NOW()`.
- **`COALESCE` after `LEFT JOIN`, not before** — SKUs/products with zero sales, zero returns, or zero stock need to resolve to `0`, not `NULL`, before they're used in downstream arithmetic.
- **`NTILE()` for concentration analysis** — a clean way to answer "top X% of Y" questions without manually computing percentile cutoffs.
- **Sample-size guards protect correlation results** — requiring a minimum sales count and review count before computing `CORR()` avoids a coefficient driven by one or two noisy low-volume products.

## Tools

- **Database:** PostgreSQL
- **Techniques:** CTEs, window functions (`NTILE`), aggregate functions (`CORR`, `FILTER`), date/interval arithmetic, NULL-safe division

---

*Part of a SQL portfolio demonstrating query design, data cleaning, and business-metric derivation across retail, e-commerce, and OLTP datasets.*
