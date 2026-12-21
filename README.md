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
2. **Data modelling:** related Sales to Customers, Products, Stores and Exchange Rates in a star schema.
3. **DAX measures:** revenue, cost, profit, margin, order count and other KPIs.
4. **Report pages:** executive overview, product analytics and customer analytics, with slicers for drill-down.

## Insights the report surfaces

- Top-performing products and the most profitable brands
- Seasonal sales trends across the year
- High-revenue countries, regions and stores
- Customer distribution by geography and demographics

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `powerbi_project_main.pbix` from this repository and open it.

---

**Author:** Gnaneswar Raju · [LinkedIn](https://www.linkedin.com/in/gnaneswar-raju/) · [GitHub](https://github.com/Gnaneswar10)
