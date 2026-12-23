# **Day 35 — Advanced DAX + Time Intelligence**

**Phase 9: Power BI + Data Modeling + DAX**

Time Intelligence is one of the most important concepts in Power BI. It helps analysts compare business performance across different periods, such as days, months, quarters, and years.

In this lesson, we will use the Lotus Electronics sales model to understand how to calculate monthly sales, yearly sales, previous-period performance, growth percentages, and dynamic KPIs.

## **1. Learning Objectives**

By the end of this session, you should be able to:

- Understand and create a proper Date Table.
- Calculate Month-to-Date (MTD) sales.
- Calculate Year-to-Date (YTD) sales.
- Calculate previous month and previous year sales.
- Calculate month-over-month (MoM) and year-over-year (YoY) growth.
- Use DAX Time Intelligence functions.
- Create dynamic measures for business analysis.
- Build KPI calculations for Power BI dashboards.

## **2. What is Time Intelligence in DAX?**

**Time Intelligence** refers to DAX functions that allow analysts to calculate and compare business metrics over different time periods.

For example, a company wants to know:

- How much revenue did we generate this month?
- What are our total sales this year?
- How much did sales grow compared with last month?
- Are sales higher or lower than last year?
- What is our cumulative revenue from January until today?

These calculations are called Time Intelligence calculations.

### **Business example — Lotus Electronics**

Suppose the company has the following sales:

| Month    | Sales     |
| -------- | --------- |
| January  | ₹5,00,000 |
| February | ₹6,00,000 |
| March    | ₹7,50,000 |
| April    | ₹8,00,000 |
| May      | ₹9,00,000 |

An analyst can use DAX to calculate monthly sales, cumulative sales, and growth percentages.

### **Common Time Intelligence calculations**

| Calculation | Meaning                 |
| ----------- | ----------------------- |
| MTD         | Month-to-Date           |
| QTD         | Quarter-to-Date         |
| YTD         | Year-to-Date            |
| PM          | Previous Month          |
| PY          | Previous Year           |
| MoM Growth  | Month-over-Month Growth |
| YoY Growth  | Year-over-Year Growth   |

## **3. Date Tables in Power BI**

Foundation of Time Intelligence

A **Date Table** is a dedicated table containing a continuous sequence of dates and related calendar information.

It allows Power BI to understand time periods correctly and perform time-based calculations.

### **Why do we need a Date Table?**

Suppose Lotus Electronics has sales transactions on:

- 1 January 2026
- 5 January 2026
- 12 January 2026
- 20 January 2026

There are missing dates between transactions.

If we use only transaction dates, Power BI may not have a complete calendar for reliable time-based analysis.

A Date Table provides every date, including dates without sales transactions.

### **Example Date Table**

| Date       | Year | Month    | Month Number | Quarter |
| ---------- | ---- | -------- | ------------ | ------- |
| 01-01-2026 | 2026 | January  | 1            | Q1      |
| 02-01-2026 | 2026 | January  | 1            | Q1      |
| 03-01-2026 | 2026 | January  | 1            | Q1      |
| 01-02-2026 | 2026 | February | 2            | Q1      |
| 01-03-2026 | 2026 | March    | 3            | Q1      |

### **How to create a Date Table using DAX**

Go to **Modeling → New Table**.

Enter:

```dax
DIM_DATE =
CALENDAR(
    DATE(2025, 1, 1),
    DATE(2027, 12, 31)
)
```

This creates a continuous calendar from January 2025 through December 2027.

### **Add Year**

```dax
Year =
YEAR(DIM_DATE[Date])
```

### **Add Month Name**

```dax
Month =
FORMAT(DIM_DATE[Date], "MMMM")
```

### **Add Month Number**

```dax
Month Number =
MONTH(DIM_DATE[Date])
```

### **Add Quarter**

```dax
Quarter =
"Q" & FORMAT(DIM_DATE[Date], "Q")
```

### **Add Year-Month**

```dax
Year Month =
FORMAT(DIM_DATE[Date], "YYYY-MM")
```

### **Add Day Name**

```dax
Day Name =
FORMAT(DIM_DATE[Date], "DDDD")
```

