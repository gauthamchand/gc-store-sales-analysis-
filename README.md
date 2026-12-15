# GC Store Sales Analysis

Excel sales analysis and dashboard for **GC Store**, an online fashion retailer. It covers **31,047 orders** placed across Myntra, Ajio, Amazon and other e-commerce channels in **2022**, with pivot tables, charts and slicers.

## Project Files
| File | Description |
|---|---|
| `GC_store_analysis.xlsx` | Raw data, pivot tables and the annual report dashboard |

## Workbook Structure
| Sheet | Purpose |
|---|---|
| `GC stores` | Raw order data (21 columns) |
| `Detail1` | Drill-down of orders for a single channel |
| `Sheet1` | Pivot tables that feed the charts |
| `report` | Dashboard: "GC Store Annual Report 2026" with 6 charts |

## Dataset
Each row is one order line, with these columns:
- **Order:** Order ID, Date, Month, Status (Delivered / Returned / Cancelled / Refunded)
- **Customer:** Cust ID, Gender, Age, Age Group (Teenager / Adult / Senior)
- **Product:** SKU, Category, Size, Qty
- **Sales:** Channel, Currency (INR), Amount, B2B flag
- **Shipping:** City, State, Postal code, Country

## Key Metrics (Jan to Dec 2022)
| Metric | Value |
|---|---|
| Total orders | 31,047 |
| Total sales | ₹2.12 crore (₹21,176,377) |
| Units sold | 31,237 |
| Average order value | ≈ ₹682 |

## Key Insights
- **Channels:** Amazon leads with 35.5% of orders, followed by Myntra (23.4%) and Flipkart (21.6%). Together they bring in about 80% of orders.
- **Products:** *Sets* are the best-selling category, with 40% of orders and ₹1.05 crore in sales. Kurtas (34%) and Western Dresses (13%) follow.
- **Customers:** 69% of orders are from women. Adults (50%) are the largest age group, then teenagers (30%) and seniors (20%).
- **Geography:** Maharashtra (₹29.9 L), Karnataka (₹26.5 L) and Uttar Pradesh (₹21.0 L) are the top states by sales.
- **Seasonality:** Sales peak in March (₹19.3 L) and are lowest in November (₹16.2 L). Monthly orders stay between about 2,400 and 2,800.
- **Fulfilment:** 92.3% of orders are delivered. Returns (3.4%), cancellations (2.7%) and refunds (1.7%) make up the rest.
- **B2B:** Only 0.6% of orders are B2B.

## Tools Used
Microsoft Excel: Pivot Tables, Pivot Charts, Slicers, data cleaning and dashboard design.

## Dashboard
*(Add screenshots of the `report` sheet here.)*

## How to Use
1. Download `GC_store_analysis.xlsx`.
2. Open it in Microsoft Excel.
3. Go to the `report` sheet for the dashboard, or `Sheet1` for the pivot tables.
