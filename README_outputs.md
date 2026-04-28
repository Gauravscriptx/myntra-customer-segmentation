# Outputs

This folder contains all artefacts produced by the notebook.

---

## `rfm_segments.csv`

The final customer-level output table.

**Columns:**

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Recency | Days since last purchase (lower = more recent) |
| Frequency | Number of unique orders placed |
| Monetary | Total spend in GBP |
| KMeans_Cluster | Raw cluster ID assigned by K-Means (0–3) |
| Segment | Business label: Champions / Loyal Customers / New Customers / At-Risk |

**How to regenerate:**
Run the notebook through Section 7 (ML Model 3 — Cluster Profiling).
The rfm_capped DataFrame with the Segment column is this output.
Save it with:
```python
rfm_capped.to_csv('outputs/rfm_segments.csv', index=False)
```

---

## `charts/`

All 13 EDA charts saved as PNG files.

| File | Chart Description |
|---|---|
| chart_01_top_countries_transactions.png | Top 10 countries by number of transactions (bar) |
| chart_02_monthly_revenue_trend.png | Monthly revenue trend 2009–2011 (line) |
| chart_03_quantity_distribution.png | Distribution of quantity per transaction (histogram) |
| chart_04_unitprice_distribution.png | Distribution of unit price clipped at GBP 20 (histogram) |
| chart_05_top_products_quantity.png | Top 10 best-selling products by quantity (horizontal bar) |
| chart_06_cancellation_rate.png | Normal vs cancelled transactions (pie) |
| chart_07_revenue_by_country.png | Top 10 countries by total revenue (bar) |
| chart_08_avg_order_value_country.png | Top 10 countries by average order value (bar) |
| chart_09_quantity_vs_totalamount.png | Quantity vs total amount scatter (5,000 sample) |
| chart_10_orders_by_hour.png | Number of unique orders by hour of day (bar) |
| chart_11_orders_by_day.png | Number of unique orders by day of week (bar) |
| chart_12_revenue_heatmap.png | Revenue heatmap by year and month |
| chart_13_rfm_distributions.png | RFM feature distributions — Recency, Frequency, Monetary (3 histograms) |

**How to regenerate:**
Add `plt.savefig('outputs/charts/chart_XX_name.png', dpi=150, bbox_inches='tight')`
before each `plt.show()` call in the notebook.