[How to Create Power BI DAX Date Dimension Tables | by Ahmet GÜNOĞLU | Medium](https://images.openai.com/static-rsc-4/TFI55HvYBALznGMZnGlvxHdvwjNyYISrNazQZdAO8NgP-SLbIIA_dysvSLeT2pO_3p9_PidBr4tYoddMNwJd-uiu17fw0CMyDWX4hOwseGviECIktPYNRU06Ave2U_k3bGJYPOFNziZEWCPQ33UsjYeHZd6ppBl36RisIlPRCMA?purpose=inline)

[medium.com](https://medium.com/%40ahmetgunnnnn/how-to-create-power-bi-dax-date-dimension-tables-3b821e36e967?utm_source=chatgpt.com)

### **Important: Sort Month Names Correctly**

If you use the Month column in a chart, Power BI may sort months alphabetically:

April, August, December, February...

This is not the correct calendar order.

**Solution:**

1. Select the Month column.
2. Go to Column Tools.
3. Select Sort by Column.
4. Choose Month Number.

Now the months appear in calendar order.

### **Mark as Date Table**

1. Select the `DIM_DATE` table.
2. Go to Table Tools.
3. Select Mark as date table.
4. Choose the `Date` column.

### **Date Table best practices**

- Include every date without gaps.
- Use a unique date column.
- Include complete calendar years needed for analysis.
- Ensure the date column uses the Date data type.
- Mark the table as a Date Table.
- Use the Date Table for reporting instead of relying on transaction date fields.
- Create a relationship between the Date Table and the fact table.

### **Relationship**

```plaintext
DIM_DATE[Date]
       |
       |  1 : *
       |
FACT_SALES[Order Date]
```

The Date Table should be on the **one side**, and the sales fact table should be on the **many side**.

## **4. MTD — Month-to-Date**

**MTD means Month-to-Date.**

It calculates the total value from the beginning of the current month up to the selected date.

### **Business example**

Suppose Lotus Electronics has these sales:

| Date        | Sales   |
| ----------- | ------- |
| 1 December  | ₹10,000 |
| 5 December  | ₹15,000 |
| 10 December | ₹20,000 |
| 15 December | ₹25,000 |
| 20 December | ₹30,000 |

If the selected date is 15 December:

MTD Sales = ₹10,000 + ₹15,000 + ₹20,000 + ₹25,000

**MTD Sales = ₹70,000**

### **DAX Formula**

First create a basic measure:

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

Now create the MTD measure:

```dax
MTD Sales =
TOTALMTD(
    [Total Sales],
    DIM_DATE[Date]
)
```

### **Explanation**

| Component      | Meaning                               |
| -------------- | ------------------------------------- |
| TOTALMTD       | Calculates Month-to-Date              |
| [Total Sales]  | Measure to calculate                  |
| DIM_DATE[Date] | Date column used for time calculation |

### **Business application**

MTD helps management monitor sales performance throughout the current month instead of waiting until the month ends.

## **5. QTD — Quarter-to-Date**

QTD calculates the total value from the beginning of the current quarter up to the selected date.

### **Example**

Suppose Q1 sales are:

| Month    | Sales     |
| -------- | --------- |
| January  | ₹5,00,000 |
| February | ₹6,00,000 |
| March    | ₹7,00,000 |

If the selected date is 15 February, QTD includes sales from the beginning of January through 15 February.

### **DAX Formula**

```dax
QTD Sales =
TOTALQTD(
    [Total Sales],
    DIM_DATE[Date]
)
```

**Business application:** Compare sales performance within a quarter and monitor progress toward quarterly targets.

## **6. YTD — Year-to-Date**

**YTD means Year-to-Date.**

It calculates the total value from the beginning of the year up to the selected date.

### **Example**

Suppose Lotus Electronics has:

| Month    | Sales     |
| -------- | --------- |
| January  | ₹5,00,000 |
| February | ₹6,00,000 |
| March    | ₹7,50,000 |
| April    | ₹8,00,000 |

If the selected date is 30 April:

YTD Sales = ₹5,00,000 + ₹6,00,000 + ₹7,50,000 + ₹8,00,000

**YTD Sales = ₹26,50,000**

### **DAX Formula**

```dax
YTD Sales =
TOTALYTD(
    [Total Sales],
    DIM_DATE[Date]
)
```

### **Explanation**

| Component      | Meaning                 |
| -------------- | ----------------------- |
| TOTALYTD       | Calculates Year-to-Date |
| [Total Sales]  | Sales measure           |
| DIM_DATE[Date] | Date column             |

### **Business application**

YTD helps management understand how much revenue the company has generated so far during the financial or calendar year.

**Important:** The formula above uses a calendar year. For a financial year ending on 31 March, you can specify the year-end date:

```dax
Financial YTD Sales =
TOTALYTD(
    [Total Sales],
    DIM_DATE[Date],
    "03/31"
)
```

This example uses a financial year ending on 31 March. Confirm the intended financial-year convention and locale when configuring the model.

### **MTD vs QTD vs YTD**

| Function | Starting point       | Ending point  |
| -------- | -------------------- | ------------- |
| MTD      | Beginning of month   | Selected date |
| QTD      | Beginning of quarter | Selected date |
| YTD      | Beginning of year    | Selected date |

## **7. Previous Period Calculations**

Businesses regularly compare current performance with previous periods.

For example:

- Current month vs previous month
- Current year vs previous year
- Current quarter vs previous quarter

These calculations help identify growth, decline, and performance trends.

### **A. Previous Month Sales**

Use `DATEADD()` to shift the current date context back by one month.

```dax
Previous Month Sales =
CALCULATE(
    [Total Sales],
    DATEADD(
        DIM_DATE[Date],
        -1,
        MONTH
    )
)
```

**Explanation:**

- CALCULATE modifies the filter context.
- DATEADD shifts the selected dates.
- `-1` means one period backward.
- MONTH specifies the period.

### **B. Previous Year Sales**

```dax
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(
        DIM_DATE[Date]
    )
)
```

This calculates sales for the equivalent date period in the previous year.

### **C. Previous Quarter Sales**

```dax
Previous Quarter Sales =
CALCULATE(
    [Total Sales],
    DATEADD(
        DIM_DATE[Date],
        -1,
        QUARTER
    )
)
```

### **D. Previous Month Using PREVIOUSMONTH**

```dax
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(DIM_DATE[Date])
)
```

### **Important difference**

| Function           | Purpose                                                 |
| ------------------ | ------------------------------------------------------- |
| DATEADD            | Shifts the current date context by a specified interval |
| SAMEPERIODLASTYEAR | Returns the equivalent period from the previous year    |
| PREVIOUSMONTH      | Returns the previous calendar month                     |
| PREVIOUSQUARTER    | Returns the previous calendar quarter                   |
| PREVIOUSYEAR       | Returns the previous calendar year                      |

**Remember:** DATEADD and similar classic time-intelligence functions work best with a properly configured, continuous Date Table and an appropriate date filter context.

## **8. Growth Percentage Calculations**

Growth percentage tells us how much a business metric has increased or decreased compared with a previous period.

### **A. Month-over-Month Growth (MoM)**

Formula:

\\[ \text{MoM Growth \\%} = \frac{\text{Current Month Sales} - \text{Previous Month Sales}} {\text{Previous Month Sales}} \times 100 \\]

### **Example**

| Month    | Sales     |
| -------- | --------- |
| January  | ₹5,00,000 |
| February | ₹6,00,000 |

Difference:

₹6,00,000 − ₹5,00,000 = ₹1,00,000

Growth:

\\[ \frac{1,00,000}{5,00,000}\times100=20\\% \\]

20% growth

### **DAX Formula**

```dax
MoM Growth % =
DIVIDE(
    [Total Sales] - [Previous Month Sales],
    [Previous Month Sales],
    0
)
```

Format this measure as Percentage.

### **B. Year-over-Year Growth (YoY)**

Formula:

\\[ \text{YoY Growth \\%} = \frac{\text{Current Year Sales} - \text{Previous Year Sales}} {\text{Previous Year Sales}} \times 100 \\]

### **Example**

| Year | Sales      |
| ---- | ---------- |
| 2025 | ₹50,00,000 |
| 2026 | ₹60,00,000 |

Difference = ₹10,00,000

\\[ \frac{10,00,000}{50,00,000}\times100=20\\% \\]

### **DAX Formula**

```dax
YoY Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)
```

### **C. Sales Growth Amount**

```dax
Sales Growth Amount =
[Total Sales] - [Previous Month Sales]
```

### **D. Profit Growth Percentage**

```dax
Profit Growth % =
DIVIDE(
    [Total Profit] - [Previous Month Profit],
    [Previous Month Profit],
    0
)
```

First create the previous month profit measure:

```dax
Previous Month Profit =
CALCULATE(
    [Total Profit],
    DATEADD(DIM_DATE[Date], -1, MONTH)
)
```

### **Business interpretation**

| Growth | Meaning                |
| ------ | ---------------------- |
| +20%   | Sales increased by 20% |
| +5%    | Sales increased by 5%  |
| 0%     | No change              |
| -10%   | Sales decreased by 10% |

**Analyst tip:** A positive growth percentage is not always good. For example, an increase in expenses may be undesirable. Always interpret the metric in its business context.

## **9. Time Intelligence Functions — Quick Reference**

| DAX function       | Purpose                          | Example                |
| ------------------ | -------------------------------- | ---------------------- |
| TOTALMTD           | Month-to-date calculation        | MTD Sales              |
| TOTALQTD           | Quarter-to-date calculation      | QTD Sales              |
| TOTALYTD           | Year-to-date calculation         | YTD Sales              |
| DATEADD            | Shift date period                | Previous Month         |
| SAMEPERIODLASTYEAR | Equivalent period last year      | Previous Year Sales    |
| PREVIOUSMONTH      | Previous calendar month          | Previous Month Sales   |
| PREVIOUSQUARTER    | Previous calendar quarter        | Previous Quarter Sales |
| PREVIOUSYEAR       | Previous calendar year           | Previous Year Sales    |
| DATESMTD           | Returns month-to-date date set   | Custom MTD             |
| DATESQTD           | Returns quarter-to-date date set | Custom QTD             |
| DATESYTD           | Returns year-to-date date set    | Custom YTD             |

### **Example using DATESMTD**

```dax
MTD Sales Using DATESMTD =
CALCULATE(
    [Total Sales],
    DATESMTD(DIM_DATE[Date])
)
```

This gives a result equivalent to the TOTALMTD approach in the usual date-table setup.

## **10. Dynamic Measures in DAX**

A **Dynamic Measure** changes its result based on user selections, filters, or conditions.

For example, a Power BI user may want to view:

- Total Sales
- Total Profit
- Total Quantity

Instead of creating three separate charts, we can create one dynamic measure that changes based on a slicer selection.

### **Example: Create a Metric Selector**

First, create a disconnected table using **Modeling → New Table**.

```dax
Metric Selector =
DATATABLE(
    "Metric", STRING,
    {
        {"Sales"},
        {"Profit"},
        {"Quantity"}
    }
)
```

This table does not need a relationship with the sales model.

### **Create the Dynamic Measure**

```dax
Selected Metric =
SWITCH(
    SELECTEDVALUE('Metric Selector'[Metric]),
    "Sales", [Total Sales],
    "Profit", [Total Profit],
    "Quantity", [Total Quantity],
    [Total Sales]
)
```

### **How it works**

| User selection | Dynamic measure displays |
| -------------- | ------------------------ |
| Sales          | Total Sales              |
| Profit         | Total Profit             |
| Quantity       | Total Quantity           |

### **How to use it**

1. Create the Metric Selector table.
2. Add the `Metric` column to a slicer.
3. Create the Selected Metric measure.
4. Add a Card or Chart visual.
5. Select Sales, Profit, or Quantity.
6. Observe the result changing dynamically.

[Practical usage of SELECTEDVALUE DAX function | by Nilantha KM | Medium](https://images.openai.com/static-rsc-4/zpMMqDqnGAaNDtVC3_1Rj1GxLcrO1_D2U0GFdhnTgLgS1MYHOdiMpVkqezkYbgwczehC7kEnPWKbDHF2wug35pdRrZzpxnub0miTt55ZdUnr-jzx49W8fDZTExZo8SUE7Ag4yNqsTFSEnTxE9aUdRctcDzdM8YuUbnQ98j1-3XM?purpose=inline)

[medium.com](https://medium.com/%40nilantha.sac/practical-usage-of-selectedvalue-dax-function-5d25969a7c68?utm_source=chatgpt.com)

**Business application:** Dynamic measures allow management to explore multiple metrics using fewer visuals and a more interactive dashboard.

## **11. KPI Calculations in Power BI**

**KPI stands for Key Performance Indicator.**

A KPI is a measurable value used to evaluate how effectively a business achieves its objectives.

For Lotus Electronics, important KPIs may include:

- Total Sales
- Total Profit
- Profit Margin
- Sales Growth %
- Target Achievement %
- Average Order Value
- Unique Customers

### **A. Total Sales**

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

### **B. Total Profit**

```dax
Total Profit =
SUM(FACT_SALES[Profit])
```

### **C. Profit Margin**

Profit Margin measures the percentage of revenue retained as profit.

\\[ \text{Profit Margin} = \frac{\text{Total Profit}}{\text{Total Sales}}\times100 \\]

```dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

### **D. Target Achievement %**

Suppose the company has a sales target table called `FACT_TARGETS`.

```dax
Total Target =
SUM(FACT_TARGETS[Target Amount])
```

Then:

```dax
Target Achievement % =
DIVIDE(
    [Total Sales],
    [Total Target],
    0
)
```

Example:

| Metric       | Amount     |
| ------------ | ---------- |
| Actual Sales | ₹9,00,000  |
| Sales Target | ₹10,00,000 |
| Achievement  | 90%        |

### **E. Target Variance**

```dax
Target Variance =
[Total Sales] - [Total Target]
```

If actual sales are ₹9,00,000 and target is ₹10,00,000:

Target Variance = -₹1,00,000.

### **F. Average Order Value (AOV)**

If each SalesID represents one order, use a distinct order count:

```dax
Total Orders =
DISTINCTCOUNT(FACT_SALES[SalesID])
```

```dax
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

**Important:** This assumes SalesID uniquely identifies an order. If the fact table contains multiple product rows per order, DISTINCTCOUNT is essential to avoid counting each order line as a separate order.

### **G. KPI Status**

```dax
Sales KPI Status =
SWITCH(
    TRUE(),
    [Target Achievement %] >= 1, "Target Achieved",
    [Target Achievement %] >= 0.8, "Near Target",
    "Below Target"
)
```

This classifies performance into three categories.

| Target Achievement | KPI Status      |
| ------------------ | --------------- |
| 100% or more       | Target Achieved |
| 80%–99.99%         | Near Target     |
| Below 80%          | Below Target    |

## **12. Building a Dynamic KPI Dashboard**

A KPI dashboard summarizes the most important business metrics in one place.

For Lotus Electronics, the dashboard could include:

**Lotus Electronics — Sales Performance**

Total Sales

# **₹60.0L**

+20% YoY

Total Profit

# **₹9.0L**

15% margin

Target Achievement

# **90%**

₹10L target

Unique Customers

# **1,250**

Illustrative value

**Suggested dashboard visuals**

- KPI Cards: Sales, Profit, Growth, Target Achievement.
- Line Chart: Monthly Sales and Previous Year Sales.
- Column Chart: Current Month vs Previous Month.
- Gauge: Target Achievement.
- Slicers: Year, Month, Region, Product Category.

  Illustrative dashboard layout. Values are examples, not actual Lotus Electronics sales data.

### **Recommended dashboard measures**

| Visual             | Measure              |
| ------------------ | -------------------- |
| Sales Card         | Total Sales          |
| Profit Card        | Total Profit         |
| Growth Card        | YoY Growth %         |
| Target Card        | Target Achievement % |
| Monthly Line Chart | Total Sales          |
| Comparison Chart   | Previous Year Sales  |
| Gauge              | Target Achievement % |
| Customer Card      | Unique Customers     |

## **13. Common Time Intelligence Mistakes**

| Mistake                          | Why it is a problem                        | Solution                       |
| -------------------------------- | ------------------------------------------ | ------------------------------ |
| No Date Table                    | Time calculations may not work as expected | Create a proper Date Table     |
| Missing dates                    | Incomplete date context                    | Use continuous calendar dates  |
| Wrong relationship               | Filters may not flow correctly             | Verify Date Table relationship |
| Month sorting alphabetically     | Incorrect chart sequence                   | Sort by Month Number           |
| Using text dates                 | Date calculations may fail                 | Set data type to Date          |
| Wrong previous-period comparison | Misleading growth result                   | Check date context             |
| Dividing by zero                 | Errors or misleading values                | Use DIVIDE()                   |
| Comparing incomplete periods     | Misleading performance interpretation      | Compare equivalent periods     |

### **Important advanced note**

Time Intelligence calculations require careful attention to the selected date range.

For example, comparing 1–15 March this year with the entire month of February can give a misleading growth interpretation. Analysts should compare equivalent completed or elapsed periods whenever the business question requires it.

Also, classic functions such as TOTALYTD and SAMEPERIODLASTYEAR may behave differently from expectations when the Date Table is incomplete, incorrectly related, or filtered in an unintended way.

## **14. Quick Revision**

| Topic              | Key takeaway                                     |
| ------------------ | ------------------------------------------------ |
| Date Table         | Continuous calendar table used for time analysis |
| MTD                | Sales from beginning of month                    |
| QTD                | Sales from beginning of quarter                  |
| YTD                | Sales from beginning of year                     |
| DATEADD            | Shifts the current date context                  |
| SAMEPERIODLASTYEAR | Compares equivalent dates from last year         |
| MoM Growth         | Current month vs previous month                  |
| YoY Growth         | Current year vs previous year                    |
| Dynamic Measure    | Changes according to user selection              |
| KPI                | Measures business performance                    |
| DIVIDE             | Safe division with optional alternate result     |

## **15. Knowledge Check**

**Advanced DAX Quiz**

0/7 answered

**1. What is the main purpose of a Date Table?**

Store customer details

Provide a continuous calendar for time analysis

Calculate profit automatically

**2. Which function calculates Month-to-Date sales?**

TOTALYTD

TOTALQTD

TOTALMTD

**3. Which function shifts the current date context backward by one month?**

DATEADD

SUMX

DISTINCTCOUNT

**4. Which function calculates sales for the equivalent period last year?**

PREVIOUSMONTH

SAMEPERIODLASTYEAR

TOTALQTD

**5. What does MoM Growth measure?**

Monthly performance compared with the previous month

Yearly performance compared with the previous year

Profit divided by sales

**6. Which DAX function helps create a metric selector?**

SWITCH

COUNT

MIN

**7. What does Target Achievement % calculate?**

Target divided by customers

Actual sales divided by target

Profit divided by cost

Submit answers

## **16. Practical Assignment — Advanced DAX Sales Analysis**

**Business scenario:** Lotus Electronics management wants to compare its current sales performance with previous months and years.

Use the existing Power BI model from Days 33 and 34.

### **Task 1 — Create a Date Table**

Create a Date Table using CALENDAR and add:

- Date
- Year
- Month
- Month Number
- Quarter
- Year-Month
- Day Name

Mark it as a Date Table and establish the relationship with FACT_SALES.

### **Task 2 — Create Time Intelligence Measures**

Create:

- Total Sales
- MTD Sales
- QTD Sales
- YTD Sales
- Previous Month Sales
- Previous Quarter Sales
- Previous Year Sales

### **Task 3 — Create Growth Measures**

Create:

- MoM Growth Amount
- MoM Growth %
- YoY Growth Amount
- YoY Growth %
- Profit Growth %

### **Task 4 — Create KPI Measures**

Create:

- Total Profit
- Profit Margin %
- Target Achievement %
- Target Variance
- Average Order Value
- Sales KPI Status

### **Task 5 — Create Dynamic Measures**

Create a Metric Selector with:

- Sales
- Profit
- Quantity

Use SWITCH and SELECTEDVALUE to make a dynamic measure.

### **Task 6 — Build the Dashboard**

Include:

- Four KPI Cards.
- Monthly Sales Line Chart.
- Previous Year vs Current Year comparison.
- Sales Growth Chart.
- Target Achievement Gauge.
- Year, Month, City, and Product Category slicers.

### **Expected learning outcome**

By completing this assignment, you should be able to build a time-based sales analysis dashboard and explain how sales performance changes across months, quarters, and years.

## **17. Day 35 — Interview Questions**

1. What is Time Intelligence in Power BI?
2. Why is a Date Table important?
3. What is the difference between MTD, QTD, and YTD?
4. Explain DATEADD() with an example.
5. What is the difference between DATEADD() and SAMEPERIODLASTYEAR()?
6. How do you calculate Month-over-Month growth?
7. How do you calculate Year-over-Year growth?
8. What is a dynamic measure?
9. How do SWITCH() and SELECTEDVALUE() work together?
10. What is a KPI, and how do you calculate target achievement?

## **18. Next Topic**

Next lesson

**Day 36 — Power BI Dashboard Development**

Topics:

- Dashboard layout and design
- KPI cards
- Interactive slicers
- Drill-down and drill-through
- Report tooltips
- Bookmarks
- Buttons and navigation
- Conditional formatting
- Publishing reports
- Power BI Service introduction

**Goal:** Combine data modeling, Power Query, DAX, and visualization to build a complete interactive business dashboard.
