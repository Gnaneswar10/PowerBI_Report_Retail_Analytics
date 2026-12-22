# Global Electronics Retail Analytics – Power BI

An interactive Power BI report that analyses sales, product performance and customer behaviour for a global consumer-electronics retailer.

**Tools:** Power BI Desktop · Power Query Editor · DAX · Microsoft Excel

## Business questions

- Which products, brands and categories drive the most revenue and profit?
- How do sales change across months and seasons?
- Which countries, regions and stores generate the highest revenue?
- Who are the customers (location, gender, age) and how do they buy?

## Dataset

Source files are in [`Global+Electronics+Retailer/`](Global+Electronics+Retailer):

| Table | Rows | Contents |
|---|---|---|
| Sales | ~62,900 | Order lines with order and delivery dates, customer, store, product, quantity, currency |
| Customers | ~15,300 | Gender, city, state, country, continent, birthday |
| Products | ~2,500 | Brand, colour, unit cost and price (USD), category and subcategory |
| Stores | 67 | Country, state, size, open date |
| Exchange Rates | ~11,200 | Daily rate of each currency against USD |

Field definitions are in `Data_Dictionary.csv`.

## What I did

1. **Data preparation (Power Query):** cleaned and typed the CSV tables and handled missing delivery dates.
2. **Data modelling:** related Sales to Customers, Products and Stores in a star schema.
3. **DAX measures:** sales, cost, profit, margin, order count, revenue per customer and revenue per product (USD list prices).
4. **Report pages:** executive overview, product analytics and customer analytics, with slicers for drill-down.

## Insights the report surfaces

- Computers are the largest category, at about 35% of revenue
- Customers in the United States bring in about 54% of revenue
- Adventure Works and Contoso are the two largest brands, at about 20% each

## Known limitation

The Sales query in the current `.pbix` keeps one line per order and drops some order dates during type conversion, so the report loads 10,129 of the 62,884 sales lines. The category, country and brand shares above also hold on the full CSV data, but totals and monthly trends in the report are understated. The fix is to remove the duplicate step on Order Number and parse Order Date with the en-US locale.

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `powerbi_project_main.pbix` from this repository and open it.

---

**Author:** Gnaneswar Raju · [LinkedIn](https://www.linkedin.com/in/gnaneswar-raju/) · [GitHub](https://github.com/Gnaneswar10)
