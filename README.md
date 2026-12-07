# CBRE Real Estate Performance Dashboard

A seven-page Power BI report analysing a real-estate sales portfolio: what sold, where, by property type, at what price and pace, and how profitable and how occupied the portfolio is.

> **Independent student project.** This is a personal data-analysis exercise. It is not affiliated with, sponsored by, or endorsed by CBRE. The CBRE name and wordmark appear in the report as the branding of the exercise.

## The data

The dataset was supplied through **GDG on Campus** as part of a data project. Its original provenance is not documented, so the figures below describe the supplied dataset, not any company's real business.

What the report's visuals reference directly: property records carrying a property ID and a listing ID, city, street, property type, sale price, days on market, annual net operating income, ROI, status, commission percentage, agent name, and month and year fields.

Values visible in the report: property type is one of Residential, Commercial, Rental or Land; status is Active, Pending or Sold; cities include Austin, Charlotte, Chicago, Columbus, Dallas, Denver, Fort Worth, Houston and Indianapolis.

## What the report is built to answer

Whether this portfolio is selling, where and in what, at what pace and price, and how much return and occupancy it is producing. The report answers it in two layers: a headline page of totals and trends, and a detail page of the properties and agents behind those totals, with a button between the two rather than a row of tabs.

## The seven pages

| # | Page | What is on it |
|---|---|---|
| 1 | KPI | Thirteen cards: the whole measure set on one page |
| 2 | CHARTS | Sales by property type, monthly and yearly sales trends, ROI by property type, properties ranked by sale price |
| 3 | CHARTS | Properties ranked by total sales, a sales-versus-days-on-market scatter, average price by property type, ROI and NOI by property type |
| 4 | SLICERS | A map of sales by city, agent sales against commission, and slicers for property type, year and city |
| 5 | Page 5 | Two visuals only: properties by sale price, and a monthly sales line. An unfinished page, left as it is in the file |
| 6 | OVERVIEW | Total sales, average price, days on market and the two growth measures; sales by property type; a US map of sales by city; monthly and yearly trends; city and year slicers; a button through to DETAILS |
| 7 | DETAILS | Average ROI, total profit (NOI) and occupancy rate; properties ranked by sale price and by performance; sales against days on market; agent sales against commission; ROI and NOI by property type; a status slicer; a Back button to OVERVIEW |

The two presentation pages sit on a 1692 x 887 canvas; the working pages are the default 1280 x 720. Dark theme throughout, with a single green (#003F2D) carrying the report.

## The measures

Thirteen measures drive the report. These are their names as the visuals use them:

`Total Sales`, `Total Profit (NOI)`, `AVG Property Price`, `AVG Days On Market`, `Price Per sqft`, `AVG ROI`, `Occupancy Rate`, `Sales Last Month`, `sales last year`, `Monthly Growth %`, `yearly growth %`, `listing count`, `sales count`.

The DAX behind them sits inside the report's compressed data model and is not reproduced here, so this is the list of measures the report uses, not documented formulas. The two growth measures are the ones that do the most work: by name they compare a period against the one before it and against the same period a year earlier, which is what turns a table of sales into a statement about direction.

## What the numbers say

Read off the report itself, on the supplied dataset:

- **$148M** in total sales, at an average property price of **$380K** and **$63.7 per square foot**.
- **Residential carries the portfolio**: $80M of the $148M. Commercial follows at $47M, rental at $19M, land at $3M.
- **The yearly trend rises then falls**: $32M in 2023, a peak of $57M in 2024, $51M in 2025, then $8M in 2026. The report does not say whether the final year is partial.
- **The monthly trend declines steadily**: roughly $17M in August down to about $8M by June.
- **Properties sit on the market a long time**: 276 days on average, alongside 0.32% month-on-month growth and 29% year-on-year growth.
- **Returns look strong and occupancy healthy**: $9.91M in net operating income, an average ROI of 521.9%, and 93% occupancy.
- **Rental edges commercial on return**: 521.1% against 508.8% average ROI across the two types the ROI chart covers.
- **The spread between properties, and between agents, is wide**: the report ranks properties at both ends by sale price and by performance, and ranks agents by sales, where the gap between the top and bottom performer is about $440K.

Those are the dashboard's own outputs on an undocumented dataset. They demonstrate the analysis; they are not a claim about any real market.

## How it was built

Power BI Desktop 2026.02, from the file's own metadata. The analysis layer is the thirteen DAX measures above rather than a set of hard-coded cards, so the same figures respond to the year, city and property-type slicers on every page. Navigation is handled with report-page buttons instead of the default tab strip, which is why the two presentation pages read as one dashboard with a detail view behind it.

## What is not in this repository

- **No .pbix and no screenshots.** The dataset's provenance is not documented and the report carries a third-party brand, so the report file stays out until that is settled. This repository is the written record of the work.
- **No DAX source.** It is inside the compressed model, so it is left out rather than guessed at.
- **No dataset link**, for the same reason as the first point.

Built by [Malak Youssif](https://github.com/youssifmalak19-byte).
