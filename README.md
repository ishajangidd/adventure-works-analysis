# Adventure Works Analysis

End-to-end analysis of the Adventure Works sales dataset across SQL, Excel, Power BI, and Tableau. Each tool covers the same three views: business/sales performance, customer performance, and product performance.

## Structure

- `sql/` - MySQL script: schema relationships, unioned sales table, derived date and profit columns, analytical queries.
- `excel/` - Workbook with three dashboards built using Power Query, Power Pivot, and pivot charts.
- `powerbi/` - `.pbix` file with three dashboards.
- `tableau/` - Packaged workbook (`.twbx`) with three dashboards.
- `images/` - PNG screenshots of every dashboard.
- `docs/` - Reserved for additional notes.

## Dashboards

Each tool ships three dashboards:

1. **Sales / Business Insights** - revenue, profit, orders, trend by year / quarter / month, region split.
2. **Customer Performance** - customer counts, gender / marital status / education breakdown, top customers, country split.
3. **Product Performance** - sales by category and sub-category, top and bottom products, region split.

## Data

Source: Adventure Works sample dataset (dim and fact tables for customer, date, product, product category, product subcategory, sales territory, internet sales).
