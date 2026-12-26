# AdventureWorks Sales Report (Power BI)

Sales, profit and returns of a bicycle company, from the executive view down to a single product.

![Executive summary](images/executive-summary.png)

## Pages

| Page | What it answers |
|---|---|
| **Exec Summary** | Monthly revenue, orders and returns against their goals, best products, and orders by category, subcategory and country |
| **Product Detail** | Drill through from any product: this month against target, weekly profit with a forecast, weekly returns, and a price slider that shows the effect on profit |

![Product detail](images/product-detail.png)

## What the data shows

January 2015 to June 2017:

- **$24.9M revenue and $10.5M profit** from 25,164 orders and 17,416 customers.
- **Bikes bring in 95% of revenue**, while accessories appear in the most orders (16,983).
- **The United States ($7.9M) and Australia ($7.4M)** make up 62% of revenue.
- **2.2% of units sold are returned.** Bikes have the highest rate, 3.1%.
- **June 2017 revenue was $1.83M**, 3.3% above its goal. Orders were 0.9% below theirs.

The report itself opens on 2016 and 2017.

## How it is built

- **Star schema**: sales and returns tables linked to calendar, customers, products, subcategories, categories and territories.
- **30 DAX measures**: year to date, previous month, 10 and 90 day rolling totals, targets, return rate and adjusted price.
- **What-if parameter** for the price, **drill through** to a product, and a **phone layout** for both pages.

## Files

| File | Content |
|---|---|
| `AdventureWorks_Report.pbix` | The report, with the data already loaded |
| `AdventureWorks_Report.pdf` | Both pages, to view without Power BI |
| `AdventureWorks_*.csv` | The lookup and returns tables |
| `AdventureWorks-Storytelling.ppsx` | A slide show of the live report. It needs access to the published report |

## Open it

Download `AdventureWorks_Report.pbix` and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free). It works right away with the data inside it. The yearly sales files are not in this repository, so the sales table cannot be refreshed from here.

## About the data

AdventureWorks is Microsoft's sample company. The data is fictional.
## Author

**Hussam Elkhawad**, Business Intelligence Consultant
[LinkedIn](https://www.linkedin.com/in/hussam-elkhawad/) | [GitHub](https://github.com/HussamElkhawad)
