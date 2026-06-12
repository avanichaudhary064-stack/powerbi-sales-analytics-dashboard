# Power BI Sales Analytics Dashboard

## Project Overview

This project focuses on building an interactive Sales Analytics Dashboard in Power BI using a Star Schema data model. The dashboard provides insights into sales performance, customer behavior, product trends, returns analysis, and time intelligence metrics.

The report includes multiple pages with KPIs, charts, slicers, drillthrough functionality, bookmarks, and conditional formatting for enhanced user experience.


## Dataset Used

### Fact Tables
- Sales_Fact
- Returns_Fact

### Dimension Tables
- Customer_Dim
- Product_Dim
- Date_Dim
- Region_Dim

## Data Modeling

A Star Schema model was implemented with Sales_Fact as the central fact table.

### Relationships

| From Table | Column | To Table | Column |
|------------|---------|-----------|---------|
| Sales_Fact | CustomerID | Customer_Dim | CustomerID |
| Sales_Fact | ProductID | Product_Dim | ProductID |
| Sales_Fact | DateID | Date_Dim | DateID |
| Returns_Fact | SaleID | Sales_Fact | SaleID |
| Customer_Dim | Region | Region_Dim | RegionName |



## DAX Measures

### Basic Measures
DAX
Total Sales = SUM(Sales_Fact[TotalAmount])

Total Orders = COUNTROWS(Sales_Fact)

Total Returns = COUNTROWS(Returns_Fact)

Return Rate =
DIVIDE([Total Returns],[Total Orders],0)

Avg Order Value =
DIVIDE([Total Sales],[Total Orders],0)
```

### Profit Measures

```DAX
Total Cost =
SUMX(
    Sales_Fact,
    Sales_Fact[UnitsSold] *
    RELATED(Product_Dim[Price]) * 0.6
)

Total Profit =
[Total Sales] - [Total Cost]

Profit Margin % =
DIVIDE([Total Profit],[Total Sales],0)
```

### Time Intelligence

```DAX
Sales YTD =
TOTALYTD([Total Sales],Date_Dim[Date])

Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Date_Dim[Date])
)

YOY Growth % =
DIVIDE(
    [Total Sales]-[Sales LY],
    [Sales LY],
    0
)
```

### Additional Measures

```DAX
Total Customers =
DISTINCTCOUNT(Sales_Fact[CustomerID])
```

---

## Dashboard Pages

### Overview Page

Features:

- KPI Cards
  - Total Sales
  - Total Orders
  - Total Returns
  - Profit Margin %
  - Sales YTD
  - YOY Growth %
  - Return Rate

- Sales Trend Analysis
- Sales by Category
- Sales by Region
- Year & Region Slicers

### Screenshot

![Overview](overview.png)



### Sales Detail Page

Features:

- Total Sales KPI
- Total Orders KPI
- Profit Margin KPI
- Top 10 Products by Sales
- Monthly Sales Analysis
- Category-wise Matrix
- Category & Year Filters

##Screenshot

![Sales Detail](sales_details.png)



### Customer Analysis Page

Features:

- Total Customers
- Average Order Value
- Return Rate
- Top Customers by Profit
- Sales by Segment
- Sales by Region
- Segment vs Category Matrix

### Screenshot

![Customer Analysis](Customer_Analysis.png)



### Drillthrough Page

Features:

- Product-level Analysis
- Sales Trend
- Product Details Table
- KPI Summary
- Back Navigation Button

### Screenshot

![Drillthrough](Drillthrough.png)

### Screenshot


![starschema](Star_schema.png)

### Screenshot

![Mobile_overview](Mobile_overview.png)


## Key Features

Star Schema Data Model

DAX Measures

Time Intelligence (YTD, YOY)

Top N Analysis

Drillthrough Functionality

Interactive Slicers

Conditional Formatting

KPI Cards

Bookmarks & Navigation

Customer & Product Insights


## Tools Used

- Power BI Desktop
- DAX
- Power Query
- Data Modeling



## Business Insights

- Track overall sales performance.
- Analyze product-wise revenue contribution.
- Monitor return rates and profitability.
- Compare sales across regions and customer segments.
- Identify top-performing products and customers.
- Evaluate year-to-date and year-over-year performance.



Power BI Data Modeling & Dashboard Project
