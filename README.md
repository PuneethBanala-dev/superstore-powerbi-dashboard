# Superstore Sales Dashboard (Power BI)

This is a Power BI dashboard I made while learning Power BI. I used the Global Superstore dataset from Kaggle, which has around 51,000 order rows from 2011 to 2014.

I wanted to do a proper project from start to finish: clean the data, set up the tables, write the DAX measures, and then find something useful in the numbers.

## Screenshots

### Sales Overview
![Sales Overview](sales-overview.png)

### Profit Analysis
![Profit Analysis](profit-analysis.png)

## What I did

- Cleaned the data in Power Query. I fixed the data types (Discount was getting rounded to 0 at first), removed columns I didn't need and renamed the messy ones.
- Split the one big table into a Sales table plus Customers, Products, Location and Date tables (star schema).
- Product ID had repeated rows with different name versions, so I removed the duplicates to get one row per product. There was no location ID in the data, so I made my own Location Key from country, state and city.
- Made a Date table with DAX and marked it as the date table.
- Wrote DAX measures for Total Sales, Total Profit, Profit Margin %, Total Orders, Sales LY and Sales YoY %.
- Added slicers for Year, Market and Segment. They filter everything on the page.

## What I found

1. Tables is the only sub-category that loses money, and it also has the highest average discount (around 30%). The discounts probably have a lot to do with it, but I haven't checked other costs like shipping.
2. High sales doesn't always mean high profit. Sean Miller is in the top 10 customers by sales ($35K) but his profit is about -$410.
3. Copiers, Phones and Bookcases bring in the most profit.

## Files

- `Superstore Sales Dashboard.pbix` is the Power BI file. You need Power BI Desktop to open it.
- `sales-overview.png` and `profit-analysis.png` are screenshots of the two pages.

## Tools

Power BI Desktop, Power Query, DAX

## Dataset

Global Superstore dataset from Kaggle.
