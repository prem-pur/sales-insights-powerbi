# Sales Insights - Power BI Dashboard

## Overview
Sales analysis dashboard for 2017-2020 covering revenue, 
quantity, markets, customers, and products.

## Live Dashboard
🔗 [View Live Dashboard](https://app.powerbi.com/links/PEeSRmOo0A?ctid=44e3cf94-19c9-4e32-96c3-14f5bf01391a&pbi_source=linkShare)

## Tech Stack
- Power BI Desktop
- MySQL (data source)
- Power Query (ETL)

## Data Cleaning (Power Query)
The following transformations were applied on the 
`sales transactions` table:

| Step | Description |
|---|---|
| Remove -1/0 in sales_amount | Removed invalid/negative sales records |
| Cleanup currency | Kept only INR and USD rows (removed INR\r artifacts) |
| Added norm_sales_amount | Converted USD to INR using rate ×75, INR kept as-is |

## Setup
1. Import `db_dump.sql` into MySQL
2. Open `sale_insights_data_analysis.pbix`
3. Update data source credentials to your MySQL connection
4. Refresh data

## Data Model
- `sales transactions` — fact table
- `sales customers` — customer dimension
- `sales markets` — market/geography dimension
- `sales products` — product dimension
- `sales date` — date dimension
- `BaseMeasures` — DAX measures (Revenue, Sales Qty)

## Key Insights
- Total Revenue: 984.81M INR
- Total Sales Qty: 2M units
- Top Market: Delhi NCR (519.51M)
- Top Customer: Electricalsara (413.33M)
- Revenue trend declining from 2018–2020

## Dashboard Preview

### Desktop View
![Desktop Dashboard](assets/dashboard.png)

### Mobile View
![Mobile Dashboard](assets/mobile_dashboard.png)