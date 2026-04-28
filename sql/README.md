# SQL

`adventure_works.sql` - MySQL script run against the `adventure_works` database.

## What it does

1. Unions `factinternetsales` and `fact_internet_sales_new` into a single `Sales` table.
2. Sets primary keys on each dimension and adds foreign keys from `Sales` to `dimcustomer`, `dimdate`, `dimsalesterritory`, and `dimproduct`. Also links `dimproductsubcategory` to `dimproductcategory`.
3. Looks up product name, customer full name, and unit price from dimensions into `Sales`.
4. Adds derived columns on `Sales`: `Date`, `year`, `monthno`, `monthfullname`, `Quarter`, `Yearmonth`, `weekdayno`, `weekdayname`, `Financialmonth`, `FinancialQuarter`, `productioncost`, `profit`.
5. Runs analytical queries: year / quarter / month sales, total sales and profit, customer count, product count, sales by product, top 10 products, region-wise sales.

## How to run

```sql
source adventure_works.sql;
```

Run from MySQL Workbench or the `mysql` CLI after loading the Adventure Works dim and fact tables into the `adventure_works` schema.
