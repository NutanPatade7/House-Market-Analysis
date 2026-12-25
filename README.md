# House Market Analysis (BigQuery + Power BI)

An interactive Power BI report on residential property sales, using data loaded from Google BigQuery. It covers sales trends, regional performance and differences between house types.

## Dataset

- **Table:** `housing_data.House` in Google BigQuery
- **Size:** 100,000 rows
- **Period:** January 1992 to October 2024
- **Market:** Danish housing

| Column group | Fields |
|---|---|
| Sale | `date`, `quarter`, `sales_type`, `purchase_price`, `%_change_between_offer_and_purchase` |
| Property | `house_id`, `house_type`, `year_build`, `no_rooms`, `sqm`, `sqm_price` |
| Location | `address`, `zip_code`, `city`, `area`, `region` |
| Economy | `nom_interest_rate%`, `dk_ann_infl_rate%`, `yield_on_mortgage_credit_bonds%` |

## Data Preparation

**Power Query**

- Missing `city` values replaced with `Unknown`
- Missing `dk_ann_infl_rate%` values replaced with `1.85`
- Missing `yield_on_mortgage_credit_bonds%` values replaced with `1.47`
- `date` converted to the Date type

**Calculated columns**

- `Offer Price` = `100 * purchase_price / (100 - %_change_between_offer_and_purchase)`
- `Age` = years between the sale date and the year the house was built

## Report Pages

### 1. House Market Overview
- Sales in the last 12 months
- Units sold in the latest quarter
- Median sales price change by region
- Year-over-year sales growth by sales type
- Offer price vs. purchase price

### 2. Sales Performance
- Offer price per square metre by sales type
- Year-to-date sales table
- Key influencers of purchase price (house age)
- Average price per square metre by region
- Total sales by region

### 3. House Type Analysis
- Size and price per square metre by house type
- Average inflation, interest and mortgage bond yield by house type
- Average offer and purchase price by house type
- Slicers for region, area and city

## DAX Measures

| Measure | Purpose |
|---|---|
| `Last 12 Month Sales` | Total sales value over the latest 12 months |
| `Units sold in latest Year & Quarter` | Distinct houses sold in the latest quarter |
| `Median Sales Price Change` | Change in median price from the previous year |
| `YOY_Sales_Growth` | Year-over-year growth in sales value |
| `Sales by Region` | Total sales value for each region |
| `TotalYTD Sales` | Year-to-date sales value |
| `Average Price SQM` | Average price per square metre |
| `Offer to SQM Ration` | Total offer price divided by total square metres |

## Tools Used

- Google BigQuery
- Power BI Desktop
- Power Query
- DAX


