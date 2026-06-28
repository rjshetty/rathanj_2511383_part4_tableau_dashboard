
# Chart Selection Justification

## Part 4 – Retail Executive Dashboard

---

## Chart 1: Monthly Sales Trend – Line Chart

**Question Answered:**
How are sales changing over time?

**Why This Chart Type:**
Line charts are ideal for showing continuous data over time. They clearly show direction, peaks,
and troughs in sales performance.

**Fields Used:**

- X axis: Order Date (Month)
- Y axis: SUM(Sales)
- Analytics: Linear Trend Line

**Design Principle Applied:**
Continuity principle — connecting data points over time shows movement and patterns clearly.

**Mistake Avoided:**
Avoided bar chart for time series as it would make trend direction harder to read.

---

## Chart 2: Regional Sales & Profit – Side by Side Bar

**Question Answered:**
Which region performs best in sales and profit?

**Why This Chart Type:**
Side by side bars allow direct comparison of two measures (Sales and Profit) across multiple
categories (Regions) simultaneously.

**Fields Used:**

- Columns: Region, Measure Names
- Rows: Measure Values
- Color: Region

**Design Principle Applied:**
Comparison principle — placing bars side by side makes relative performance immediately visible.

**Mistake Avoided:**
Avoided pie chart as it cannot show two measures and makes comparison across regions difficult.

---

## Chart 3: Category Profitability – Horizontal Bar

**Question Answered:**
Which categories and sub-categories drive profit or cause losses?

**Why This Chart Type:**
Horizontal bars are ideal when category names are long. Red-Green diverging color clearly shows
profitable vs loss-making sub-categories.

**Fields Used:**

- Rows: Category, Sub-Category
- Columns: SUM(Profit)
- Color: SUM(Profit) with Red-Green Diverging scale

**Design Principle Applied:**
Diverging color principle — red for losses, green for profits makes the story immediately clear.

**Mistake Avoided:**
Avoided treemap as it does not clearly show negative values.

---

## Chart 4: Customer Segment – Side by Side Bar

**Question Answered:**
How do customer segments compare in sales
and profit performance?

**Why This Chart Type:**
Side by side bars allow clear comparison of Sales and Profit across all 3 segments
in a single view.

**Fields Used:**

- Columns: Customer Segment, Measure Names
- Rows: Measure Values
- Color: Customer Segment

**Design Principle Applied:**
Grouping principle — color coding by segment helps distinguish groups instantly.

**Mistake Avoided:**
Avoided stacked bar as it makes comparing individual segment profit harder.

---

## Chart 5: Shipping Performance – Heat Map

**Question Answered:**
Which shipping mode causes the most delays?

**Why This Chart Type:**
Heat maps show the intersection of two categorical variables using color intensity. Perfect for showing
which ship mode and delay bucket combination has the most orders.

**Fields Used:**

- Columns: Shipping Delay Bucket
- Rows: Ship Mode
- Color: COUNT(Order ID)
- Label: COUNT(Order ID)

**Design Principle Applied:**
Intensity principle — darker color immediately draws attention to problem areas.

**Mistake Avoided:**
Avoided line chart as both axes are categorical, not continuous.

---

## Chart 6: Discount vs Profit – Scatter Plot

**Question Answered:**
What is the relationship between discount
level and profit?

**Why This Chart Type:**
Scatter plots are the best chart for showing correlation between two continuous variables.
The trend line makes the negative correlation immediately visible.

**Fields Used:**

- X axis: Discount
- Y axis: Profit
- Color: Category
- Size: Sales
- Analytics: Linear Trend Line

**Design Principle Applied:**
Correlation principle — scatter plot with trend line directly answers whether discount hurts profit.

**Mistake Avoided:**
Avoided bar chart as it cannot show the relationship between two continuous measures
at the individual order level.

---

## Chart 7: Return Analysis – Side by Side Bar

**Question Answered:**
Which category and segment has the highest return rate?

**Why This Chart Type:**
Side by side bars allow comparison of return counts across categories and segments together.

**Fields Used:**

- Columns: Category, Customer Segment
- Rows: SUM(Return Flag)
- Color: Customer Segment

**Design Principle Applied:**
Comparison principle — grouping by category and coloring by segment reveals which combination
has the highest return risk.

**Mistake Avoided:**
Avoided pie chart as it cannot show two dimensions simultaneously.

---

## KPI Cards

**Question Answered:**
What are the top-level business metrics at a glance?

**Why This Format:**
KPI cards provide instant visibility of the most important summary numbers. Leadership can see
total performance without reading any charts.

**Metrics Shown:**

- Total Sales: ₹217.02M
- Total Profit: ₹33.31M
- Total Orders: 4,200

**Design Principle Applied:**
Visual hierarchy — large numbers with small labels create instant readability.

**Mistake Avoided:**
Avoided putting KPI numbers inside charts where they would be harder to find quickly.
