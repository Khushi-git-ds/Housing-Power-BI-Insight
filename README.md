# Housing Market Analysis | Power BI & Google BigQuery

Dashboard link : https://app.powerbi.com/links/S6TbD9x71V?ctid=80e8517a-22e7-411f-a9be-edfbbc275d01&pbi_source=linkShare

## Problem Statement

The objective of this project is to analyze the housing market by exploring property prices, sales performance, regional variations, and house-type characteristics using Microsoft Power BI and Google BigQuery.

The housing market involves several factors that influence property prices and sales, including purchase price, offer price, property size, region, sales type, age, and economic indicators such as inflation, yield, and interest rates.

This dashboard provides an interactive analytical view of housing market data through three report pages:

1. Housing Market Overview
2. Sales Performance
3. House Type Analysis

The objective is to understand housing market trends, compare property prices across regions, evaluate sales performance, and identify differences in pricing and property characteristics across different house types.

---

## Steps Followed

- **Step 1: Data Integration**

  The housing market dataset containing approximately 100,000 rows was connected to Microsoft Power BI using Google BigQuery as the data source.

  This established the data connection between Google Cloud and Power BI for further analysis.

- **Step 2: Data Exploration**

  The dataset was explored to understand its structure, available fields, and data categories.

  Important fields used in the analysis included:

  - Year, Quarter, Month, and Day
  - Purchase Price
  - Offer Price
  - Sales Type
  - Region
  - Area and City
  - House Type
  - Age
  - Square Metres (SQM)
  - SQM Price
  - Inflation
  - Yield
  - Interest Rate

- **Step 3: Data Preparation**

  The available data fields were reviewed and organized for analytical use.

  Date-related fields were used to support time-based analysis, while categorical fields such as region, sales type, and house type were used for segmentation and comparison.

- **Step 4: Data Modeling and Analytical Calculations**

  The dataset was structured to support comparisons across different housing market dimensions.

  Analytical calculations and measures were used for:

  - Units Sold
  - Sales in Last 12 Months
  - Median Sales Price
  - Year-over-Year (YOY) Sales Growth
  - Average Price per SQM
  - Offer-to-SQM Ratio
  - Total Sales by Region
  - Average Purchase Price
  - Average Offer Price
  - Average SQM
  - Average SQM Price

- **Step 5: Dashboard Development – Housing Market Overview**

  The first report page was developed to provide an overall understanding of housing market performance.

  The following visualizations were added:

  - Offer Price vs Purchase Price
  - Units Sold (Latest Year & Quarter)
  - Sales in Last 12 Months
  - Median Sales Price by Region
  - YOY Sales Growth by Sales Type

  These visuals help analyze the relationship between offer and purchase prices, overall sales performance, regional price differences, and sales growth across different transaction types.

- **Step 6: Dashboard Development – Sales Performance**

  The second report page focuses on sales performance and regional comparisons.

  The following visualizations were added:

  - Year, Quarter, Month, Day and YTD Sales Data Table
  - Average Price per SQM by Region
  - Offer-to-SQM Ratio by Sales Type
  - Sum of Purchase Price by Age
  - Sales by Region

  These visuals help understand regional sales contributions, property price variations, and differences in offer-to-SQM ratios across sales categories.

- **Step 7: Dashboard Development – House Type Analysis**

  The third report page focuses on comparing property types and their financial characteristics.

  Interactive slicers were added for:

  - Area
  - City
  - Sales Type
  - Region

  The following visualizations were added:

  - Average Purchase Price and Offer Price by House Type
  - Average Inflation, Yield and Interest by House Type
  - Average SQM and SQM Price by House Type

  These visuals help analyze the differences in property pricing, average property size, and economic indicators across different house types.

- **Step 8: Data Visualization and Dashboard Design**

  Different Power BI visuals were used to make the analysis more interactive and understandable.

  Scatter charts were used to explore price relationships, donut charts for regional comparisons, bar charts for category-wise analysis, and line and area charts for sales trend analysis.

  Slicers were included to allow users to explore housing market performance across different areas, cities, sales types, and regions.

---

# Dashboard Analysis & Insights

## 1. Housing Market Overview

This page provides a high-level overview of housing market performance, including sales volume, property prices, regional differences, and sales growth.

### Key Insights

**A. Offer Price vs Purchase Price**

