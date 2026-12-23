# **Day 34 — DAX Fundamentals in Power BI**

**Phase 9: Power BI + Data Modeling + DAX**

## **1. Learning Objectives**

By the end of this session, you should be able to:

- Understand what DAX is and why analysts use it.
- Differentiate calculated columns from measures.
- Create calculations using SUM, COUNT, and DISTINCTCOUNT.
- Understand and use CALCULATE and FILTER.
- Perform row-by-row calculations using SUMX and COUNTX.
- Understand row context and filter context.
- Create business KPIs for a Power BI dashboard.

## **2. What is DAX?**

**DAX (Data Analysis Expressions)** is a formula language used in Power BI, Power Pivot, and SQL Server Analysis Services.

DAX helps analysts create calculations, business metrics, KPIs, and analytical summaries from data models.

Think of DAX as the calculation engine of Power BI.

**Example business questions DAX can answer:**

- What are the total sales?
- How many orders were placed?
- How many unique customers purchased products?
- What is the total profit?
- What are the sales for a particular city?
- What were the sales in the previous year?

### **Where is DAX used?**

| DAX feature       | Purpose                                         |
| ----------------- | ----------------------------------------------- |
| Calculated Column | Creates a calculated value for each row         |
| Measure           | Calculates results dynamically based on filters |
| Calculated Table  | Creates a new table using a DAX expression      |

### **Basic DAX syntax**

```dax
Measure Name = FUNCTION(Table[Column])
```

Example:

```dax
Total Sales = SUM(FACT_SALES[Sales Amount])
```

**Remember:** DAX formulas usually begin with a name followed by `=` and an expression.

## **3. Calculated Columns**

A **Calculated Column** is a new column created using a DAX formula. Power BI calculates a value for every row in the table and stores the result in the data model.

### **Example**

Suppose Lotus Electronics has this sales table:

| Product  | Quantity | Unit Price |
| -------- | -------- | ---------- |
| Laptop   | 2        | ₹50,000    |
| Mouse    | 5        | ₹500       |
| Keyboard | 3        | ₹1,000     |
| Monitor  | 2        | ₹12,000    |

We want to calculate the sales amount for every row.

**DAX formula:**

```dax
Sales Amount =
FACT_SALES[Quantity] *
FACT_SALES[Unit Price]
```

Result:

| Product  | Quantity | Unit Price | Sales Amount |
| -------- | -------- | ---------- | ------------ |
| Laptop   | 2        | ₹50,000    | ₹1,00,000    |
| Mouse    | 5        | ₹500       | ₹2,500       |
| Keyboard | 3        | ₹1,000     | ₹3,000       |
| Monitor  | 2        | ₹12,000    | ₹24,000      |

### **How to create a calculated column**

1. Open Power BI Desktop.
2. Select the Data View.
3. Select the `FACT_SALES` table.
4. Go to **Table tools → New column**.
5. Enter the DAX formula.
6. Press Enter.

