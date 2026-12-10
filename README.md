# MACHI: Café Demand & Profit Intelligence Dashboard

Built by P Haridev, BCA 2026, aspiring BI developer.

A 5-page Power BI dashboard built on simulated café data
(10,000 orders, 27 products, 6 categories, 2025, in INR).
It answers three questions: when do customers come, what do they buy,
and what makes the most money?

## Dashboard pages

### 1. Executive Overview
Revenue, cost, gross profit, margin and orders at a glance.
![Executive Overview]([screenshots/page1-overview.png](https://github.com/haridev7x-coder/-machi-cafe-powerbi-dashboard/blob/main/screenshorts/demand_analysis.png))

### 2. Demand Analysis
Busiest hours and weekdays. Peak is 6 PM and Saturday.
![Demand Analysis](https://github.com/haridev7x-coder/-machi-cafe-powerbi-dashboard/blob/main/screenshorts/demand_analysis.png)

### 3. Product Performance
Best and slowest sellers across 27 products.
![Product Performance](screenshots/page3-products.png)

### 4. Profitability Analysis
Margin by category and product, and which popular items earn less.
![Profitability Analysis](screenshots/page4-profit.png)

### 5. Sales Trends
Monthly, quarterly and cumulative revenue through 2025.
![Sales Trends](screenshots/page5-trends.png)

## Skills shown
- Power Query: data cleaning and shaping
- Data model: star schema (Orders, Order_Details, Products, Customers, Date_Table)
- DAX: CALCULATE, TOTALYTD, DATESINPERIOD, AVERAGEX, MAXX, TOPN, VAR
- Report design: custom theme, navigation, slicers, conditional formatting

## Files
- `MACHI.pbix`: the Power BI report (open with Power BI Desktop)
- `screenshots/`: one image per page

## Data
All data is simulated for learning purposes.
