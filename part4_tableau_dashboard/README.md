# Part 4 – Tableau Executive Dashboard

## Retail Sales Performance Analysis

---

## Business Problem Summary

The retail leadership team requires an executive dashboard to monitor sales performance, profitability, customer segments, category performance, shipping performance, discount impact, and return patterns. The goal is to identify business opportunities and risks to support data-driven decision making.

---

## Dataset Description

- File: dashboard_sales_data.xlsx
- Total Orders: 4,200
- Time Period: 2024 to 2026
- Regions: North, South, East, West
- Categories: Furniture, Office Supplies, Technology
- Customer Segments: Consumer, Corporate, Home Office
- Ship Modes: First Class, Same Day, Second Class,
  Standard Class
- Key Fields: Sales, Profit, Discount, Quantity,
  Return Flag, Delivery Days, Campaign Channel

---

## Tableau Workbook Description

- File: executive_dashboard.twbx
- Contains 7 individual worksheet views
- Contains 1 executive dashboard
- Contains 3 KPI cards
- Contains 3 interactive filters
- Contains 1 dashboard action filter

---

## Calculated Fields Created

| Field                 | Formula                                                                                            |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| Profit Margin         | Profit / Sales                                                                                     |
| Cost                  | Sales - Profit                                                                                     |
| Average Order Value   | Sales / COUNTD(Order ID)                                                                           |
| Return Rate           | SUM(Return Flag) / COUNT(Order ID)                                                                 |
| Shipping Delay Bucket | IF delivery_days <= 2 THEN Fast ELSEIF <= 4 THEN Standard ELSEIF <= 6 THEN Slow ELSE Very Slow END |

---

## Dashboard Components

| Sheet                       | Purpose                                   |
| --------------------------- | ----------------------------------------- |
| Sales Trend View            | Monthly sales trend with trend line       |
| Regional Performance View   | Sales and profit by region                |
| Category Profitability View | Sub-category profit with diverging colors |
| Customer Segment View       | Sales and profit by segment               |
| Shipping Performance View   | Heat map of ship mode vs delay            |
| Discount vs Profit View     | Scatter plot showing discount impact      |
| Return Analysis View        | Returns by category and segment           |

---

## Filters and Interactions

| Filter           | Type                                 |
| ---------------- | ------------------------------------ |
| Region           | Multi-select checkbox                |
| Category         | Multi-select checkbox                |
| Customer Segment | Multi-select checkbox                |
| Dashboard Action | Click any chart to filter all others |

---

## Key Business Insights

1. South region leads with highest sales.
2. Furniture is loss-making across all sub-categories.
3. Technology is most profitable category.
4. Higher discounts directly reduce profit.
5. Standard Class shipping causes most delays.
6. Home Office segment has highest sales volume.
7. Furniture has highest return rate.
8. Sales trend is flat with no organic growth.

---

## Dashboard Story Summary

The retail business generates ₹217.02M in sales with ₹33.31M profit across 4,200 orders. Technology drives profitability while Furniture creates losses and returns. South region outperforms all others. Discount strategy needs urgent review as high discounts destroy margins. Standard Class shipping delays create customer experience risk.

---

## Assumptions and Limitations

- All data is assumed to be accurate as provided.
- Profit margin targets are not defined in dataset.
- Competitor data is not available for benchmarking.
- Customer acquisition cost is not included.
- Dashboard covers 2024 to 2026 period only.
- Return Flag is binary (0 or 1) only.

---

## Screenshots Included

| File                            | Content                      |
| ------------------------------- | ---------------------------- |
| full_dashboard.png              | Complete executive dashboard |
| sales_trend_view.png            | Monthly sales trend chart    |
| regional_performance_view.png   | Regional sales and profit    |
| category_profitability_view.png | Category profitability chart |
| filter_interaction_view.png     | Filter interaction evidence  |
