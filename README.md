# Supermarket Sales Analysis

An end-to-end data analysis project: from a raw sales file to an interactive Power BI dashboard, business insights and recommendations.

![Dashboard](dashboard/dashboard_screenshot.png)

## Project Overview

A supermarket chain with three branches (Yangon, Mandalay, Naypyitaw) wants to understand **what drives its sales, when customers shop, and where it can grow**. This project analyzes 1,000 transactions from January 1 to March 30, 2019 and delivers:

- An interactive Power BI dashboard with filters by city, product line, payment method and gender.
- A written report with findings, recommendations and limitations.

## Key Metrics

| KPI | Value |
|---|---|
| Total Revenue (incl. 5% tax) | 322.97K |
| COGS | 307.59K |
| Total Orders | 1,000 |
| Units Sold | 5,510 |
| Average Basket | 322.97 |
| Average Rating | 6.97 / 10 |

## Key Findings

1. **Sales are evenly spread.** Branches are within about 4% of each other (106K to 111K) and product lines range from 49K to 56K. No branch or category is failing, so growth must come from basket size and timing.
2. **Naypyitaw leads because of basket size, not traffic.** Its average order is 337 versus 312 in Yangon, which actually has the most orders.
3. **Clear time patterns.** Peak hour is 7 PM, Saturday is the best day, Monday is the weakest (about 48% below Saturday), and there is a slump between 4 PM and 6 PM.
4. **February is not as weak as it looks.** It is 16% below January in total, but only about 7% lower per day because the month is shorter.
5. **Gender preferences differ.** Women buy about 44% more Food and beverages; men buy about 65% more Health and beauty.
6. **Branches have different strengths.** Yangon leads in Home and lifestyle, Naypyitaw in Food and beverages, and Mandalay in Health and beauty.
7. **Membership barely changes behavior.** Members spend only 3% more per order than regular customers.
8. **Ratings do not drive sales.** Correlation between rating and order value is about -0.04.

## Recommendations

- Run offers between 4 PM and 6 PM and staff for the 7 PM peak.
- Use promotions to lift Mondays and other weaker weekdays.
- Localize the product assortment by branch.
- Target promotions by gender and product category.
- Redesign the membership program around basket size or visit frequency.
- Investigate why Mandalay has the lowest rating (6.82).

## Tools

- **Power BI** (data model, DAX measures, dashboard)
- **Python / pandas** (data validation and insight verification)

## Repository Structure

```
supermarket-sales-analysis/
├── README.md
├── data/
│   └── supermarket_sales.csv
├── dashboard/
│   ├── supermarket_dashboard.pbix
│   └── dashboard_screenshot.png
└── report/
    └── Supermarket_Sales_Report.pdf
```

## How to Use

1. Clone or download this repository.
2. Open `dashboard/supermarket_dashboard.pbix` in Power BI Desktop.
3. If the data source path is broken, go to **Transform data > Data source settings** and point it to `data/supermarket_sales.csv`.
4. Use the filters on the left to explore the data.

## Data

The dataset contains 1,000 invoices and 17 columns (branch, city, customer type, gender, product line, unit price, quantity, tax, total, date, time, payment method, COGS, gross margin, gross income, rating). It is a publicly available sample dataset (Kaggle). There are no missing values or duplicates.

## Limitations

- **Gross income is actually the 5% sales tax.** In this dataset the `gross income` column equals the `Tax 5%` column and the margin is a constant 4.76%, so true profitability cannot be compared across branches or products.
- **Revenue includes tax.** Pre-tax sales are 307.59K.
- **Short time window.** About three months of data, so seasonality cannot be assessed.
- **Small sample.** Many segment differences are under 5% and may not be statistically significant.
- **Descriptive analysis only.** The data shows what happened, not why.

## Next Steps

- Add real cost data for genuine profitability analysis.
- Extend the data to 12 months and test seasonality.
- Test the significance of the main differences.
- Build a simple daily sales forecast.

## Full Report

See the complete write-up in [`report/Supermarket_Sales_Report.pdf`](report/Supermarket_Sales_Report.pdf).

## Author

**Mohammed Mahmoud Khalil**
[LinkedIn](https://www.linkedin.com/in/mohamed-khalil-795041339) | [GitHub](https://github.com/moKhalil1907
)