[Solved: Track price changes - Microsoft Fabric Community](https://images.openai.com/static-rsc-4/3OYisZmJcD46yVioncwAsYXdXBOQf8PVPuLjGWLBm0el318CNC_i5J7NhZELar4wSvsZzsorkDSz83je8hShr7it_1vMPfdMfyAaPp4kf3Kto8ZuWIfX6nTeaqhZ2Y785vaj-xpRKVaLIkSLwl6y6RA_oPEZ1rAfN7o2yxkXCcE?purpose=inline)

[community.fabric.microsoft.com](https://community.fabric.microsoft.com/t5/Desktop/Track-price-changes/td-p/149563?utm_source=chatgpt.com)

### **Other calculated column examples**

**1. Profit per row**

```dax
Profit =
FACT_SALES[Sales Amount] -
FACT_SALES[Cost Amount]
```

**2. Order Category**

```dax
Order Category =
IF(
    FACT_SALES[Sales Amount] >= 50000,
    "High Value",
    "Regular"
)
```

**3. Year from order date**

```dax
Order Year =
YEAR(FACT_SALES[Order Date])
```

**Business application:** Calculated columns are useful for categorizing transactions, creating row-level calculations, and generating labels for filtering or grouping.

## **4. Measures**

A **Measure** is a DAX calculation that produces a result dynamically based on the current filter context.

Unlike a calculated column, a measure does not store a separate result for every row. It calculates the result when a visual or report needs it.

### **Example**

Suppose Lotus Electronics wants to calculate total sales.

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

If the report has no filters, the measure displays total sales for all records.

If a user selects:

- City = Indore
- Year = 2026
- Category = Laptop

The same measure calculates sales only for the selected data.

[✅    Power BI DAX - Guida per principianti alle funzioni DAX in Power BI  |     Excel, VBA e Power BI  2026](https://images.openai.com/static-rsc-4/bzgks5P2KwfYfoTm1wv9rH1Hnzt09_Az1m6WUW7dDX51xll0d8HNsV-U_va4latS45JjZYRj8fsLqrMc_965wlFhLEytdx66daJZcjVOt_I-pKU_PbpAusPMR-MibA52Vi6M8dKh3qlRrLdMLB_v5jFD7sEzBdbHLfeN2oHEFoo?purpose=inline)

[it.know-base.net](https://it.know-base.net/7580284-power-bi-dax?utm_source=chatgpt.com)

### **How to create a measure**

1. Select the `FACT_SALES` table.
2. Go to **Table tools → New measure** or **Home → New measure**.
3. Enter the DAX formula.
4. Press Enter.
5. Add the measure to a Card, Table, Matrix, or Chart.

### **Example measures**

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
Average Sales =
AVERAGE(FACT_SALES[Sales Amount])
```

**Business application:** Measures are the foundation of Power BI dashboards because they respond dynamically to slicers, filters, and visual selections.

## **5. Calculated Columns vs Measures**

This is one of the most important concepts in DAX.

| Feature              | Calculated Column                      | Measure                       |
| -------------------- | -------------------------------------- | ----------------------------- |
| Calculation          | Row by row                             | On demand                     |
| Storage              | Stored in model                        | Result calculated dynamically |
| Context              | Row context                            | Filter context                |
| Changes with slicers | Individual stored values do not change | Result changes                |
| Used in              | Slicers, rows, columns, categories     | Cards, charts, KPIs           |
| Example              | Profit per transaction                 | Total Profit                  |

### **Simple example**

**Calculated Column:**

```dax
Profit =
FACT_SALES[Sales Amount] -
FACT_SALES[Cost Amount]
```

This calculates profit for each transaction.

**Measure:**

```dax
Total Profit =
SUM(FACT_SALES[Profit])
```

This calculates the total profit for the currently selected data.



Best practice

&#x20;Prefer measures for aggregated business calculations. Use calculated columns when you need a row-level value for grouping, filtering, or relationships.



## **6. Important DAX Aggregation Functions**

### **A. SUM()**

**Purpose:** Adds all numeric values in a column.

Syntax:

```dax
SUM(Table[Column])
```

Example:

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

Suppose sales values are ₹10,000, ₹20,000, and ₹30,000.

Result = ₹60,000.

**Business use:** Calculate total revenue, profit, quantity, or expenses.

### **B. COUNT()**

**Purpose:** Counts the number of non-blank values in a column containing numeric values.

Syntax:

```dax
COUNT(Table[Column])
```

Example:

```dax
Total Transactions =
COUNT(FACT_SALES[SalesID])
```

If the SalesID column contains 500 non-blank numeric values, the result is 500.

**Important:** COUNT is designed for numeric values. For text identifiers, use COUNTA or COUNTROWS depending on what you need to count.

### **C. DISTINCTCOUNT()**

**Purpose:** Counts unique values in a column.

Syntax:

```dax
DISTINCTCOUNT(Table[Column])
```

Example:

```dax
Unique Customers =
DISTINCTCOUNT(FACT_SALES[CustomerID])
```

Suppose customer IDs are:

`101, 102, 101, 103, 102, 104`

Result = 4 unique customers.

**Business use:**

- Unique customers
- Unique products sold
- Unique orders
- Unique suppliers

**Important:** DISTINCTCOUNT counts BLANK as a distinct value if one exists. Use DISTINCTCOUNTNOBLANK when you want to exclude blank values.

### **Function comparison**

| Function      | What it does                    | Example                 |
| ------------- | ------------------------------- | ----------------------- |
| SUM           | Adds numeric values             | Total Revenue           |
| COUNT         | Counts non-blank numeric values | Numeric Transaction IDs |
| DISTINCTCOUNT | Counts unique values            | Unique Customers        |
| AVERAGE       | Calculates arithmetic mean      | Average Order Value     |
| MIN           | Returns smallest value          | Lowest Sale             |
| MAX           | Returns largest value           | Highest Sale            |

## **7. CALCULATE() Function**

Very important DAX function

**CALCULATE()** evaluates an expression after modifying the filter context.

In simple terms, CALCULATE lets an analyst calculate a measure under specific conditions.

### **Syntax**

```dax
CALCULATE(
    Expression,
    Filter1,
    Filter2
)
```

### **Example 1: Sales for laptops only**

```dax
Laptop Sales =
CALCULATE(
    SUM(FACT_SALES[Sales Amount]),
    DIM_PRODUCT[Category] = "Laptop"
)
```

This calculates sales only for the Laptop category.

### **Example 2: Sales for Indore**

```dax
Indore Sales =
CALCULATE(
    [Total Sales],
    DIM_CUSTOMER[City] = "Indore"
)
```

### **Example 3: Sales for 2026**

```dax
Sales 2026 =
CALCULATE(
    [Total Sales],
    DIM_DATE[Year] = 2026
)
```

### **Why is CALCULATE important?**

Imagine a company wants to compare:

- Total sales
- Laptop sales
- Indore sales
- Sales in 2026
- Sales from a specific product category

Instead of creating separate filtered tables, you can use CALCULATE to modify the context in which a measure is evaluated.

**Business application:** CALCULATE is widely used for KPI calculations, target comparisons, time intelligence, and conditional business reporting.

## **8. FILTER() Function**

**FILTER()** returns a table containing only the rows that satisfy a specified condition.

It is commonly used inside CALCULATE and other DAX expressions.

### **Syntax**

```dax
FILTER(
    Table,
    Condition
)
```

### **Example: Sales from transactions greater than ₹50,000**

```dax
High Value Sales =
CALCULATE(
    [Total Sales],
    FILTER(
        FACT_SALES,
        FACT_SALES[Sales Amount] > 50000
    )
)
```

This calculates the total sales amount from rows where the transaction amount is greater than ₹50,000.

### **Another example: Profitable transactions**

```dax
Profitable Sales =
CALCULATE(
    [Total Sales],
    FILTER(
        FACT_SALES,
        FACT_SALES[Profit] > 0
    )
)
```

### **CALCULATE vs FILTER**

| CALCULATE                                          | FILTER                          |
| -------------------------------------------------- | ------------------------------- |
| Evaluates an expression in modified filter context | Returns a filtered table        |
| Applies or modifies filters                        | Defines row-level conditions    |
| Can accept simple filter conditions                | Can evaluate complex conditions |
| Example: Filter Category = Laptop                  | Example: Sales Amount > 50,000  |

**Remember:** FILTER is not itself an aggregation function. It returns a table, which can then be used in a calculation.

## **9. SUMX() Function**

**SUMX()** is an iterator function. It evaluates an expression for each row of a table and then adds all the results.

### **Syntax**

```dax
SUMX(
    Table,
    Expression
)
```

### **Example: Calculate total revenue**

Suppose the table contains:

| Product  | Quantity | Unit Price |
| -------- | -------- | ---------- |
| Laptop   | 2        | ₹50,000    |
| Mouse    | 5        | ₹500       |
| Keyboard | 3        | ₹1,000     |

We want to calculate:

Quantity × Unit Price for every row, then add the results.

**DAX formula:**

```dax
Total Revenue =
SUMX(
    FACT_SALES,
    FACT_SALES[Quantity] *
    FACT_SALES[Unit Price]
)
```

Calculation:

- Laptop: 2 × ₹50,000 = ₹1,00,000
- Mouse: 5 × ₹500 = ₹2,500
- Keyboard: 3 × ₹1,000 = ₹3,000

**Total Revenue = ₹1,05,500**

### **SUM() vs SUMX()**

| SUM()                       | SUMX()                                                |
| --------------------------- | ----------------------------------------------------- |
| Adds values from one column | Evaluates an expression for each row and adds results |
| Direct aggregation          | Iterator function                                     |
| Requires a column           | Requires a table and expression                       |
| `SUM(Table[Sales])`         | `SUMX(Table, Quantity * Price)`                       |

**Business application:** Calculate revenue, cost, profit, commission, and tax when the value must be calculated from multiple columns.

## **10. COUNTX() Function**

**COUNTX()** evaluates an expression for each row of a table and counts the non-blank numeric results.

### **Syntax**

```dax
COUNTX(
    Table,
    Expression
)
```

### **Example**

Count how many sales transactions have a positive profit.

```dax
Profitable Transaction Count =
COUNTX(
    FILTER(
        FACT_SALES,
        FACT_SALES[Profit] > 0
    ),
    FACT_SALES[Profit]
)
```

This counts the non-blank numeric Profit values for transactions where profit is positive.

### **Another example**

Count the number of transactions where quantity multiplied by unit price produces a non-blank numeric result:

```dax
Calculated Sales Count =
COUNTX(
    FACT_SALES,
    FACT_SALES[Quantity] *
    FACT_SALES[Unit Price]
)
```

**Business application:** Count qualifying transactions based on a calculated expression.

**Important:** If you simply want to count rows in a table, use COUNTROWS. If you want to count non-blank values in a text or numeric column, consider COUNTA.

## **11. Understanding Context in DAX**

Context is one of the most important concepts in DAX.

It determines which rows are considered when Power BI evaluates a formula.

There are two main types of context to understand:

1. Row Context
2. Filter Context

### **A. Row Context**

**Row Context means DAX evaluates a calculation for the current row.**

It is commonly used in calculated columns and iterator functions such as SUMX and COUNTX.

Example:

```dax
Profit =
FACT_SALES[Sales Amount] -
FACT_SALES[Cost Amount]
```

Power BI calculates profit separately for each row.

| Sales Amount | Cost Amount | Profit |
| ------------ | ----------- | ------ |
| 50,000       | 40,000      | 10,000 |
| 20,000       | 15,000      | 5,000  |
| 30,000       | 22,000      | 8,000  |

Each row gets its own calculation.

### **B. Filter Context**

**Filter Context means the set of filters applied to a calculation.**

Filters can come from:

- Slicers
- Visual-level filters
- Page-level filters
- Report-level filters
- Rows and columns in a visual
- DAX functions such as CALCULATE

Example:

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

Imagine the report has a City slicer.

[Slicers In Power BI | Tutorials on How to Add Slicers in Power BI](https://images.openai.com/static-rsc-4/vpBzPq5XPpjtIPiAVW76Y8hwFAyAMUmtubZpLzGZhqL1B4BgzceoAApgb7y4lyO-6PbBBGhlz0_H2STtbUVv46O1nRK70JeStBm7AgHk25lcDJA8MvL7g_6UwZJsRraZBsbWHCIQ7ZiMgCO-ObHR6jYMvpUx-azLqKV0S0e5boE?purpose=inline)

[educba.com](https://www.educba.com/slicers-in-power-bi/?utm_source=chatgpt.com)

| Selected City | Total Sales |
| ------------- | ----------- |
| Indore        | ₹5,00,000   |
| Bhopal        | ₹3,00,000   |
| Pune          | ₹4,00,000   |

The measure remains the same, but its result changes according to the selected city.

### **Row Context vs Filter Context**

| Feature       | Row Context                      | Filter Context                       |
| ------------- | -------------------------------- | ------------------------------------ |
| Meaning       | Current row being evaluated      | Rows included in calculation         |
| Common use    | Calculated columns               | Measures                             |
| Created by    | Calculated columns and iterators | Slicers, visuals, filters, CALCULATE |
| Example       | Quantity × Price                 | Sales for Indore                     |
| Main question | What is the value for this row?  | Which data should be included?       |

### **C. How CALCULATE changes filter context**

Consider:

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

Now:

```dax
Laptop Sales =
CALCULATE(
    [Total Sales],
    DIM_PRODUCT[Category] = "Laptop"
)
```

The first measure calculates sales using the existing filter context.

The second measure modifies the filter context to include Laptop sales.

### **Visual understanding**

**Row Context**

**Current transaction**

Quantity × Unit Price

**Row-level Sales Amount**

**Filter Context**

**Report filters**

City = Indore, Year = 2026

**Filtered Total Sales**

**Important analyst concept:** A measure is not automatically row-by-row just because it appears in a table visual. The visual creates filter context for each displayed row or group.

## **12. Practical DAX Measures for Lotus Electronics**

Assume the data model contains `FACT_SALES`, `DIM_CUSTOMER`, `DIM_PRODUCT`, and `DIM_DATE`, as introduced in Day 33.

Create the following measures:

**1. Total Sales**

```dax
Total Sales =
SUM(FACT_SALES[Sales Amount])
```

**2. Total Profit**

```dax
Total Profit =
SUM(FACT_SALES[Profit])
```

**3. Total Quantity**

```dax
Total Quantity =
SUM(FACT_SALES[Quantity])
```

**4. Total Transactions**

```dax
Total Transactions =
COUNT(FACT_SALES[SalesID])
```

This assumes SalesID is numeric and non-blank for every transaction.

**5. Unique Customers**

```dax
Unique Customers =
DISTINCTCOUNT(FACT_SALES[CustomerID])
```

**6. Laptop Sales**

```dax
Laptop Sales =
CALCULATE(
    [Total Sales],
    DIM_PRODUCT[Category] = "Laptop"
)
```

**7. High Value Sales**

```dax
High Value Sales =
CALCULATE(
    [Total Sales],
    FILTER(
        FACT_SALES,
        FACT_SALES[Sales Amount] > 50000
    )
)
```

**8. Total Revenue Using SUMX**

```dax
Revenue Using SUMX =
SUMX(
    FACT_SALES,
    FACT_SALES[Quantity] *
    FACT_SALES[Unit Price]
)
```

**9. Average Transaction Value**

```dax
Average Transaction Value =
DIVIDE(
    [Total Sales],
    [Total Transactions],
    0
)
```

**10. Profit Margin**

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

Format Profit Margin as a percentage in Power BI.

## **13. Best Practices for DAX**

1. Prefer measures for dynamic calculations and dashboard KPIs.
2. Use calculated columns only when you need stored row-level results.
3. Give measures meaningful names, such as `Total Sales` instead of `Measure 1`.
4. Use `DIVIDE()` instead of `/` when dividing values that may have a zero denominator.
5. Understand filter context before writing complex DAX formulas.
6. Use `SUMX()` when calculations require row-by-row expressions.
7. Use `COUNTROWS()` when the requirement is to count table rows.
8. Avoid unnecessary calculated columns because they can increase model size.
9. Organize measures in dedicated measure tables or folders when the model becomes large.
10. Format currency, percentage, and whole-number measures appropriately.

## **14. Quick Revision**

| Function / Concept | Purpose                                     | Example                     |
| ------------------ | ------------------------------------------- | --------------------------- |
| DAX                | Power BI formula language                   | Business calculations       |
| Calculated Column  | Row-level stored calculation                | Profit per transaction      |
| Measure            | Dynamic calculation                         | Total Sales                 |
| SUM                | Adds values                                 | `SUM(Sales)`                |
| COUNT              | Counts numeric non-blank values             | `COUNT(SalesID)`            |
| DISTINCTCOUNT      | Counts unique values                        | `DISTINCTCOUNT(CustomerID)` |
| CALCULATE          | Modifies filter context                     | Laptop Sales                |
| FILTER             | Returns filtered rows                       | Sales greater than ₹50,000  |
| SUMX               | Calculates each row, then sums              | Quantity × Price            |
| COUNTX             | Counts non-blank numeric expression results | Count positive profits      |
| Row Context        | Current row evaluation                      | Profit per row              |
| Filter Context     | Filters applied to calculation              | Sales for Indore            |

## **15. Knowledge Check**

**DAX Fundamentals Quiz**

0/6 answered

**1. Which DAX feature calculates and stores a value for every row?**

Measure

Calculated Column

Slicer

**2. Which DAX function counts unique customers?**

COUNT

SUM

DISTINCTCOUNT

**3. Which function modifies filter context?**

CALCULATE

COUNTX

AVERAGE

**4. Which function calculates an expression for each row and then adds the results?**

SUM

SUMX

COUNT

**5. A City slicer changes the result of a Total Sales measure. Which concept is involved?**

Row Context

Filter Context

Data Type

**6. Which function returns a filtered table?**

FILTER

SUM

DISTINCTCOUNT

Submit answers

## **16. Practical Assignment — Build a DAX Calculation Model**

**Business scenario:** Lotus Electronics wants to analyze its sales performance using Power BI.

Use the sales model developed in Day 33.

### **Tasks**

1\. Create a calculated column for Profit:

```dax
Profit =
FACT_SALES[Sales Amount] -
FACT_SALES[Cost Amount]
```

2. Create these measures:
   - Total Sales
   - Total Profit
   - Total Quantity
   - Total Transactions
   - Unique Customers
   - Average Transaction Value
   - Profit Margin
3. Create a CALCULATE measure for Laptop Sales.
4. Create a FILTER-based measure for transactions above ₹50,000.
5. Create a SUMX measure to calculate revenue from Quantity × Unit Price.
6. Create a COUNTX measure to count profitable transactions.
7. Add Card visuals for Total Sales, Total Profit, Unique Customers, and Profit Margin.
8. Add a City slicer and a Year slicer.
9. Change slicer selections and observe how your measures respond.

### **Expected learning outcome**

You should be able to create DAX calculations, distinguish calculated columns from measures, and explain how row context and filter context affect the results.

## **17. What Comes Next?**

Next lesson

**Day 35 — Advanced DAX**

Topics:

- Time intelligence
- DATEADD and SAMEPERIODLASTYEAR
- TOTALYTD
- Running totals
- Ranking with RANKX
- ALL and ALLEXCEPT
- ALLSELECTED
- REMOVEFILTERS
- Variables using VAR and RETURN
- Year-over-year and month-over-month analysis

**Goal:** Build advanced business calculations and comparisons for professional Power BI reports.
