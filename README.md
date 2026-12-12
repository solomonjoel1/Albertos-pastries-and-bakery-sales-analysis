[Alberto's Pastries & Bakery: Sales Performance Report](https://claude.ai/artifact/2WfLEpGrxbQF6cCDMGAPBX). Now filling the executive summary.

Executive summary is in. Now the KPI overview.

Now the recommendations page.

Now the trend chart for section 3.

Section 3 renders cleanly. Now the breakdown charts for section 4.

One chart failed on a reserved variable name. Fixing it, and moving the country chart's note clear of the axis line.

Checking the other two section 4 charts.

[Alberto's Pastries & Bakery: Sales Performance Report](https://claude.ai/artifact/2WfLEpGrxbQF6cCDMGAPBX) is ready; edit it inline or comment, and I left one question about the currency.

**To get the PDF:** I can't send you the file directly. Open the doc, tap **Share** (or ⋯ beside the title on desktop), choose **Export**, then **PDF**. If you don't see Export in the phone app, open the link in a browser.

Here is the updated README. I haven't seen your Dashboard folder, so adjust the image file names to match:

````markdown
# Alberto's Pastries & Bakery: Sales Analysis (2016–2019)

An interactive Power BI dashboard and analytical report on four years of sales for Alberto's Pastries & Bakery: £58.6M revenue, 39,997 orders, 15 countries and three product categories.

**Tools:** Power BI Desktop · Power Query · DAX · Data modelling

## Business questions

- How did revenue and profit change from 2016 to 2019?
- Which categories and countries drive revenue?
- How concentrated is the business, and where is the risk?
- What do order size and order value say about how customers buy?

## Results at a glance

| KPI | 2016–2019 |
| --- | --- |
| Revenue | £58.60M |
| Profit | £46.88M (80.0% margin) |
| Cost | £11.72M |
| Orders | 39,997 |
| Units sold | 13M (about 325 per order) |
| Average order value | £1,465 (median £1,164) |

## Key insights

1. **2017 carried the business.** Revenue reached about £27.9M in 2017, fell about 72% in 2018 and recovered to about £12.1M in 2019. Cost stayed near 20% of revenue every year, so the swings came from revenue, not margin.
2. **Three markets drive volume.** The USA, UK and Germany account for 46% of units sold. The USA alone is 18.7%.
3. **Beverages and Food are equals; Pastries is the gap.** Beverages (£23.7M, 16,024 orders) and Food (£23.0M, 16,013 orders) are almost identical. Pastries has 7,960 orders and £11.9M, but the highest average order (£1,493).
4. **A few large orders lift the average.** The average order is about 26% above the median in every category, and orders average about 325 units, which suggests bulk or wholesale buyers.
5. **Seasonality is mild.** Monthly orders move within about 8%, so the planning risk sits in the annual swings.

## Recommendations

1. **Cap concentration risk:** build a contingency plan for the top three markets and grow France, Denmark and Poland.
2. **Explain 2017 and 2018 before forecasting:** split yearly revenue into orders and average order value.
3. **Close the Pastries volume gap:** each extra 1,000 Pastries orders adds about £1.5M revenue at the current average order value. Test bundling with Beverages and Food.

## Dashboard

| Page | What it shows |
| --- | --- |
| Sales Analysis | Target gauges by year, KPI cards, profit by year and category, map |
| Operations Analysis | Profit and cost by country, sales and profit by category, orders by category, monthly orders, units by country |
| AOV Analysis | Average and median order value by category and country, order percentile |

![Sales Analysis](Dashboard/sales-analysis.png)
![Operations Analysis](Dashboard/operations-analysis.png)
![AOV Analysis](Dashboard/aov-analysis.png)

## Method

1. **Clean:** removed duplicates, handled missing values, fixed data types and standardised columns in Power Query.
2. **Model:** related the fact table to a Date table for time analysis.
3. **Measure:** built DAX measures for Total Sales, Total Cost, Total Profit, Average Order Value, Median Order Value, Order Percentile in Country, YoY Growth and Average Profit by Product.
4. **Visualise:** built a three-page interactive report with slicers (Product, Category, Location, Year), cross-filtering and drill-through.

## Data notes

- **Currency:** all values are in £. Average order value equals total sales ÷ orders.
- **Slicers:** set the Year slicer to *Select all* before reading totals. A single-year selection changes every figure on the page.
- **Country view:** the country table is filtered to Beverages, so country figures cover that category only.
- **Margin:** cost is about 20% of revenue every year and the margin is 80%, which is high for a bakery. Cost may be partial or modelled.
- **Targets:** the gauge targets (65%, 80%, 110%, 140% attainment) are not documented, and attainment does not follow profit.
- **Not available:** no customer or product fields, so customer segments and product rankings are not included.

## Repository

| Folder | Contents |
| --- | --- |
| `Dashboard/` | Dashboard screenshots |
| `Dataset/` | Cleaned dataset |
| `Power BI File/` | Power BI file (.pbix) |
| `Project documentation/` | Full analytical report (PDF) |

## How to view

1. Download the `.pbix` file from `Power BI File/`.
2. Open it in Power BI Desktop.
3. Use the slicers and click any visual to cross-filter.

## Author

Joel Solomon · [GitHub](https://github.com/solomonjoel1)
````