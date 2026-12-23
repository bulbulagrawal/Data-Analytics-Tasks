# **Day 36 — Power BI Dashboard Development**

**Phase 9: Power BI + Data Modeling + DAX**

Today, we bring together everything learned in Days 31–35: Power BI, Power Query, data modeling, DAX, and Time Intelligence to build a complete, interactive business intelligence solution.

The practical project will be an **E-commerce Sales Dashboard for Lotus Electronics**, containing six report pages.

The objective is not simply to create charts. It is to build a professional reporting solution that helps executives, sales managers, customer analysts, product managers, and regional managers make business decisions.

## **1. Learning Objectives**

By the end of this session, you should be able to:

- Design a six-page Power BI dashboard.
- Select appropriate KPIs and visualizations for each page.
- Create interactive slicers and report filters.
- Implement drill-down and drill-through functionality.
- Create report-page tooltips.
- Use bookmarks for navigation and interactive views.
- Understand publishing reports to Power BI Service.
- Understand workspaces and collaboration.
- Understand Row-Level Security (RLS).
- Combine DAX measures and Time Intelligence into a complete dashboard.

## **2. Project Overview — Lotus Electronics**

**Business scenario:**

Lotus Electronics sells electronic products such as laptops, mobile phones, televisions, monitors, keyboards, and accessories through different cities and sales regions.

Management wants a Power BI dashboard to answer questions such as:

- How much revenue are we generating?
- Are sales and profits increasing?
- Which customers generate the most revenue?
- Which products perform best?
- Which regions are underperforming?
- Are we achieving monthly and yearly targets?

### **Six dashboard pages**

