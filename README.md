# Customer Segmentation Dashboard (Power BI)

Segmenting 2,212 customers into 4 groups by income and spending behaviour, with an interactive Power BI dashboard to profile each segment and guide targeted marketing.

![Dashboard](images/dashboard.png)

## Project Overview

The goal is to understand different types of customers so that a business can send the right offers to the right people. Using customer demographics, purchase history and channel behaviour, I cleaned the data, created new features, clustered customers in Power BI and visualised the key characteristics of each segment.

## Tools Used

- Power BI Desktop (Power Query, clustering, visuals)
- CSV dataset of customer demographics and purchases

## Dataset

`customer_segmentation.csv` has 2,240 customers and 29 columns, including:

| Type | Columns |
|---|---|
| Demographics | Year_Birth, Education, Marital_Status, Income, Kidhome, Teenhome |
| Spending by category | MntWines, MntFruits, MntMeatProducts, MntFishProducts, MntSweetProducts, MntGoldProds |
| Purchase channels | NumWebPurchases, NumCatalogPurchases, NumStorePurchases, NumDealsPurchases, NumWebVisitsMonth |
| Campaigns | AcceptedCmp1 to AcceptedCmp5, Response, Complain |

## Data Cleaning

- Removed 24 rows with missing Income
- Removed one extreme income outlier (666,666)
- Removed rows with impossible birth years (before 1920)
- Dropped Z_CostContact and Z_Revenue, which have the same value in every row
- Converted Dt_Customer to a date (day-month-year format)
- Result: 2,212 customers

## Feature Engineering

| New column | Formula |
|---|---|
| TotalSpend | Sum of all six Mnt columns |
| TotalPurchases | Web + Catalog + Store purchases |
| Children | Kidhome + Teenhome |
| Age | 2014 - Year_Birth |

## Method

1. Cleaned and transformed the data in Power Query
2. Built a scatter chart of Income against TotalSpend
3. Used Power BI's "Automatically find clusters" with 4 clusters
4. Built visuals to compare the segments: customer count, profile table, spend by product category, purchases by channel, KPI cards and a segment slicer

## Segments

| Segment | Customers | Avg income | Avg spend | Avg children |
|---|---|---|---|---|
| Premium Spenders (Cluster4) | 345 (16%) | 78,770 | 1,682 | 0.26 |
| High-Value Regulars (Cluster1) | 537 (24%) | 67,977 | 974 | 0.71 |
| Mid-Income Moderate Spenders (Cluster3) | 539 (24%) | 51,415 | 343 | 1.25 |
| Low-Income Budget Buyers (Cluster2) | 791 (36%) | 29,761 | 70 | 1.20 |

## Key Insights

- Premium Spenders and High-Value Regulars are 40% of customers but make up about 82% of total spending.
- A Premium customer spends about 24 times more than a Budget customer (1,682 vs 70).
- Spending falls as the number of children rises.
- Wine and meat make up most spending in every segment.
- Age and recency are almost the same across segments, so income and spending separate the groups.

## Recommendations

- **Premium Spenders:** exclusive offers, premium wine and meat bundles, catalog mailings
- **High-Value Regulars:** loyalty rewards and cross-selling to move them towards Premium
- **Mid-Income Moderate Spenders:** family bundles and discounts
- **Low-Income Budget Buyers:** low-cost email reactivation only

## Repository Structure

```
.
├── customer_segmentation.csv
├── Customer_Segmentation.pbix
├── Customer_Segmentation_Dashboard.pdf
├── images/
│   └── dashboard.png
└── README.md
```

## How to Use

1. Download `Customer_Segmentation.pbix` and open it in Power BI Desktop
2. If prompted, point the data source to `customer_segmentation.csv`
3. Click a cluster in the slicer to filter the whole dashboard

## Author
Srimithra S

**[Your Name]**
[LinkedIn](add-your-link) | [GitHub](add-your-link)
