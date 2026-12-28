# FNB Case Study: Sales Analysis

A data analysis case study on the daily trading of one product sold at a large retail store. The goal is to develop sales metrics, assess performance during promotions and present the insights. The dataset is generic and simulated.

## Dataset

`Sales Case Study.xlsx` has one record per day: 1,053 records from 30 December 2013 to 16 November 2016.

| Column | Description |
|---|---|
| Date | Day on which the sales occurred |
| Sales | Total sales value (Rand) |
| Cost Of Sales | Total cost of sales (Rand) |
| Quantity Sold | Total units sold |

## Objectives

1. Calculate the daily sales price per unit.
2. Calculate the average unit sales price of the product.
3. Calculate the daily % gross profit.
4. Calculate the daily % gross profit per unit.
5. Pick 3 promotion periods, find the price elasticity of demand for each, and judge whether the product performs better or worse at a promotional price.
6. Derive other insights through visuals, reports, dashboards or KPIs.

## Metric definitions

| Metric | Formula |
|---|---|
| Daily price per unit | Sales ÷ Quantity Sold |
| Average unit price | Total Sales ÷ Total Quantity Sold |
| Daily % gross profit | (Sales − Cost Of Sales) ÷ Sales × 100 |
| Daily % gross profit per unit | (Price per unit − Cost per unit) ÷ Price per unit × 100 |
| Price elasticity of demand | % change in quantity ÷ % change in price |

## Insights

**Overall performance (30 December 2013 to 16 November 2016)**

- Sales were R186.9 million against a cost of sales of R194.0 million, a gross loss of R7.1 million (-3.8%).
- The average unit price was R35.40 and the average unit cost was R36.75.
- The product lost money on 607 of 1,053 days (58%).
- Gross margin was negative in every calendar year: -3.0% (2014), -6.1% (2015) and -2.0% (2016, to 16 November).
- Friday and Saturday account for 42% of units sold.
- Days priced above R40 earned a 5.7% gross margin. Every price band at R40 or below made a loss.

**Promotion periods**

Promotions are not labelled in the data, so they were identified from clear price drops. Each period is compared with the days just before it (13 or 14 days).

| Period | Average price | Average daily units | Elasticity | Average daily gross profit |
|---|---|---|---|---|
| 10 to 22 Feb 2015 | R41.17 → R37.71 | 2,556 → 5,687 | -14.6 | -R1,220 → -R13,624 |
| 23 Sep to 6 Oct 2015 | R39.14 → R33.40 | 1,339 → 8,089 | -34.4 | R2,816 → -R36,789 |
| 24 May to 6 Jun 2016 | R42.06 → R34.33 | 1,361 → 7,872 | -26.0 | R7,623 → -R16,381 |

Demand was highly elastic in all three periods. The product **sells better but performs worse** on promotion: volumes rose sharply, while gross profit fell.

## Recommendations

1. Set a minimum promotional price based on the current unit cost, so that units are not sold at a loss by default.
2. Review supplier cost and regular pricing, since the average unit cost is higher than the average selling price.
3. Test shallower and shorter discounts, and judge each one on total gross profit as well as units sold.
4. Plan stock around Friday, Saturday and promotion periods.
5. Record promotion dates and any supplier rebates, so that future promotions can be measured accurately.

**Limitations:** the data covers one product and only cost of sales. Elasticity is a before-and-after estimate, so seasonality or other events may account for part of the change. The price band results show an association and do not prove that raising the price would restore profit.

## Project structure

| Stage | Deliverables |
|---|---|
| 1. Project Description | PDF describing the project; raw data (CSV/Excel) |
| 2. Project Planning | Mind map (PDF/PNG); Gantt chart (PDF/PNG) |
| 3. Data Processing | SQL code file; Excel file |
| 4. Project Presentation and Visualisations | Databricks dashboards |

## Tools

- SQL and Databricks for data processing and dashboards
- Excel for data processing