[Dashboard Week Day 1 & 2:  PitchSide Pro - The Data School](https://images.openai.com/static-rsc-4/sc1_hSAgjKS11DnGlhruDA0RyCvL405E_qjSZCYkmcYkiDXohUzxlrpzPcmIJWM2RQ3cPPrUnXOGtObqUDx2J7DQPie6PHAnfuvg51AAf6ZFpLowEPGmkl33gMQYlDJGjlPsK4CNEeBCD-nfGhS8QRtZBlv3myumDxQVb_xiXK0?purpose=inline)

**Page 1 — Executive Overview**

Management summary, KPIs, revenue, profit, targets, and growth.

[A fantastic dashboard in power bi | Upwork](https://images.openai.com/static-rsc-4/0Mzpqr3HY4Jqu_14iL9cxjl264ZPWbigy5AALDg32lqaHoGJFQf5b507NfF7RGAcurWKArL--zx8WRMpr7isK_j6VJCgVxTwdarmAYTBJ9WWdNBX-RBIQuuyYzglqTib-e3OLDWWRybPWQGJC45jtQLU9DDvK4Bm_VDld3UEhB4?purpose=inline)

**Page 2 — Sales Analysis**

Sales performance by month, category, channel, and salesperson.

[Customer Segmentation Using RFM Analysis and K-Means Clustering — A Complete Case Study | by Life Unfiltered | Medium](https://images.openai.com/static-rsc-4/LEJ-cExO_VrbX6D5Z48cKnMpw1kRl1Xf8kd1fGu2U6oEviLuZczpmC6nBefmfGZvmSF0JqFClmB0fBlS31tN-YkJK8oHYXR_n-gM8NVnzzEgoBNsrwy5_VxN8cGABTJbp9AI8oW6fSzcD4y9ZZeDYRE4Yjn-2_kptoqLNJrTf-8?purpose=inline)

**Page 3 — Customer Analysis**

Customer value, purchasing patterns, segmentation, and retention.

[Sales & E-Commerce Analytics Dashboard (Power BI | DAX | Data Modeling) | مستقل](https://images.openai.com/static-rsc-4/dbEfhAkeeYmlBJD1qacyYY3rJEvZuJAr7nUpCs-FGybXFI7v159slxyFirCmjxzdvWBRiyfJT5GMv7khMZ1oBliowixA9HkBfvoV8bN_84SA4scxqr0YutifvJmsy50ZsG6LVPTtE-yjh_NnMuIaEqutyXv7dXPUMl0xczVkA1o?purpose=inline)

**Page 4 — Product Analysis**

Product revenue, quantity, profitability, and category performance.

[12 High-Impact Sales Dashboard Examples You Need to See Now! | Alore](https://images.openai.com/static-rsc-4/RLFgrFJnJJMC2tftPtNJikwXHAKd9o2eKA1NsWmBOjKCVVt5RyZaX-aEKze-naN-y7kjdhE-D2ZjloFiCXRU1RblrPj4IIarC1kPlQ__OyGfN63IDl_rK8W-bMR3czdPXfcsHR1ZN8D5UYp_BpmfbPR4lNZ8qhnzCInwNYJy2vU?purpose=inline)

**Page 5 — Regional Analysis**

City, state, and regional performance with geographic comparisons.

[Regional Sales Trend Evaluation](https://images.openai.com/static-rsc-4/ujESaK3KFs83ky7mXYSQHLN5LT-TLB9um74HQ4d8Z3gifgwxAefjwsuWSAUr9BkrsSPbCYqCrTjHSVLB5Tw0LMhVjia-xJrHExvt3AMuGenflfKfEpfGdQGQQ_Cz58nTRKXjxOVJgLHwta_51hByun_sfBon-uhJ2j4D2lJketc?purpose=inline)

**Page 6 — Trend / Performance Analysis**

MTD, YTD, MoM, YoY, targets, trends, and performance comparisons.

## **3. Prepare the Data Model**

Before creating visuals, verify that the data model from Day 33 is available.

### **Recommended tables**

| Table           | Important columns                                                                         |
| --------------- | ----------------------------------------------------------------------------------------- |
| FACT_SALES      | SalesID, OrderDate, CustomerID, ProductID, RegionID, Quantity, Sales Amount, Cost, Profit |
| DIM_CUSTOMER    | CustomerID, CustomerName, Gender, City, Customer Segment                                  |
| DIM_PRODUCT     | ProductID, ProductName, Category, Brand                                                   |
| DIM_DATE        | Date, Year, Month, Month Number, Quarter                                                  |
| DIM_REGION      | RegionID, City, State, Region                                                             |
| DIM_SALESPERSON | SalespersonID, SalespersonName, RegionID                                                  |
| FACT_TARGETS    | TargetID, Date, RegionID, SalespersonID, Target Amount                                    |

### **Recommended star schema**

**DIM_DATE**

Date, Month, Quarter, Year

**DIM_CUSTOMER**

Customer details

**DIM_PRODUCT**

Product details

**FACT_SALES**

Sales, Quantity, Cost, Profit

**DIM_REGION**

Location details

**DIM_SALESPERSON**

Sales team details

Conceptual model illustration. Each dimension should connect to the appropriate fact table through unique keys and one-to-many relationships.

### **Important modeling checks**

1. Confirm that dimension keys are unique.
2. Confirm that fact-table foreign keys match dimension keys.
3. Use one-to-many relationships wherever appropriate.
4. Use single-direction filtering by default.
5. Mark DIM_DATE as a Date Table.
6. Ensure target data has the correct date and business dimensions for comparisons.

**Important:** FACT_TARGETS should not be joined directly to FACT_SALES through a many-to-many relationship. Connect both to shared dimensions, such as Date, Region, and Salesperson, using the appropriate grain and keys.

## **4. Create the Common DAX Measures**

These measures will be reused across multiple dashboard pages.

### **A. Sales and profit measures**

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

```dax
Total Profit =
SUM(FACT_SALES[Profit])
```

```dax
Total Quantity =
SUM(FACT_SALES[Quantity])
```

```dax
Total Transactions =
DISTINCTCOUNT(FACT_SALES[SalesID])
```

```dax
Unique Customers =
DISTINCTCOUNT(FACT_SALES[CustomerID])
```

### **B. Profit Margin**

```dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

### **C. Average Order Value**

```dax
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Transactions],
    0
)
```

This assumes SalesID represents a unique order. If it represents a transaction line, use a unique OrderID instead.

### **D. Time Intelligence measures**

```dax
MTD Sales =
TOTALMTD(
    [Total Sales],
    DIM_DATE[Date]
)
```

```dax
YTD Sales =
TOTALYTD(
    [Total Sales],
    DIM_DATE[Date]
)
```

```dax
Previous Month Sales =
CALCULATE(
    [Total Sales],
    DATEADD(DIM_DATE[Date], -1, MONTH)
)
```

```dax
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DIM_DATE[Date])
)
```

### **E. Growth percentages**

```dax
MoM Growth % =
DIVIDE(
    [Total Sales] - [Previous Month Sales],
    [Previous Month Sales],
    0
)
```

```dax
YoY Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)
```

### **F. Target measures**

```dax
Total Target =
SUM(FACT_TARGETS[Target Amount])
```

```dax
Target Achievement % =
DIVIDE(
    [Total Sales],
    [Total Target],
    0
)
```

```dax
Target Variance =
[Total Sales] - [Total Target]
```

These measures form the foundation of the six dashboard pages.

# **5. Page 1 — Executive Overview**

Management dashboard

**Purpose:** Give senior management a quick overview of the company's overall business performance.

This page should answer:

- What are total sales and profits?
- Are we meeting our sales targets?
- Is the business growing?
- Which categories and regions contribute most to revenue?

[Executive Dashboard Example in Power BI](https://images.openai.com/static-rsc-4/zEWHsDmyo9o7L5djpdJBSzr7EhB-cME-jnLRdDvLOhV5E7zuMA1-__Xug236AXsgZUHvMHCndMm2_KfT3OdcG_c4fv7_wJsnkAVaXkOjvxShiTtX-yjL13ufTHS7z96lpVKVcNyz7xxywEoMYc41yUaUlhvmuQlxXwy2UF7SSxw?purpose=inline)

[zoomcharts.com](https://zoomcharts.com/en/microsoft-power-bi-custom-visuals/dashboard-and-report-examples/view/executive-dashboard-example-in-power-bi?utm_source=chatgpt.com)

### **A. KPI Cards**

Create five KPI cards at the top of the page.

| KPI Card           | DAX Measure            | Purpose            |
| ------------------ | ---------------------- | ------------------ |
| Total Sales        | [Total Sales]          | Overall revenue    |
| Total Profit       | [Total Profit]         | Overall profit     |
| Total Orders       | [Total Transactions]   | Order volume       |
| Profit Margin      | [Profit Margin %]      | Profitability      |
| Target Achievement | [Target Achievement %] | Target performance |

### **B. Visualizations**

| Visualization | Fields                                           | Business purpose               |
| ------------- | ------------------------------------------------ | ------------------------------ |
| Line Chart    | DIM_DATE[Month], [Total Sales]                   | Monthly sales trend            |
| Donut Chart   | DIM_PRODUCT[Category], [Total Sales]             | Sales contribution by category |
| Bar Chart     | DIM_REGION[Region], [Total Sales]                | Regional sales comparison      |
| Column Chart  | DIM_SALESPERSON[SalespersonName], [Total Profit] | Profit by salesperson          |
| Gauge         | [Total Sales], [Total Target]                    | Target achievement             |

### **C. Filters and slicers**

- Year
- Month
- Region
- Product Category

### **D. Suggested layout**

**EXECUTIVE OVERVIEW**

Year filter

Month filter

Region filter

Category filter

Total Sales

# **₹60.0L**

Total Profit

# **₹9.0L**

Total Orders

# **2,400**

Profit Margin

# **15%**

Target Achievement

# **90%**

**Monthly Sales Trend**

Illustrative monthly revenue values.

₹4L₹6L₹8L₹10LJanFebMarAprMayJun

**Category Contribution**

Donut chart

Illustrative category contribution.

Accessories

Laptops

Mobiles

TVs

**Regional Sales**

Bar chart

Illustrative regional sales.

₹0L₹5L₹10L₹15L₹20LNorthSouthWestCentral

Illustrative layout and values only. Build the actual visuals using the Power BI data model and DAX measures.

### **E. Business insights to identify**

- Which category generates the highest revenue?
- Which region contributes the most profit?
- Is the company achieving its target?
- Are sales increasing month after month?

# **6. Page 2 — Sales Analysis**

**Purpose:** Analyze sales performance in detail and identify sales trends, patterns, and opportunities.

[#learningbydoing #powerbi #dashboard #dataanalytics #dax #businessintelligence #powerbidashboard #datavisualization | Deepak A.](https://images.openai.com/static-rsc-4/nEl9i0r4OYSIy6SCr398xkt1IHRuU-KWezahFqVV6sy8G7zuPtGmmZxw4aMxMu44Z6GH-dEDyE6KdMuK3-Zobmm-mphMYXLeUMvYOS0mJNGszq8T4jrlEzlkOgmZdgsSaaRn1asTEx3Aj5QYLM1ax2Bu6uBcDxBz4rMFdnhPFeU?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/deepak-a-732a0a355_learningbydoing-powerbi-dashboard-activity-7348709823389097986-euoR?utm_source=chatgpt.com)

### **A. KPI Cards**

| KPI                 | Measure               |
| ------------------- | --------------------- |
| Total Sales         | [Total Sales]         |
| Total Orders        | [Total Transactions]  |
| Total Quantity      | [Total Quantity]      |
| Average Order Value | [Average Order Value] |
| MoM Growth          | [MoM Growth %]        |

### **B. Visualizations**

| Visualization          | Fields                           | Purpose                       |
| ---------------------- | -------------------------------- | ----------------------------- |
| Line Chart             | Month, Total Sales               | Monthly sales trend           |
| Clustered Column Chart | Category, Total Sales            | Category comparison           |
| Bar Chart              | Salesperson, Total Sales         | Salesperson performance       |
| Donut Chart            | Payment Method, Total Sales      | Payment contribution          |
| Matrix                 | Region, Salesperson, Total Sales | Detailed sales breakdown      |
| Waterfall Chart        | Month, Sales Growth Amount       | Understand changes in revenue |

### **C. Filters**

- Date
- Month
- Quarter
- Region
- Salesperson
- Product Category
- Payment Method, if available

### **D. Useful DAX**

**Sales by selected category**

This is already supported by the shared `[Total Sales]` measure when a category filter is applied.

**Sales by salesperson**

```dax
Sales by Salesperson =
[Total Sales]
```

Add SalespersonName to the chart axis and this measure to Values. The chart's category context calculates each salesperson's sales.

**Sales contribution percentage**

```dax
Sales Contribution % =
DIVIDE(
    [Total Sales],
    CALCULATE(
        [Total Sales],
        REMOVEFILTERS(DIM_PRODUCT[Category])
    ),
    0
)
```

This calculates each category's contribution to total sales while removing the category filter. Other filters, such as the selected year and region, remain active.

### **E. Business questions**

- Which salesperson generates the most revenue?
- Which month has the highest sales?
- Which payment method is most popular?
- Which category is experiencing declining sales?

# **7. Page 3 — Customer Analysis**

**Purpose:** Understand customer purchasing behavior, identify high-value customers, and analyze customer segments.

[Segmentación de Usuarios: Cómo crear experiencias personalizadas](https://images.openai.com/static-rsc-4/DAdQ8eJU0qXKO-s1jp0pjO9rWyd-_Gojn9p_L3GPuco512R13NBFw1X8eYsRi8a1pUB_5qoljBu8uBZv2cD3YNjikiRb4SqyH765hWWxGVLafQO7wqfHkNkDzqvZ5wDlQJmZH3VVC9XZ-ujHUk_O4rr50EtafXh9_4rKr6FO4MU?purpose=inline)

[userguiding.com](https://userguiding.com/es/blog/segmentacion-de-usuarios?utm_source=chatgpt.com)

### **A. KPI Cards**

| KPI                  | Measure               |
| -------------------- | --------------------- |
| Unique Customers     | [Unique Customers]    |
| Total Orders         | [Total Transactions]  |
| Average Order Value  | [Average Order Value] |
| Total Customer Sales | [Total Sales]         |
| Sales per Customer   | New measure           |

### **B. Create additional DAX measures**

**Sales per Customer**

```dax
Sales per Customer =
DIVIDE(
    [Total Sales],
    [Unique Customers],
    0
)
```

**Average Orders per Customer**

```dax
Orders per Customer =
DIVIDE(
    [Total Transactions],
    [Unique Customers],
    0
)
```

**Top Customer Sales**

```dax
Top Customer Sales =
MAXX(
    VALUES(DIM_CUSTOMER[CustomerID]),
    [Total Sales]
)
```

This returns the highest sales value among the customers in the current filter context.

### **C. Visualizations**

| Visualization | Fields                              | Purpose                       |
| ------------- | ----------------------------------- | ----------------------------- |
| Bar Chart     | Customer Name, Total Sales          | Top customers                 |
| Donut Chart   | Customer Segment, Total Sales       | Customer segment contribution |
| Column Chart  | City, Unique Customers              | Customer distribution         |
| Line Chart    | Month, Unique Customers             | Customer trend                |
| Table         | Customer, Orders, Sales, Profit     | Customer-level details        |
| Scatter Chart | Customer Orders, Sales per Customer | Customer purchasing patterns  |

### **D. Filters**

- Year
- Month
- City
- State
- Customer Segment
- Gender, if collected and appropriate

### **E. Top 10 Customers**

To show the top 10 customers:

1. Add CustomerName to a bar chart axis.
2. Add Total Sales to Values.
3. Open the Filters pane.
4. Select the CustomerName filter.
5. Change the filter type to Top N.
6. Enter 10.
7. Select Total Sales under By value.
8. Apply the filter.

### **F. Business questions**

- Who are the highest-value customers?
- Which cities have the most customers?
- Which customer segment contributes the most revenue?
- Are customers purchasing repeatedly?
- Which customers have not purchased recently?

**Advanced analyst note:** Unique customers in a selected month are not necessarily new customers. To calculate genuinely new customers, you need their first purchase date and a measure that checks whether that date falls within the selected period.

# **8. Page 4 — Product Analysis**

**Purpose:** Identify the best-performing and least-performing products and understand their contribution to company revenue and profitability.

[Power BI Sales Dashboard Template | Editable Sales Analytics Report | Dark Theme - Etsy](https://images.openai.com/static-rsc-4/oBTTwdejSCDRgSo30wpnStmH-Wapru-GUE_Xduw9fOPVu39-2CyypAxxJVqbaDtWhVIR0G3KT-odtDL4NLLyh6DW94OwiJCc3e6IZsgbhLsGxLMViwy0PFwJefMoO9bZXsAHsaRqb0E-VKWwa0yH1bkhfj_PeBBz5Swh_5kjix0?purpose=inline)

[etsy.com](https://www.etsy.com/listing/4463130941/sales-analytics-power-bi-dashboard?utm_source=chatgpt.com)

### **A. KPI Cards**

| KPI            | Measure           |
| -------------- | ----------------- |
| Total Products | New measure       |
| Total Sales    | [Total Sales]     |
| Total Quantity | [Total Quantity]  |
| Total Profit   | [Total Profit]    |
| Profit Margin  | [Profit Margin %] |

### **B. Additional DAX measures**

**Total Products Sold**

```dax
Products Sold =
DISTINCTCOUNT(FACT_SALES[ProductID])
```

This counts products with sales activity, not necessarily all products in the product catalog.

**Product Sales Rank**

```dax
Product Sales Rank =
RANKX(
    ALLSELECTED(DIM_PRODUCT[ProductName]),
    [Total Sales],
    ,
    DESC,
    DENSE
)
```

This ranks products by sales within the current report selection.

**Product Profit Margin**

```dax
Product Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

### **C. Visualizations**

| Visualization | Fields                                   | Purpose                   |
| ------------- | ---------------------------------------- | ------------------------- |
| Bar Chart     | Product Name, Total Sales                | Best-selling products     |
| Column Chart  | Category, Total Profit                   | Profit by category        |
| Donut Chart   | Brand, Total Sales                       | Brand contribution        |
| Line Chart    | Month, Total Sales                       | Product sales trends      |
| Matrix        | Product, Quantity, Sales, Profit, Margin | Product performance       |
| Treemap       | Category, Product, Total Sales           | Product revenue hierarchy |

### **D. Filters**

- Year
- Month
- Category
- Brand
- Product Name
- Region

### **E. Business questions**

- Which product generates the most revenue?
- Which product has the highest profit margin?
- Which category generates high sales but low profit?
- Which products should be promoted?
- Which products may require inventory review?

# **9. Page 5 — Regional Analysis**

**Purpose:** Compare business performance across geographical areas and identify strong and weak regions.

[US Regional Sales Report - Microsoft Fabric Community](https://images.openai.com/static-rsc-4/9KhMYp6GGc-mvp7YHPH62ZefvhQDpgBDZGylnKqjiPGZncjGAydXChld6kw-Pz8uJylVIFxbObYXqJY452zOOpDZU-ganTAcXa3UMhRGEF_nRQM2O90APvr-5PZ5ryEQ_xodaa6sg4iCvaFCTFrfJfosjbWFfxvYp87LtXXzcEc?purpose=inline)

[community.fabric.microsoft.com](https://community.fabric.microsoft.com/t5/Data-Stories-Gallery/US-Regional-Sales-Report/m-p/1249483?utm_source=chatgpt.com)

### **A. KPI Cards**

| KPI                | Measure                |
| ------------------ | ---------------------- |
| Total Sales        | [Total Sales]          |
| Total Profit       | [Total Profit]         |
| Active Cities      | New measure            |
| Sales per Region   | New measure            |
| Target Achievement | [Target Achievement %] |

### **B. Additional DAX measures**

**Active Cities**

```dax
Active Cities =
DISTINCTCOUNT(DIM_REGION[City])
```

This counts cities represented in the current filter context, not necessarily cities with actual sales. If you want only cities with sales, use:

```dax
Cities with Sales =
COUNTROWS(
    FILTER(
        VALUES(DIM_REGION[City]),
        [Total Sales] > 0
    )
)
```

**Regional Sales Rank**

```dax
Regional Sales Rank =
RANKX(
    ALLSELECTED(DIM_REGION[Region]),
    [Total Sales],
    ,
    DESC,
    DENSE
)
```

### **C. Visualizations**

| Visualization | Fields                              | Purpose                       |
| ------------- | ----------------------------------- | ----------------------------- |
| Map           | City/State, Total Sales             | Geographic sales distribution |
| Bar Chart     | Region, Total Sales                 | Regional comparison           |
| Column Chart  | State, Total Profit                 | State-level profitability     |
| Donut Chart   | Region, Total Sales                 | Regional contribution         |
| Matrix        | Region, City, Sales, Profit, Target | Detailed comparison           |
| Line Chart    | Month, Total Sales                  | Regional trends over time     |

### **D. Filters**

- Year
- Quarter
- Region
- State
- City
- Salesperson

### **E. Business questions**

- Which region generates the highest sales?
- Which state has the highest profit?
- Which cities are underperforming?
- Which regions are meeting their sales targets?
- Where should management focus its sales strategy?

**Important:** For geographic visuals, use valid geographic fields and configure their Data Category correctly. Maps may require enabling map visuals in Power BI settings and may be subject to organizational policies.

# **10. Page 6 — Trend / Performance Analysis**

**Purpose:** Analyze business performance over time, compare current and previous periods, and monitor progress against targets.

[#edtech #elearning #onlinelearning #dataanalytics #powerbi #datastorytelling #design #datavisualization #cfo #microsoft #financemanager #financialanalysis #financialreporting #training… | Kaizen Analytic LLP (Data Literacy 4 All)](https://images.openai.com/static-rsc-4/miVtka8omj0077GnuZAxslVyB3x75xvkoyelykeJc7_I-Er4mmxUoC3vwLpoSs-_DIRqgu7KEcxvFZDcPCBGr4VboBeZmmQ8YFRrH5-5W8PPQDQZ3jwym2LEpXKq5dK45GfU_h2_Ea4ECLxinmI4t3vTi27_j3s7ZC67PT1OR18?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/kaizen-analytic_edtech-elearning-onlinelearning-activity-7184445175945969664-tK3V?utm_source=chatgpt.com)

### **A. KPI Cards**

| KPI                | Measure                |
| ------------------ | ---------------------- |
| MTD Sales          | [MTD Sales]            |
| YTD Sales          | [YTD Sales]            |
| MoM Growth         | [MoM Growth %]         |
| YoY Growth         | [YoY Growth %]         |
| Target Achievement | [Target Achievement %] |

### **B. Additional DAX measures**

**YTD Previous Year Sales**

```dax
YTD Previous Year Sales =
CALCULATE(
    [YTD Sales],
    SAMEPERIODLASTYEAR(DIM_DATE[Date])
)
```

**YTD Growth %**

```dax
YTD Growth % =
DIVIDE(
    [YTD Sales] - [YTD Previous Year Sales],
    [YTD Previous Year Sales],
    0
)
```

**Previous Month Profit**

```dax
Previous Month Profit =
CALCULATE(
    [Total Profit],
    DATEADD(
        DIM_DATE[Date],
        -1,
        MONTH
    )
)
```

**Profit Growth %**

```dax
Profit Growth % =
DIVIDE(
    [Total Profit] - [Previous Month Profit],
    [Previous Month Profit],
    0
)
```

### **C. Visualizations**

| Visualization   | Fields                                  | Purpose                |
| --------------- | --------------------------------------- | ---------------------- |
| Line Chart      | Month, Total Sales, Previous Year Sales | Year comparison        |
| Column Chart    | Month, Total Sales                      | Monthly performance    |
| Area Chart      | Date, YTD Sales                         | Cumulative sales       |
| Gauge           | Target Achievement %                    | Target tracking        |
| Waterfall Chart | Month, Sales Growth Amount              | Growth contribution    |
| Matrix          | Month, Sales, Previous Year, Growth %   | Detailed time analysis |

### **D. Filters**

- Year
- Quarter
- Month
- Region
- Category

### **E. Business questions**

- Are sales growing compared with last year?
- Which months have declining revenue?
- Is the business achieving its targets?
- How much profit has been generated this year?
- Which quarter has performed best?

**Important:** For a meaningful YoY comparison, compare equivalent date ranges. For example, compare January–June this year with January–June last year, rather than comparing six months with twelve months.

# **11. Slicers in Power BI**

A **Slicer** is an interactive visual that allows users to filter report data without manually opening the Filters pane.

For example, a manager can select 2026, Indore, and Laptop to see sales for that combination.

[Capture report views showcase | Microsoft Learn](https://images.openai.com/static-rsc-4/4_DuciR79-vl0kspFSeYCQJAPXfEaRbWfBEfx_t2t-MQ51-2EeG8o774fOlLEIVQcbNMQJ-9fBJqXpK320kXOXgTinD72c_wbpEAm4mPoJb4jgA7coHwbdwjcBsmY0wvRTrQAJ3wD38FuWRlAmHVAbhtETeDSK_2EyOczO1b3dY?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/javascript/api/overview/powerbi/showcase-bookmarks?utm_source=chatgpt.com)

### **Common types of slicers**

| Slicer type   | Example                    |
| ------------- | -------------------------- |
| Dropdown      | Select a city              |
| List          | Select a product category  |
| Date Range    | Select start and end dates |
| Between       | Select a numerical range   |
| Relative Date | Last 30 days               |
| Tile/Button   | Select a year or region    |
| Hierarchy     | Year → Quarter → Month     |

### **How to create a slicer**

1. Open the report page.
2. Select the Slicer visual.
3. Drag the required field into the slicer field well.
4. Open the Format pane.
5. Configure its style, orientation, title, and selection options.

### **Recommended slicers for the project**

| Dashboard Page      | Recommended slicers                         |
| ------------------- | ------------------------------------------- |
| Executive Overview  | Year, Month, Region, Category               |
| Sales Analysis      | Date, Salesperson, Category, Payment Method |
| Customer Analysis   | City, Customer Segment, Year                |
| Product Analysis    | Category, Brand, Product, Year              |
| Regional Analysis   | Region, State, City, Year                   |
| Trend / Performance | Year, Quarter, Month, Region                |

### **Sync Slicers**

Suppose the user selects Year = 2026 on Page 1. They want the same selection to remain active on Pages 2, 3, and 4.

Use **Sync Slicers**.

Steps:

1. Select the slicer.
2. Open the View tab.
3. Select Sync slicers.
4. Choose the pages where the slicer should be synchronized.
5. Configure whether it should be visible on each page.

[Sync slicers in Power BI: Tutorial & Examples | Ashish Coder](https://images.openai.com/static-rsc-4/Ntqo-fJfXSWV9o3F6IcDR_sAdpx0aG0zQaPGIX7vETDN-doPltltLIw0Iuq0mgv0m-BlYJDQ9xC8rGtw5jS9buyKdJar0yfbEQTKXp_3BRNuYDh9MhuarkY0eEAJp5COYwzrtzHSrTscqydM5COQrrZaiJQbOV7xiaZNVf87CaQ?purpose=inline)

[ashishcoder.com](https://ashishcoder.com/courses/power-bi/report-view/sync-slicers-in-powerbi.html?utm_source=chatgpt.com)

**Business benefit:** Users do not need to select the same year or region repeatedly on different dashboard pages.

# **12. Drill-Down in Power BI**

**Drill-down** allows users to move from summarized information to more detailed information within the same visual.

### **Example: Sales by Date**

A manager wants to analyze sales at different time levels.

```plaintext
Year
  ↓
Quarter
  ↓
Month
  ↓
Day
```

For example:

- Select 2026.
- Drill down to Q1.
- Drill down to February.
- View individual dates.

[Drill Down Feature in Power BI / Blogs / Perficient](https://images.openai.com/static-rsc-4/7yL7hwCc8lrH0HNV0ZCQahDqTKe5SrDoM2mHpqRddpXIWnQC_9ALXaTwmever38oBDs8o4U_IWaNZhJsXAY_aFdpXRsKxYsXXR0f8auxcMbS0HwSrH8YrvEtxvE96YXitLjwiqPzXlivquqOrFHuFo0rOQEAkY2nTq8G6Fa68r4?purpose=inline)

[blogs.perficient.com](https://blogs.perficient.com/2022/07/01/drill-down-feature-in-power-bi/?utm_source=chatgpt.com)

### **How to implement Drill-Down**

1. Create a column chart or line chart.
2. Add a Date Hierarchy to the X-axis.
3. Ensure the hierarchy contains Year, Quarter, Month, and Day.
4. Enable drill-down using the visual header controls.
5. Select a data point to explore its lower-level details.

### **Product hierarchy example**

```plaintext
Category
   ↓
Brand
   ↓
Product
```

A manager can select the Laptop category and drill down into its brands and individual products.

### **Drill-Down vs Drill-Through**

| Drill-Down                             | Drill-Through                            |
| -------------------------------------- | ---------------------------------------- |
| Explores levels inside the same visual | Opens another report page                |
| Uses a hierarchy                       | Uses drill-through fields                |
| Example: Year → Month                  | Example: Customer → Customer Detail Page |
| Stays on the current page              | Navigates to a detail page               |

# **13. Drill-Through in Power BI**

**Drill-through** allows users to navigate from one report page to another while carrying the selected filter context.

### **Business example**

On the Executive Overview page, management sees total sales by region.

They select Indore and want to open a separate page showing:

- Sales for Indore
- Customer details
- Product performance
- Salesperson performance
- Monthly sales trend

This can be achieved using Drill-Through.

[Hide Drill Through Pages in Page Navigation - Microsoft Fabric Community](https://images.openai.com/static-rsc-4/Zprnh9qF00xIfEPTltnWdFkEbrKsodJ3tIB0awZdEV5hFVBwwv7cHgS-aoE8GZIXRSA88Ymld1BpJfkzqqMDY0U0ZIye2_QsSoxsn4jclO1rXzSLALevmwoWEUpOe0tv5LgsuG5MNTyGf6ni52QqwnOcwTx4BCd3gL92T6-Js-8?purpose=inline)

[community.powerbi.com](https://community.powerbi.com/t5/Desktop/Hide-Drill-Through-Pages-in-Page-Navigation/td-p/2543976?utm_source=chatgpt.com)

### **How to create a Drill-Through page**

1. Create a new report page.
2. Rename it `Regional Details`.
3. Open the Visualizations pane.
4. Locate the Drill-through field well.
5. Drag `DIM_REGION[Region]` into it.
6. Add relevant KPI cards and charts.
7. Add a Back button.
8. Return to the main page and right-click a region data point.
9. Select Drill through → Regional Details.

### **Example drill-through structure**

```plaintext
Executive Overview
       |
       | Select Region = Indore
       ↓
Regional Details Page
       |
       ├── Total Sales
       ├── Total Profit
       ├── Customer Analysis
       ├── Product Analysis
       └── Salesperson Performance
```

### **Drill-through best practices**

- Keep the detail page focused.
- Include the selected entity name in the page title.
- Add a Back button.
- Use relevant KPIs and supporting visuals.
- Avoid displaying unnecessary information.

**Business application:** Drill-through helps managers move from high-level reports to detailed investigations without creating separate reports for every region, customer, or product.

# **14. Report Tooltips in Power BI**

A **Tooltip** is a small information box displayed when a user hovers over a data point in a visual.

For example, hovering over a Laptop sales bar can display:

- Product Name
- Total Sales
- Total Profit
- Quantity Sold
- Profit Margin

[Designing Engaging Power BI Reports Tutorial  | DataCamp](https://images.openai.com/static-rsc-4/QJ2Q3ZQALO1jVf02NH3_XAEV9PRd346cyO1ITqqklsZWbGPZ3LffUiM_oUhycN-UfDyFxsZzzDwFdqVSv2qXI4W9VxS-34OhTZO_4oRODTfZc4U5TvlpKUgaL887LxciQbkvFi_jVoPksB6rj4LPeI8Ogn-jUaeF-1wCC3CpFfk?purpose=inline)

[datacamp.com](https://www.datacamp.com/tutorial/power-bi-reports-tutorial?utm_source=chatgpt.com)

### **A. Default Tooltip**

Power BI automatically displays information associated with a visual when a user hovers over a data point.

### **B. Custom Report Tooltip**

A custom tooltip can display a mini dashboard.

**Example: Product Tooltip**

| Metric        | Measure           |
| ------------- | ----------------- |
| Product Name  | Product Name      |
| Sales         | [Total Sales]     |
| Profit        | [Total Profit]    |
| Quantity      | [Total Quantity]  |
| Profit Margin | [Profit Margin %] |

### **How to create a custom tooltip**

1. Create a new report page.
2. Open Format Page.
3. Set the page type to Tooltip.
4. Enable Allow use as tooltip.
5. Add KPI cards or small charts.
6. Return to the main report page.
7. Select the visual.
8. Open its Tooltip formatting options.
9. Choose Report Page.
10. Select your custom tooltip page.

### **Tooltip examples**

- Product Tooltip: Product revenue and profitability.
- Customer Tooltip: Customer orders and sales.
- Region Tooltip: Sales, profit, and target achievement.
- Salesperson Tooltip: Salesperson revenue and ranking.

**Business application:** Tooltips give users additional information without making the main dashboard crowded.

# **15. Bookmarks in Power BI**

A **Bookmark** saves a particular report view, including supported visual states, filters, and visibility settings.

Bookmarks are useful for creating interactive navigation, showing and hiding panels, and switching between different report views.

### **Example: Sales Dashboard**

Suppose the management dashboard contains three views:

1. Sales Overview
2. Profit Analysis
3. Target Analysis

Instead of creating separate report pages, you can create bookmarks to switch between these views.

[Visão geral dos marcadores nos relatórios do serviço Power BI - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/ouiHQD4E-hJgcMJ5SqjRUTSeQOKWNmerQEPgPDDqTmlKc_4zOj-z9Nkvslzv0q35S-0ldpoBf0nyA3W4mV-7-zGrTBcvqODlP2VTmXz_61EASJe7cZ5FEiBypYBAp5u0IY-2wJS03glu0N-hw9Sp_yl98bKVKr9kGJ8HBmy4v7g?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-br/power-bi/consumer/end-user-bookmarks?utm_source=chatgpt.com)

### **How to create a Bookmark**

1. Arrange the report visuals in the required state.
2. Open the View tab.
3. Select Bookmarks.
4. Select Add.
5. Rename the bookmark.
6. Repeat for other report states.
7. Add buttons to navigate between bookmarks.

### **Bookmark use cases**

| Bookmark            | Business purpose               |
| ------------------- | ------------------------------ |
| Sales Overview      | Show sales-related visuals     |
| Profit Analysis     | Show profit-related visuals    |
| Target Analysis     | Show target-related visuals    |
| Filter Panel Open   | Display filter panel           |
| Filter Panel Closed | Hide filter panel              |
| Detailed View       | Display detailed visual layout |

### **Selection Pane**

The Selection Pane helps manage visibility of visuals.

For example, create two visual groups:

- Sales Visuals
- Profit Visuals

Use the Selection Pane to show one group and hide the other, then capture the appropriate bookmark state.

### **Important bookmark settings**

| Setting      | Purpose                                   |
| ------------ | ----------------------------------------- |
| Data         | Saves supported data and filter state     |
| Display      | Saves visual visibility and display state |
| Current Page | Saves the current page selection          |

**Best practice:** When using bookmarks purely to switch visual visibility, turn off the Data option if you do not want the bookmark to reset users' slicer selections.

# **16. Buttons and Navigation**

Buttons help users navigate between dashboard pages and perform actions.

### **Common button types**

| Button          | Purpose                       |
| --------------- | ----------------------------- |
| Page Navigation | Navigate between report pages |
| Back            | Return to previous page       |
| Bookmark        | Activate a saved report view  |
| Drill-Through   | Navigate to a detail page     |
| Clear Filters   | Reset supported filters       |
| Information     | Display guidance or help      |

### **Suggested dashboard navigation**

```plaintext
             EXECUTIVE OVERVIEW
                     |
      ┌──────────────┼──────────────┐
      ↓              ↓              ↓
  SALES          CUSTOMER         PRODUCT
  ANALYSIS       ANALYSIS         ANALYSIS
      ↓              ↓              ↓
  REGIONAL      TREND / PERFORMANCE
  ANALYSIS          ANALYSIS
```

### **How to create page navigation**

1. Insert a Button.
2. Select the button.
3. Enable Action in the Format pane.
4. Set Type to Page navigation.
5. Choose the destination page.
6. Customize text, icon, background, and hover effects.

You can also insert a **Page Navigator** to automatically display navigation buttons for report pages.

# **17. Publishing Reports in Power BI**

**Publishing** means uploading a Power BI report from Power BI Desktop to the Power BI Service.

Power BI Desktop is mainly used to create reports and data models. Power BI Service is used to publish, share, manage, and collaborate on reports online.

[Superstore Sales & Profit Report Using Power BI - Analytics Vidhya](https://images.openai.com/static-rsc-4/KsMHfNI4NDEXaQjSxjfBSscwqocMy8mXlv-_bV4vHVshJcnd8b1vyjltP8gLLjoTD81a0hsxNnO2_IgWhGH0mjzvUGZeVQXpyb5t8aweAAiEI9pPhEsKQUVON5LfesxblmkrTV_MLNNWgAhrhQ3HLzyFrzcLPQAXI_o2X38BVz8?purpose=inline)

[analyticsvidhya.com](https://www.analyticsvidhya.com/blog/2023/01/a-case-study-superstore-sales-profit-report-using-power-bi/?utm_source=chatgpt.com)

### **Power BI Desktop vs Power BI Service**

| Power BI Desktop      | Power BI Service         |
| --------------------- | ------------------------ |
| Build data models     | Access published reports |
| Create DAX measures   | Share reports            |
| Transform data        | Manage workspaces        |
| Create visualizations | Configure refresh        |
| Develop report pages  | Manage permissions       |
| Test RLS roles        | Distribute reports       |

### **Publishing steps**

1. Open the Power BI Desktop file.
2. Save the report as a `.pbix` file.
3. Select Publish from the Home ribbon.
4. Sign in to Power BI if required.
5. Choose the destination workspace.
6. Wait for publishing to complete.
7. Open the report in Power BI Service.

### **What happens after publishing?**

Power BI Service generally creates or updates:

- A semantic model (previously commonly called a dataset).
- A report.

You can then configure permissions, refresh settings, and distribution options.

### **Scheduled Refresh**

Scheduled Refresh allows Power BI Service to update the semantic model from its connected data sources at scheduled intervals.

For example:

- Daily refresh at 8 AM.
- Refresh after business data is updated.
- Multiple scheduled refreshes, depending on the license and capacity limits.

**Important:** On-premises data sources may require an appropriately configured On-premises Data Gateway. Cloud sources may have different authentication and refresh requirements.

# **18. Workspace Concept in Power BI**

A **Workspace** is a collaborative environment in Power BI Service where users can create, manage, and share Power BI content.

Think of a workspace as a shared project folder for a business team, with role-based access.

[Tutorial: Explore a Power BI sample - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/FHqPQU10lc_8hbMskKgdHC7g9dwpO2SFza7CaSaOa9TmTguDl2m1aVY6zhPiNECr881Sr8jWb0evZRLMutWKFOATe-V_-F4Z5xDAFxR0TBr0whlNz2Iac5YNllM8Y2dvvN1fpccL7UY9lYRmTKCgVMbH_9MdrX5ijQop4sYLfhY?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-tutorial-connect-to-the-samples?utm_source=chatgpt.com)

### **Example: Lotus Electronics Workspace**

Create a workspace named:

`Lotus Electronics – Business Analytics`

This workspace can contain:

- Executive Sales Report
- Customer Analysis Report
- Product Performance Report
- Regional Sales Report
- Sales Semantic Model

### **Workspace roles**

| Role        | Permissions                  |
| ----------- | ---------------------------- |
| Admin       | Full workspace control       |
| Member      | Can edit and publish content |
| Contributor | Can create and edit content  |
| Viewer      | Can view workspace content   |

Actual capabilities can depend on organizational settings and the user's license or capacity.

### **Why are workspaces important?**

- Team collaboration.
- Centralized report management.
- Permission management.
- Content publishing.
- Report development and testing.
- Controlled report distribution.

### **Workspace best practice**

Use separate workspaces for development, testing, and production when an organization has a formal deployment process.

For example:

```plaintext
Lotus Electronics – Development
             ↓
Lotus Electronics – Testing
             ↓
Lotus Electronics – Production
```

This helps prevent unfinished reports from being distributed to business users.

# **19. Row-Level Security (RLS) Concept**

Important enterprise Power BI concept

**Row-Level Security (RLS)** restricts which rows of data a user can see in a report.

It allows different users to access the same report while viewing only the data they are authorized to see.

### **Business example — Lotus Electronics**

Suppose Lotus Electronics operates in four regions:

| Region  | Sales      |
| ------- | ---------- |
| North   | ₹15,00,000 |
| South   | ₹12,00,000 |
| West    | ₹18,00,000 |
| Central | ₹10,00,000 |

The company has regional managers.

- North Manager should see North sales only.
- South Manager should see South sales only.
- West Manager should see West sales only.
- Central Manager should see Central sales only.

This can be implemented using RLS.

### **Without RLS**

All authorized report users may see all the data permitted by the report's other access controls.

### **With RLS**

Each regional manager sees only the rows allowed by their security role.

[Sicurezza a livello di riga con Power BI - Microsoft Fabric | Microsoft Learn](https://images.openai.com/static-rsc-4/xYLsyU2kuH5iSjH7l03wpKDlv0pKrzx0U1HzYmhhQGY14usRTIs9P7JBUzJrhiop4IQZ--oPDb7kySjt7rzQY9IMB5lMMUB_AC4hgRe4MGceV-BnEvsMGW9d2EmpxB5zRPlcX3N-JMXMT95vyJta7QBkkmk90HkUwBkD9GluH90?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/it-it/fabric/security/service-admin-row-level-security?utm_source=chatgpt.com)

### **A. Static RLS**

Static RLS uses fixed filters in a security role.

Example:

Create a role named `North Manager`.

Filter:

```dax
DIM_REGION[Region] = "North"
```

Create similar roles for South, West, and Central.

### **B. Dynamic RLS**

Dynamic RLS determines which rows a user can access based on their login identity.

First, create a security mapping table:

| UserEmail          | Region  |
| ------------------ | ------- |
| north\@lotus.com   | North   |
| south\@lotus.com   | South   |
| west\@lotus.com    | West    |
| central\@lotus.com | Central |

Create a relationship between the security mapping table and the relevant region dimension using the Region key.

Then create a role filter on the security mapping table:

```dax
[UserEmail] = USERPRINCIPALNAME()
```

Power BI identifies the signed-in user's identity and applies the matching region filter through the relationship.

### **How to implement RLS**

1. Open Power BI Desktop.
2. Go to Modeling.
3. Select Manage roles.
4. Create a new role.
5. Add the appropriate table filter.
6. Save the role.
7. Select View as to test it.
8. Publish the report.
9. In Power BI Service, assign users or security groups to the role.

### **Static RLS vs Dynamic RLS**

| Static RLS                                 | Dynamic RLS                            |
| ------------------------------------------ | -------------------------------------- |
| Fixed filters                              | Identity-based filters                 |
| Separate roles may be required for regions | A mapping table can manage many users  |
| Easier for small user groups               | More scalable for larger organizations |
| Example: Region = North                    | Example: USERPRINCIPALNAME()           |

### **Important RLS best practices**

- Test each role before publishing.
- Use security groups where practical.
- Keep the user-to-region mapping table accurate.
- Validate relationships and filter direction.
- Remember that workspace Admins, Members, and Contributors are not restricted by RLS in the same way as Viewer users. Test security with the correct access role.
- RLS controls rows, not individual columns or measures. Use object-level security or other appropriate controls when column-level restrictions are needed.

# **20. Complete Dashboard Requirements — Six-Page Specification**

Use this as the development checklist for the Lotus Electronics project.

| Page                   | Main KPIs                                      | Main visuals                         | Primary filters                     |
| ---------------------- | ---------------------------------------------- | ------------------------------------ | ----------------------------------- |
| 1. Executive Overview  | Sales, Profit, Orders, Margin, Target %        | KPI cards, Line, Donut, Bar, Gauge   | Year, Month, Region, Category       |
| 2. Sales Analysis      | Sales, Orders, Quantity, AOV, MoM %            | Line, Column, Bar, Donut, Matrix     | Date, Region, Salesperson, Category |
| 3. Customer Analysis   | Customers, Orders, AOV, Sales per Customer     | Top Customers, Donut, Scatter, Table | Year, City, Segment                 |
| 4. Product Analysis    | Products Sold, Sales, Quantity, Profit, Margin | Bar, Column, Treemap, Matrix         | Year, Category, Brand, Product      |
| 5. Regional Analysis   | Sales, Profit, Active Cities, Target %         | Map, Bar, Donut, Matrix, Line        | Year, Region, State, City           |
| 6. Trend / Performance | MTD, YTD, MoM %, YoY %, Target %               | Line, Area, Waterfall, Gauge, Matrix | Year, Quarter, Month, Region        |

## **21. DAX Requirements by Dashboard Page**

The following table summarizes the essential measures you should have in your model.

| Dashboard page      | Required DAX measures                                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Executive Overview  | Total Sales, Total Profit, Total Transactions, Unique Customers, Profit Margin %, Target Achievement %               |
| Sales Analysis      | Total Quantity, Average Order Value, MoM Growth %, Sales Contribution %                                              |
| Customer Analysis   | Sales per Customer, Orders per Customer, Top Customer Sales                                                          |
| Product Analysis    | Products Sold, Product Sales Rank, Product Profit Margin %                                                           |
| Regional Analysis   | Active Cities, Cities with Sales, Regional Sales Rank                                                                |
| Trend / Performance | MTD Sales, QTD Sales, YTD Sales, Previous Month Sales, Previous Year Sales, MoM Growth %, YoY Growth %, YTD Growth % |

**Recommended additional measures:**

- Previous Month Profit
- Profit Growth %
- Target Variance
- Total Target
- Sales KPI Status

Keep your measures organized in a dedicated table or display folders, such as:

```plaintext
DAX Measures
    ├── Sales Measures
    ├── Profit Measures
    ├── Customer Measures
    ├── Product Measures
    ├── Regional Measures
    ├── Time Intelligence
    └── KPI Measures
```

This makes the report easier to maintain as the model grows.

## **22. Dashboard Development — Step-by-Step Workflow**

Follow this sequence when building the actual Power BI project.

1. **Step 1 — Prepare Data**

   Import sales, customer, product, region, salesperson, target, and date tables.
2. **Step 2 — Clean Data**

   Use Power Query to remove duplicates, handle missing values, standardize data types, and validate records.
3. **Step 3 — Create Data Model**

   Build the star schema and verify relationships, cardinality, and filter directions.
4. **Step 4 — Create DAX Measures**

   Create sales, profit, customer, product, time intelligence, and KPI measures.
5. **Step 5 — Build Six Report Pages**

   Develop Executive, Sales, Customer, Product, Regional, and Trend/Performance pages.
6. **Step 6 — Add Interactivity**

   Add slicers, synchronized filters, drill-down, drill-through, tooltips, bookmarks, and navigation.
7. **Step 7 — Format the Dashboard**

   Apply consistent colors, fonts, titles, alignment, number formats, and visual hierarchy.
8. **Step 8 — Validate Results**

   Compare DAX calculations against source data and verify all slicers, filters, and interactions.
9. **Step 9 — Configure Security**

   Create and test RLS roles if the business requires restricted regional or user-level access.
10. **Step 10 — Publish**

    Publish the report to Power BI Service, configure workspace permissions, and set up refresh.

## **23. Professional Dashboard Design Best Practices**

A good dashboard should be easy to understand, consistent, and focused on business decisions.

### **Design guidelines**

| Element     | Recommended practice                                   |
| ----------- | ------------------------------------------------------ |
| Page size   | Use a consistent 16:9 report layout                    |
| Background  | Use a clean, light or dark background consistently     |
| KPI Cards   | Place important KPIs at the top                        |
| Charts      | Select charts based on the business question           |
| Colors      | Use consistent colors for sales, profit, and targets   |
| Titles      | Use clear business-oriented titles                     |
| Numbers     | Format currency, percentages, and quantities correctly |
| Filters     | Keep common slicers in consistent positions            |
| Navigation  | Provide easy navigation between pages                  |
| Tooltips    | Display useful details without cluttering visuals      |
| Performance | Avoid unnecessary visuals and complex calculations     |

### **Example color conventions**

- Sales: Blue
- Profit: Green
- Expenses: Orange
- Negative Growth: Red
- Targets: Purple

Use colors consistently rather than assigning different colors arbitrarily to the same metric on different pages.

### **Common mistakes to avoid**

1. Adding too many charts to one page.
2. Using pie charts for too many categories.
3. Showing unnecessary decimal places.
4. Using inconsistent month sorting.
5. Forgetting to test slicer interactions.
6. Using incorrect KPI calculations.
7. Comparing incomplete periods with full periods.
8. Publishing without validating data.
9. Assuming hiding a visual or column is a security feature.
10. Forgetting to test RLS using an appropriate user account.

## **24. Practical Assignment — Complete Power BI Business Intelligence Project**

Final Phase 9 project

**Project title:** Lotus Electronics — Interactive E-commerce Sales Performance Dashboard

### **Project requirements**

Build one Power BI report with six pages.

**Project completion tracker**

# **0%**

0 of 40 tasks completed

**1. Data preparation**

Import all required business tables

Clean and validate data using Power Query

Create and verify the star schema

Create and mark the Date Table

**2. Executive Overview**

Create five KPI cards

Create monthly sales trend

Create category contribution chart

Create regional performance chart

Add target achievement visual

**3. Sales Analysis**

Create salesperson performance analysis

Create monthly sales chart

Create category comparison

Create payment method analysis if available

Create sales matrix

**4. Customer Analysis**

Create customer KPI cards

Create Top 10 customers chart

Create customer segment analysis

Create customer purchasing trend

Create customer detail table

**5. Product Analysis**

Create product KPI cards

Create product sales ranking

Create category profitability chart

Create brand contribution chart

Create product performance matrix

**6. Regional Analysis**

Create regional sales map

Create state and city comparisons

Create regional sales ranking

Create regional target analysis

Create regional detail matrix

**7. Trend / Performance**

Create MTD and YTD measures

Create MoM and YoY growth

Create previous-period comparisons

Create target achievement analysis

Create monthly trend visuals

**8. Interactivity and publishing**

Add and synchronize slicers

Implement drill-down and drill-through

Create custom report tooltips

Create bookmarks and navigation

Configure and test RLS

Publish to Power BI Service and configure workspace

Reset checklist

### **Expected final deliverables**

1. Complete Power BI `.pbix` report.
2. Six fully developed report pages.
3. Properly modeled business data.
4. Reusable DAX measures.
5. Interactive slicers and navigation.
6. Drill-down and drill-through functionality.
7. Custom report tooltips and bookmarks.
8. Tested RLS roles, if required.
9. Published report in Power BI Service, subject to available licensing and permissions.
10. Short documentation explaining the KPIs and business insights.

## **25. Knowledge Check — Day 36**

**Power BI Dashboard Quiz**

0/8 answered

**1. What is the main purpose of the Executive Overview page?**

Show every transaction

Provide a high-level business performance summary

Display only customer details

**2. What allows users to filter report visuals interactively?**

Slicers

Bookmarks

Workspaces

**3. What is Drill-Down?**

Moving between report workspaces

Exploring lower levels of a hierarchy in a visual

Publishing a report

**4. What is Drill-Through?**

Opening a detailed report page with the selected context

Changing a chart color

Creating a calculated column

**5. What is the purpose of a custom Tooltip?**

Restrict report access

Display additional information on hover

Refresh the data model

**6. What does a Bookmark save?**

Only the source Excel file

A supported report view and its configured state

The user's Power BI password

**7. What is a Power BI Workspace?**

A data cleaning function

A collaborative environment for managing Power BI content

A DAX function

**8. What does Row-Level Security do?**

Changes the report theme

Restricts which rows a user can see

Deletes duplicate records

Submit answers

## **26. Interview Questions — Power BI Dashboard Development**

1. What is the difference between a Power BI report and a dashboard?
2. What are the six pages of your Lotus Electronics dashboard?
3. What is a KPI, and how do you calculate Target Achievement %?
4. What is the difference between slicers and filters?
5. What is Sync Slicers?
6. Explain Drill-Down and Drill-Through with examples.
7. What is a custom report tooltip?
8. What are bookmarks used for?
9. What is the difference between Power BI Desktop and Power BI Service?
10. What is a Power BI Workspace?
11. What are the different workspace roles?
12. What is scheduled refresh?
13. What is an On-premises Data Gateway?
14. What is Row-Level Security?
15. What is the difference between Static RLS and Dynamic RLS?
16. How would you secure regional sales data for different managers?
17. How do you improve Power BI report performance?
18. How would you validate that a dashboard displays accurate business information?

## **27. Phase 9 Completion — Power BI + Data Modeling + DAX**

Six-day learning phase completed

| Day    | Topic                            | Main outcome                                 |
| ------ | -------------------------------- | -------------------------------------------- |
| Day 31 | Power BI Fundamentals            | Understand Power BI and data import          |
| Day 32 | Power Query                      | Clean and transform data                     |
| Day 33 | Data Modeling                    | Create fact and dimension tables             |
| Day 34 | DAX Fundamentals                 | Create calculated columns and measures       |
| Day 35 | Advanced DAX + Time Intelligence | Calculate MTD, YTD, growth, and KPIs         |
| Day 36 | Dashboard Development            | Build a complete six-page interactive report |

**Final learning outcome:** You should now be able to take raw business data, transform it, model it, write DAX calculations, create an interactive six-page Power BI report, and understand how to publish and secure it.

The next logical step in the internship is a complete end-to-end analytics project, where interns work with a business dataset, perform analysis, build dashboards, and present actionable insights to management.