The scatter chart compares offer prices against actual purchase prices.

**Observation:**

- A strong positive visual relationship can be observed between offer prices and purchase prices.
- Most properties are concentrated in the lower price ranges.
- A few properties appear as high-value observations, extending towards the 40M–50M range.

This comparison helps understand how listed offer prices relate to actual property purchase prices.

**B. Units Sold (Latest Year & Quarter)**

- Units sold in the latest year and quarter: 77.

**Observation:**

The dashboard provides a quick view of the number of units sold during the latest available reporting period.

**C. Sales in Last 12 Months**

- Total sales in the last 12 months: 13bn.

**Observation:**

The housing market recorded 13bn in sales over the last 12 months, providing an overview of recent market activity.

**D. Median Sales Price by Region**

| Region | Displayed Value |
|---|---:|
| Jutland | 0.053 |
| Fyn & Islands | 0.031 |
| Zealand | 0.024 |
| Bornholm | -0.050 |

**Observation:**

- Jutland records the highest displayed value at 0.053.
- Fyn & Islands follows at 0.031.
- Zealand records 0.024.
- Bornholm records the lowest displayed value at -0.050.

This comparison highlights regional differences in the selected median sales price metric.

**E. YOY Sales Growth by Sales Type**

| Sales Type | YOY Sales Growth |
|---|---:|
| Auction | 0.29 |
| Regular Sale | -0.21 |
| Other Sale | -0.21 |
| Family Sale | -0.75 |

**Observation:**

- Auction sales show the highest positive growth at 0.29.
- Regular Sale and Other Sale both show negative growth of -0.21.
- Family Sale records the largest negative growth at -0.75.

This indicates that sales performance varies considerably across different transaction types.

---

## 2. Sales Performance

This page focuses on regional sales performance, average property prices, sales categories, and age-related purchase price distribution.

### Key Insights

**A. Average Price per SQM by Region**

The donut chart displays the overall average price per square metre and its regional distribution.

- Overall displayed average: 16.41K.
- Displayed regional values include:
  - 10.6K (18.1%)
  - 13.51K (23.06%)
  - 13.62K (23.25%)
  - 20.85K (35.6%)

**Observation:**

- The highest displayed regional value is 20.85K.
- The lowest displayed regional value is 10.6K.
- The chart highlights differences in average property prices per square metre across regions.

**B. Offer-to-SQM Ratio by Sales Type**

| Sales Type | Displayed Value |
|---|---:|
| Regular Sale | 14.9K |
| Other Sale | 13.7K |
| Family Sale | 11.9K |
| Auction | 11.1K |

**Observation:**

- Regular Sale records the highest displayed value at 14.9K.
- Other Sale follows at 13.7K.
- Family Sale records 11.9K.
- Auction has the lowest displayed value at 11.1K.

This comparison helps identify differences in the offer-to-SQM metric across transaction types.

**C. Purchase Price by Age**

The scatter chart represents the sum of purchase prices across different age values.

**Observation:**

- Most plotted observations are concentrated in the lower age ranges.
- The distribution includes a smaller number of observations at higher age values.
- The chart provides an opportunity to explore how purchase price distribution varies across age.

**D. Sales by Region**

| Region | Total Sales |
|---|---:|
| Zealand | 95bn |
| Jutland | 81bn |
| Fyn & Islands | 15bn |
| Bornholm | 1bn |

**Observation:**

- Zealand contributes the highest displayed sales value at 95bn.
- Jutland follows with 81bn.
- Fyn & Islands contributes 15bn.
- Bornholm records the lowest displayed sales value at 1bn.

This highlights the difference in sales contribution across the four regions.

---

## 3. House Type Analysis

This page provides a detailed comparison of different property types using purchase price, offer price, property size, SQM price, and economic indicators.

Interactive slicers for Area, City, Sales Type, and Region allow the analysis to be explored across different housing market segments.

### Key Insights

**A. Average Purchase Price and Offer Price by House Type**

| House Type | Avg Purchase Price | Avg Offer Price |
|---|---:|---:|
| Farm | 4.5M | 4.4M |
| Villa | 3.7M | 3.6M |
| Townhouse | 3.1M | 3.0M |
| Apartment | 3.0M | 3.0M |
| Summerhouse | 1.2M | 1.2M |

