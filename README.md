# AdventureWorks Sales Report (Power BI)

Sales, products, customers and returns of a bicycle company: a start page and six pages, from the whole business down to a single product.

![Start page](images/start.png)

**[See all pages in the PDF](AdventureWorks_Report.pdf)**

## Pages

Every page has a navigation bar and a year selector.

| Page | What it answers | Custom visuals |
|---|---|---|
| **Start** | Key figures and a tile for each page | HTML Content |
| **Sales** | Revenue against target by month, orders per day, revenue by country | Power KPI, Tachometer, Stream Graph, Deneb (calendar) |
| **Products** | Units by category, best models, and which subcategories come back | Sunburst, Enhanced Scatter, Deneb (lollipop) |
| **One product** | Drill through from any product, with a slider that tests a new price | Line Dot, Deneb |
| **Customers** | Who buys, by occupation, income, education and family | Tornado, Mekko, Aster Plot, Deneb (waffle, dumbbell) |
| **Countries** | Revenue, order value and product mix of six countries | Sankey, Deneb (radial bars, bubbles) |
| **Returns** | What comes back, how often and what it is worth | Word Cloud, Tachometer, Deneb (lollipop) |

![Sales page](images/sales.png)

![Countries page](images/countries.png)

<details><summary>See the other pages</summary>

![Products page](images/products.png)

![One product page](images/one-product.png)

![Customers page](images/customers.png)

![Returns page](images/returns.png)

</details>
## What the data shows

January 2015 to June 2017:

- **$24.9M revenue and $10.5M profit** from 25,164 orders and 17,416 customers.
- **Bikes bring in 95% of revenue**, while accessories appear in the most orders (16,983).
- **The United States ($7.9M) and Australia ($7.4M)** make up 62% of revenue.
- **2.2% of units sold are returned.** Bikes have the highest rate, 3.1%.
- **June 2017 revenue was $1.83M**, 3.3% above May and 6.1% below its target (the month before plus 10%).
- **One customer in three came back** (33.6%) for another order.

## How it is built

- **Star schema**: sales and returns tables linked to calendar, customers, products, subcategories, categories and territories.
- **56 DAX measures**: 30 for the business figures, 13 for the new pages, and 13 that draw the headers and cards in HTML. They cover year to date, previous month, 10 and 90 day rolling totals, targets, return rate and adjusted price.
- **What-if parameter** for the price and **drill through** to a product.

## Files

| File | Content |
|---|---|
| `AdventureWorks_Report.pbix` | The report, with the data already loaded |
| `AdventureWorks_Report.pdf` | All seven pages, to view without Power BI |
| `AdventureWorks_*.csv` | The lookup and returns tables |
| `AdventureWorks-Storytelling.ppsx` | A slide show of the live report. It needs access to the published report |

## Open it

Download `AdventureWorks_Report.pbix` and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free). It works right away with the data inside it. The custom visuals are free and load from Microsoft AppSource, so stay online the first time. The yearly sales files are not in this repository, so the sales table cannot be refreshed from here.

## About the data

AdventureWorks is Microsoft's sample company. The data is fictional.

## Author

**Hussam Elkhawad**, Business Intelligence Consultant
[LinkedIn](https://www.linkedin.com/in/hussam-elkhawad/) | [GitHub](https://github.com/HussamElkhawad)
