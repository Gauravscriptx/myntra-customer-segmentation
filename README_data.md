# Dataset Information

## Source

The dataset used in this project is loaded directly from a public Google Sheets URL.
No CSV file is stored in this repository.

**Google Sheets Export URL:**
```
https://docs.google.com/spreadsheets/d/1_W3Jfp1bTWpPFmqyGgGXYJGd0rHIV8dD/export?format=csv&gid=501524341
```

This URL is already embedded in the notebook — simply run the notebook and data loads automatically.

---

## Dataset Summary

| Property | Value |
|---|---|
| Name | Myntra Online Retail Dataset |
| Business | Myntra Gifts Ltd. — UK-based online giftware retailer |
| Period | December 2009 – December 2011 |
| Raw Records | 541,909 transactions |
| Columns | 8 |
| Countries | 38 |
| File Encoding | ISO-8859-1 |

---

## Column Descriptions

| Column | Data Type | Description | Notes |
|---|---|---|---|
| InvoiceNo | Object | Unique transaction identifier | Values starting with 'C' = cancellations |
| StockCode | Object | Unique product code | — |
| Description | Object | Product name/description | 0.27% missing values |
| Quantity | Integer | Units per line item | Negative = returns |
| InvoiceDate | Object | Transaction date and time | Converted to datetime during wrangling |
| UnitPrice | Float | Price per unit (GBP) | Some zero-price entries removed |
| CustomerID | Float | Unique customer identifier | ~24.93% missing — rows dropped |
| Country | Object | Customer's country | 38 unique countries |

---

## Data Quality Issues Found

| Issue | Count | Action Taken |
|---|---|---|
| Missing CustomerID | ~135,080 rows (24.93%) | Dropped — cannot attribute to any customer |
| Missing Description | ~1,454 rows (0.27%) | Dropped |
| Cancelled transactions (InvoiceNo starts 'C') | ~9,288 rows | Removed |
| Negative / zero Quantity | Several thousand rows | Removed |
| Zero UnitPrice | Several rows | Removed |
| Duplicate rows | 5,268 | Removed |

---

## After Cleaning

- Approximately **397,000 valid transaction rows** retained
- Approximately **4,300 unique customers** available for RFM analysis
- Data aggregated to **one row per customer** with Recency, Frequency, and Monetary features

---

## Original Data Context

Myntra Gifts Ltd. is a UK-based division that specialises in unique all-occasion giftware sold exclusively through a non-store online platform. The company primarily serves UK-based customers (~90%+ of transactions) with the remainder spread across 37 other countries.
