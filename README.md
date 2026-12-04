# Nike Sales Analysis Dashboard

What drives Nike's retail sales performance across products, regions, and sales channels?

## Overview
An interactive Power BI dashboard analyzing 9,360 Nike retail sales records across 5 US regions, 6 retailers, and 48 states from 2020 to 2021, covering $8.63M in total sales and 241,984 units sold.

## Key Insights
- Men account for 53.8% of total units sold (130K), compared to 46.2% for women (112K).
- Street Footwear leads product category sales with $3.22M, followed by Apparel ($2.91M) and Athletic Footwear ($2.49M).
- The West region generates the highest revenue ($2.33M), while the Midwest records the lowest ($1.36M).
- Average price per unit is $44.74, ranging from $7 to $110.

## Dashboard Features
- Interactive sales map showing performance across US states and regions.
- Yearly and quarterly sales trend analysis by gender and retailer.
- Product performance comparison by gender and sales method.
- Retailer performance analysis across In-store, Online, and Outlet channels.
- Average price per unit analysis by retailer and product category.
- KPI cards for minimum, maximum, and average unit prices.
- Dynamic slicers: Region, Retailer, Product, and Gender.

## Dashboard Preview

![Nike Dashboard Preview 1](images/Screenshot%202026-12-01%20022639.png)

![Nike Dashboard Preview 2](images/Screenshot%202026-12-01%20022629.png)

## Data Cleaning & Preparation
- Started with the original dataset containing 9,360 records, covering retail transactions from 2020 to 2021, with no missing values or duplicate records.
- In Excel: extracted Gender (Men/Women) from the Product column and split product descriptions into Gender and Product Category, organizing six product types into three main categories: Street Footwear, Athletic Footwear, and Apparel.
- In Power Query: assigned the correct data type to every column (date, whole number, text).
- Created a daily summary table (Day Sales) by aggregating total sales from the main transactions table by invoice date, and validated the aggregated totals against the original dataset.

## Tools & Techniques
- Power BI: interactive dashboard design, maps, KPI cards, and data visualization.
- Power Query: data loading, type conversion, and a daily summary table (Day Sales) aggregated by invoice date.
- Microsoft Excel: data cleaning, gender extraction, and product categorization.

## Dataset
9,360 records covering 2020–2021, including invoice date, product, retailer, region, state, sales method, price per unit, total sales, and units sold.

Source: [Nike Sales Dataset on Kaggle](https://www.kaggle.com/datasets/pavankota2020/nike-sales-dataset)