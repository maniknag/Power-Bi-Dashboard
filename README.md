The Sales Dashboard has a primary “Dashboard” page containing key KPIs and visual summaries, plus supporting visuals for drillthrough or detailed views.
2. Main KPIs (Card Visuals)
Total Sales

Total Profit

Profit Margin (%)

Total Orders

Average Order Value

YoY Sales Growth

These are likely implemented as DAX measures for dynamic calculation.

3. Visuals Used
Clustered Bar/Column Charts → Sales by Product Category / Subcategory

Line & Area Charts → Monthly Sales & Profit Trend

Map Visual → Regional / Country Sales Distribution

Donut / Pie Charts → Market Share by Segment

Table / Matrix → Top Customers, Top Products

Slicers → Date Range, Region, Product Category

4. Interactivity
Date Slicer for dynamic filtering across visuals

Cross-filtering between charts

Likely Drillthrough Pages for customer or product-level deep dives

Tooltips showing additional metrics when hovering over visuals

5. Data Model
Star Schema Structure:

Fact Table: Sales (OrderID, DateKey, CustomerKey, ProductKey, Sales Amount, Profit, Quantity)

Dimension Tables:

DimDate (Calendar for time intelligence)

DimCustomer (Name, Region, Segment)

DimProduct (Category, Subcategory, Product Name)

DimRegion (Country, State, City)

6. Learning Value
This dashboard is perfect for:

Learning data modeling best practices in Power BI

Understanding sales KPI calculations in DAX

Designing professional, interactive visuals

Implementing time intelligence for YoY, MTD, QTD, YTD analysis

Building executive-level dashboards that tell a story