**Observation:**

- Farm properties have the highest average purchase price at 4.5M.
- Villa properties follow with an average purchase price of 3.7M.
- Townhouse and Apartment properties have relatively similar average purchase prices.
- Summerhouse properties have the lowest average purchase price at 1.2M.

The comparison also shows that average offer prices are relatively close to average purchase prices across all displayed property categories.

**B. Average Inflation, Yield and Interest by House Type**

This visualization compares three economic indicators across different property types.

The categories include:

- Farm
- Summerhouse
- Villa
- Townhouse
- Apartment

**Observation:**

- Farm properties show a displayed range of 1.6–4.6 across the three indicators.
- Summerhouse properties show values ranging from 1.8 to 3.9.
- Villa properties show values ranging from 1.8 to 4.3.
- Townhouse properties show values ranging from 1.6 to 4.0.
- Apartment properties show values ranging from 1.3 to 3.6.

The visualization helps compare the economic indicators associated with different property types.

**C. Average SQM and SQM Price by House Type**

| House Type | Average SQM | Average SQM Price |
|---|---:|---:|
| Farm | 198.33 | 22.1K |
| Villa | 154.00 | 24.0K |
| Townhouse | 118.25 | 26.1K |
| Apartment | 87.31 | 34.3K |
| Summerhouse | 70.59 | 20.9K |

**Observation:**

- Farm properties have the largest average area at 198.33 SQM.
- Villa properties have an average area of 154 SQM.
- Apartment properties have a smaller average area of 87.31 SQM but the highest average SQM price at 34.3K.
- Summerhouse properties have the lowest average area at 70.59 SQM.
- Summerhouse properties also record the lowest displayed average SQM price at 20.9K.

This comparison highlights how property size and price per square metre vary across house types.

---

## Overall Project Insights

Based on the three dashboard pages, the following observations can be made:

1. **Regional Sales Performance:** Zealand contributes the highest displayed sales value at 95bn, followed by Jutland at 81bn.

2. **Property Price Relationship:** Offer prices and purchase prices show a positive visual relationship, indicating that higher offer prices generally correspond to higher purchase prices.

3. **Sales Growth by Type:** Auction sales show positive YOY growth of 0.29, while Family Sale records the largest negative growth at -0.75.

4. **Regional Price Variation:** The displayed average price per SQM varies across regions, with regional values ranging from 10.6K to 20.85K.

5. **House Type Comparison:** Farm properties have the highest average purchase price at 4.5M, while Summerhouses have the lowest at 1.2M.

6. **Property Size and SQM Price:** Farm properties have the largest average area, whereas Apartments have the highest average SQM price.

7. **Sales by Region:** Zealand and Jutland together account for the largest displayed regional sales values.

8. **Sales Performance:** The dashboard records 13bn in sales over the last 12 months and 77 units sold in the latest year and quarter.

---

## Conclusion

This project demonstrates how Google BigQuery and Microsoft Power BI can be used together to analyze large-scale housing market data and develop interactive business dashboards.

By combining regional sales analysis, property price comparisons, sales growth metrics, and house-type analysis, the dashboard provides a comprehensive view of housing market performance.

The analysis helps identify regional differences, understand property pricing patterns, compare sales categories, and evaluate how property size and economic indicators vary across different house types.

The project demonstrates the importance of transforming raw housing market data into meaningful insights that can support data-driven decisions in the real estate sector.

---

## Tools & Technologies Used

- Microsoft Power BI
- Google BigQuery
- Microsoft 365
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization

---

## Dashboard Screenshots

### Page 1: Housing Market Overview

![Housing Market Overview](https://github.com/Khushi-git-ds/Housing-Power-BI-Insight/blob/main/Screenshot%202026-12-01%20011544.png)

### Page 2: Sales Performance

![Sales Performance](https://github.com/Khushi-git-ds/Housing-Power-BI-Insight/blob/main/Screenshot%202026-12-01%20011606.png)

### Page 3: House Type Analysis

![House Type Analysis](https://github.com/Khushi-git-ds/Housing-Power-BI-Insight/blob/main/Screenshot%202026-12-01%20011628.png)
---

**Project Category:** Data Analytics | Real Estate Analytics | Market Analysis

**Developed Using:** Microsoft Power BI | Google BigQuery | Microsoft 365
