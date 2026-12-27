# Coffee Shop Sales Dashboard (Power BI)

A one-page Power BI report on first-quarter 2023 sales (January 1 to March 31) for three New York City coffee stores: Astoria, Hell's Kitchen and Lower Manhattan. It tracks monthly trends, compares stores and ranks product types.

![Dashboard](screenshots/dashboard.png)

## The problem

Show, on one page, how sales change by month, how the three stores compare and which product types sell most.

## The data

54,902 transactions from two Excel worksheets (January, February) and one CSV file (March). Fields cover transaction ID, date, time, quantity, store, product ID, unit price and product category, type and detail. The data and the `.pbix` file are not included. The sales records match the January to March part of [Coffee Shop Sales](https://mavenanalytics.io/data-playground/coffee-shop-sales) by Maven Analytics; the file layout used here differs.

## Data model and preparation

1. Loaded the three months as separate Power Query queries.
2. Aligned column headers, standardized inconsistent text and converted text prices to numbers.
3. Appended them into a single `Transactions` table and disabled loading of the monthly queries.
4. Added a `Sales Amount` column for the value of each transaction.

## KPIs

| Measure | Meaning | Value |
|---|---|---|
| Total Sales | Sales revenue | $256,657.61 |
| Units Sold | Units of product sold | about 79K |
| Transaction Count | Number of transactions | about 55K |
| Average Sales per Transaction | Sales per transaction | $4.6748 |

The page also has slicers for month, store location and product category.

## Insights

- March was the strongest month and February the weakest.
- The three stores are close in total sales, with Hell's Kitchen slightly ahead.
- Barista Espresso is the top product type, followed by Brewed Chai tea, Hot chocolate and Gourmet brewed coffee, which stand well above the rest of the top ten.

## Next steps

- Break sales down by hour and weekday to see peak times.
- Compare average transaction value across stores.
- Check whether March growth came from more transactions or larger ones.
