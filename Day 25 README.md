# **Day 25 — Advanced Pandas**

Day 25 Learning Notes

## **1. Introduction to Advanced Pandas**

Advanced Pandas focuses on combining multiple datasets, restructuring data, applying custom calculations, creating analytical features, and preparing reports for business decision-making.

In real-world Data Analytics, data is rarely available in one single table.

For example, an e-commerce company may maintain separate datasets for:

- Customers
- Orders
- Products
- Payments
- Sales targets
- Regions

A data analyst needs to combine these datasets, calculate business metrics, restructure information, and create reports.

Pandas provides several advanced functions to perform these tasks.

### **Topics covered today**

| Topic             | Purpose                                                                     |
| ----------------- | --------------------------------------------------------------------------- |
| Merge             | Combine DataFrames using common columns                                     |
| Join              | Combine DataFrames using indexes                                            |
| Concat            | Stack DataFrames together                                                   |
| Pivot             | Restructure data into a summary table                                       |
| Melt              | Convert wide data into long format                                          |
| Apply             | Apply custom functions                                                      |
| Transform         | Perform group-based calculations while retaining the original row structure |
| Feature creation  | Create new analytical columns                                               |
| Exporting         | Save processed datasets                                                     |
| Business workflow | Complete an end-to-end analysis                                             |

### **Import Pandas**

```
import pandas as pdimport numpy as np
```

## **2. Merge**

**Merge** is used to combine two or more DataFrames based on one or more common columns.

It is similar to SQL JOIN operations.

### **Business example**

An e-commerce company has two datasets.

**Customers Dataset**

| Customer_ID | Customer | City   |
| ----------- | -------- | ------ |
| 101         | Amit     | Indore |
| 102         | Neha     | Bhopal |
| 103         | Rahul    | Pune   |
| 104         | Priya    | Mumbai |

**Orders Dataset**

| Order_ID | Customer_ID | Sales |
| -------- | ----------- | ----- |
| 501      | 101         | 15000 |
| 502      | 102         | 25000 |
| 503      | 101         | 10000 |
| 504      | 103         | 30000 |

The company wants to combine customer details with order information.

### **Step 1: Create DataFrames**

```
import pandas as pdcustomers = pd.DataFrame({    "Customer_ID": [101, 102, 103, 104],    "Customer": ["Amit", "Neha", "Rahul", "Priya"],    "City": ["Indore", "Bhopal", "Pune", "Mumbai"]})orders = pd.DataFrame({    "Order_ID": [501, 502, 503, 504],    "Customer_ID": [101, 102, 101, 103],    "Sales": [15000, 25000, 10000, 30000]})
```

### **Step 2: Inner Merge**

An inner merge returns only records with matching keys in both datasets.

```
result = pd.merge(    customers,    orders,    on="Customer_ID",    how="inner")print(result)
```

Output:

| Customer_ID | Customer | City   | Order_ID | Sales |
| ----------- | -------- | ------ | -------- | ----- |
| 101         | Amit     | Indore | 501      | 15000 |
| 101         | Amit     | Indore | 503      | 10000 |
| 102         | Neha     | Bhopal | 502      | 25000 |
| 103         | Rahul    | Pune   | 504      | 30000 |

Customer 104 does not appear because there is no matching order.

### **Types of Merge**

**A. Inner Merge**

Returns only matching records.

```
pd.merge(customers, orders, on="Customer_ID", how="inner")
```

**B. Left Merge**

Returns all records from the left DataFrame and matching records from the right DataFrame.

```
pd.merge(customers, orders, on="Customer_ID", how="left")
```

Customer 104 will also appear, with missing order details.

**C. Right Merge**

Returns all records from the right DataFrame and matching records from the left DataFrame.

```
pd.merge(customers, orders, on="Customer_ID", how="right")
```

**D. Outer Merge**

Returns all records from both DataFrames, matching records where possible.

```
pd.merge(customers, orders, on="Customer_ID", how="outer")
```

### **Visual understanding of merge types**

## **Types of Merge**

**Inner**

Only matching records

**Left**

All left + matching right

**Right**

All right + matching left

**Outer**

All records from both

Conceptual illustration of the records retained by each merge type.

### **Merge using different column names**

Sometimes the matching columns have different names.

```
result = pd.merge(    customers,    orders,    left_on="Customer_ID",    right_on="Customer_ID",    how="inner")
```

If the key columns have different names, specify their respective names using `left_on` and `right_on`.

### **Merge on multiple columns**

```
pd.merge(    df1,    df2,    on=["Product_ID", "City"],    how="inner")
```

### **Important: Validate merge relationships**

You can check whether the relationship between datasets is as expected.

```
pd.merge(    customers,    orders,    on="Customer_ID",    how="left",    validate="one_to_many")
```

This checks that each customer appears at most once in the customer dataset, while they may have multiple orders.

**Business application:**

- Combine customer and order data.
- Combine product details with sales transactions.
- Connect employee records with department information.
- Build a complete customer purchase report.

**Remember:** Use `merge()` when two datasets share a common key column.

## **3. Join**

**Join** combines two DataFrames based on their index by default.

It is similar to merge, but its common use case is combining data using index labels.

### **Example**

```
import pandas as pdcustomers = pd.DataFrame({    "Customer": ["Amit", "Neha", "Rahul"],    "City": ["Indore", "Bhopal", "Pune"]}, index=[101, 102, 103])sales = pd.DataFrame({    "Sales": [15000, 25000, 30000]}, index=[101, 102, 103])
```

### **A. Basic Join**

```
result = customers.join(sales)print(result)
```

Output:

| Index | Customer | City   | Sales |
| ----- | -------- | ------ | ----- |
| 101   | Amit     | Indore | 15000 |
| 102   | Neha     | Bhopal | 25000 |
| 103   | Rahul    | Pune   | 30000 |

### **B. Left Join**

```
customers.join(sales, how="left")
```

### **C. Inner Join**

```
customers.join(sales, how="inner")
```

### **D. Outer Join**

```
customers.join(sales, how="outer")
```

### **Merge vs Join**

| Merge                                    | Join                                           |
| ---------------------------------------- | ---------------------------------------------- |
| Usually combines using columns           | Usually combines using indexes                 |
| Uses `pd.merge()` or `DataFrame.merge()` | Uses `DataFrame.join()`                        |
| Can match multiple columns               | Can join using index or a key column with `on` |
| Similar to SQL JOIN                      | Also similar to SQL JOIN                       |

**Business application:** Combine customer information and sales metrics when both datasets use the same customer ID as their index.

**Remember:** `merge()` is commonly used for matching columns; `join()` is convenient for index-based combinations.

## **4. Concat**

**Concat (Concatenation)** is used to combine multiple DataFrames by stacking them vertically or placing them horizontally.

It does not require a common matching key.

### **A. Vertical Concatenation**

Adds rows from one DataFrame below another.

```
df1 = pd.DataFrame({    "Product": ["Laptop", "Mobile"],    "Sales": [55000, 25000]})df2 = pd.DataFrame({    "Product": ["Tablet", "Monitor"],    "Sales": [18000, 12000]})result = pd.concat(    [df1, df2],    axis=0)print(result)
```

Output:

|   | Product | Sales |
| - | ------- | ----- |
| 0 | Laptop  | 55000 |
| 1 | Mobile  | 25000 |
| 0 | Tablet  | 18000 |
| 1 | Monitor | 12000 |

### **Reset the index**

```
result = pd.concat(    [df1, df2],    ignore_index=True)
```

### **B. Horizontal Concatenation**

Adds columns side by side, aligning rows by index.

```
df1 = pd.DataFrame({    "Customer": ["Amit", "Neha"]})df2 = pd.DataFrame({    "Sales": [15000, 25000]})result = pd.concat(    [df1, df2],    axis=1)
```

Output:

|   | Customer | Sales |
| - | -------- | ----- |
| 0 | Amit     | 15000 |
| 1 | Neha     | 25000 |

### **C. Concatenate multiple DataFrames**

```
result = pd.concat(    [jan_sales, feb_sales, mar_sales],    ignore_index=True)
```

### **Important parameters**

| Parameter           | Purpose                             |
| ------------------- | ----------------------------------- |
| `axis=0`            | Stack rows vertically               |
| `axis=1`            | Combine columns horizontally        |
| `ignore_index=True` | Create a fresh index                |
| `join="inner"`      | Keep only shared columns or indexes |
| `join="outer"`      | Keep all columns or indexes         |

**Business application:**

- Combine monthly sales files.
- Combine sales records from multiple branches.
- Consolidate quarterly datasets.
- Combine reports from different departments.

**Remember:** Use `concat()` when you want to stack datasets rather than match records using a key.

## **5. Pivot**

A **Pivot Table** is used to summarize and reorganize data into a table format.

It allows analysts to view business metrics across different categories.

Pandas provides `pivot()` and `pivot_table()`.

### **Example dataset**

```
data = {    "City": ["Indore", "Indore", "Bhopal", "Bhopal", "Pune", "Pune"],    "Product": ["Laptop", "Mobile", "Laptop", "Mobile", "Laptop", "Mobile"],    "Sales": [55000, 25000, 60000, 30000, 50000, 20000]}df = pd.DataFrame(data)
```

### **A. Using pivot_table()**

```
pivot = pd.pivot_table(    df,    values="Sales",    index="City",    columns="Product",    aggfunc="sum")print(pivot)
```

Output:

| City   | Laptop | Mobile |
| ------ | ------ | ------ |
| Bhopal | 60000  | 30000  |
| Indore | 55000  | 25000  |
| Pune   | 50000  | 20000  |

### **Understanding the parameters**

| Parameter    | Meaning                             |
| ------------ | ----------------------------------- |
| `values`     | Column to calculate                 |
| `index`      | Rows of the pivot table             |
| `columns`    | Columns of the pivot table          |
| `aggfunc`    | Calculation to perform              |
| `fill_value` | Value used for missing combinations |

### **B. Using a different aggregation function**

```
pd.pivot_table(    df,    values="Sales",    index="City",    columns="Product",    aggfunc="mean")
```

### **C. Multiple aggregations**

```
pd.pivot_table(    df,    values="Sales",    index="City",    columns="Product",    aggfunc=["sum", "mean"])
```

### **D. Replace missing combinations with zero**

```
pd.pivot_table(    df,    values="Sales",    index="City",    columns="Product",    aggfunc="sum",    fill_value=0)
```

### **Difference between pivot() and pivot_table()**

| `pivot()`                                 | `pivot_table()`                                             |
| ----------------------------------------- | ----------------------------------------------------------- |
| Restructures data                         | Restructures and summarizes data                            |
| Does not aggregate duplicate combinations | Supports aggregation                                        |
| Requires unique index-column combinations | Handles repeated combinations using an aggregation function |

**Business application:**

- Compare product sales across cities.
- Analyze monthly revenue by category.
- Compare salesperson performance.
- Build reports similar to Excel PivotTables.

**Remember:** Use `pivot_table()` when you need to summarize business data using aggregation.

## **6. Melt**

**Melt** converts data from wide format into long format.

This is useful when data is stored across multiple columns but analysis requires a row-based structure.

### **Example: Wide format**

| Product | January | February | March |
| ------- | ------- | -------- | ----- |
| Laptop  | 50000   | 60000    | 70000 |
| Mobile  | 20000   | 25000    | 30000 |

Here, each month is stored in a separate column.

### **Convert wide data into long format**

```
df = pd.DataFrame({    "Product": ["Laptop", "Mobile"],    "January": [50000, 20000],    "February": [60000, 25000],    "March": [70000, 30000]})result = pd.melt(    df,    id_vars=["Product"],    var_name="Month",    value_name="Sales")print(result)
```

Output:

| Product | Month    | Sales |
| ------- | -------- | ----- |
| Laptop  | January  | 50000 |
| Mobile  | January  | 20000 |
| Laptop  | February | 60000 |
| Mobile  | February | 25000 |
| Laptop  | March    | 70000 |
| Mobile  | March    | 30000 |

### **Understanding parameters**

| Parameter    | Purpose                          |
| ------------ | -------------------------------- |
| `id_vars`    | Columns to retain                |
| `value_vars` | Columns to unpivot               |
| `var_name`   | Name for the new variable column |
| `value_name` | Name for the new values column   |

### **Melt selected columns**

```
pd.melt(    df,    id_vars=["Product"],    value_vars=["January", "February"],    var_name="Month",    value_name="Sales")
```

### **Pivot vs Melt**

**Pivot — Long to Wide**

Example: Summarize months as separate columns

**Long**

Product | Month | Sales

Laptop | Jan | 50000

Laptop | Feb | 60000

**Wide**

Product | Jan | Feb

Laptop | 50000 | 60000

**Melt — Wide to Long**

Converts separate month columns into rows

**Wide**

Product | Jan | Feb

Laptop | 50000 | 60000

**Long**

Product | Month | Sales

Laptop | Jan | 50000

Laptop | Feb | 60000

**Business application:** Convert monthly sales reports into a long format for trend analysis and visualization.

**Remember:** Pivot creates a wider structure; Melt creates a longer structure.

## **7. Apply**

The `apply()` function is used to apply a function to a Pandas Series or DataFrame.

It is useful when built-in operations are not sufficient for a custom calculation.

### **A. Apply a function to a column**

```
df = pd.DataFrame({    "Sales": [10000, 20000, 30000, 40000]})def calculate_tax(amount):    return amount * 0.18df["Tax"] = df["Sales"].apply(calculate_tax)print(df)
```

Output:

| Sales | Tax  |
| ----- | ---- |
| 10000 | 1800 |
| 20000 | 3600 |
| 30000 | 5400 |
| 40000 | 7200 |

### **B. Apply a lambda function**

A lambda function is a small anonymous function.

```
df["Discounted_Sales"] = df["Sales"].apply(    lambda x: x * 0.90)
```

This calculates sales after a 10% discount.

### **C. Apply conditions using a function**

```
def sales_category(amount):    if amount >= 30000:        return "High"    elif amount >= 15000:        return "Medium"    else:        return "Low"df["Category"] = df["Sales"].apply(sales_category)
```

### **D. Apply a function row-wise**

```
df = pd.DataFrame({    "Price": [1000, 2000, 3000],    "Quantity": [2, 3, 4]})df["Total"] = df.apply(    lambda row: row["Price"] * row["Quantity"],    axis=1)
```

`axis=1` means apply the function across each row.

**Business application:**

- Categorize customers.
- Calculate discounts.
- Create sales performance labels.
- Apply business rules to transactions.

**Remember:** Use `apply()` when you need custom logic on a Series or across DataFrame rows or columns. For simple arithmetic, prefer direct vectorized operations.

## **8. Transform**

The `transform()` function applies a calculation and returns a result aligned to the original DataFrame's index.

It is particularly useful with GroupBy when you want group-level calculations repeated for every original row.

### **Example dataset**

```
df = pd.DataFrame({    "City": ["Indore", "Indore", "Bhopal", "Bhopal"],    "Sales": [10000, 20000, 15000, 25000]})
```

### **A. Calculate average sales by city**

Using GroupBy:

```
city_avg = df.groupby("City")["Sales"].mean()print(city_avg)
```

This produces one average per city.

### **B. Repeat each city's average on every row**

```
df["City_Average"] = (    df.groupby("City")["Sales"]    .transform("mean"))print(df)
```

Output:

| City   | Sales | City_Average |
| ------ | ----- | ------------ |
| Indore | 10000 | 15000        |
| Indore | 20000 | 15000        |
| Bhopal | 15000 | 20000        |
| Bhopal | 25000 | 20000        |

### **C. Calculate sales relative to city average**

```
df["Sales_vs_City_Average"] = (    df["Sales"] - df["City_Average"])
```

### **D. Calculate group totals**

```
df["City_Total"] = (    df.groupby("City")["Sales"]    .transform("sum"))
```

### **GroupBy aggregation vs Transform**

| Aggregation                              | Transform                                    |
| ---------------------------------------- | -------------------------------------------- |
| Usually reduces each group to one result | Returns a result aligned to original rows    |
| Useful for summary reports               | Useful for row-level comparisons             |
| Example: Average sales per city          | Example: Add city average to every sales row |

**Business application:** Compare each transaction with its city's average sales or each employee's performance with their department average.

**Remember:** Use `transform()` when you need group-level calculations without losing the original row structure.

## **9. Feature Creation**

**Feature creation** means generating new columns from existing data to support better analysis.

These new columns are called features.

Feature creation is important in:

- Business reporting.
- Customer segmentation.
- Sales analysis.
- Financial analysis.
- Machine learning preparation.

### **Example dataset**

```
df = pd.DataFrame({    "Customer": ["Amit", "Neha", "Rahul", "Priya"],    "Price": [10000, 20000, 15000, 30000],    "Quantity": [2, 1, 3, 2],    "Order_Date": [        "2026-01-05",        "2026-02-10",        "2026-03-15",        "2026-03-20"    ]})
```

### **A. Create a Revenue column**

```
df["Revenue"] = df["Price"] * df["Quantity"]
```

Formula:

\\[ Revenue = Price \times Quantity \\]

### **B. Create a Discount column**

```
df["Discount"] = df["Revenue"] * 0.10
```

### **C. Calculate Final Revenue**

```
df["Final_Revenue"] = (    df["Revenue"] - df["Discount"])
```

### **D. Create a Customer Category**

```
df["Customer_Category"] = df["Final_Revenue"].apply(    lambda x: "High Value" if x >= 30000 else "Regular")
```

### **E. Create date-based features**

```
df["Order_Date"] = pd.to_datetime(df["Order_Date"])df["Order_Year"] = df["Order_Date"].dt.yeardf["Order_Month"] = df["Order_Date"].dt.month_name()df["Order_Quarter"] = df["Order_Date"].dt.quarterdf["Order_Day"] = df["Order_Date"].dt.day
```

### **F. Create a profit feature**

Suppose the company has a cost per unit.

```
df["Cost_Per_Unit"] = [7000, 15000, 10000, 22000]df["Total_Cost"] = (    df["Cost_Per_Unit"] * df["Quantity"])df["Profit"] = (    df["Revenue"] - df["Total_Cost"])
```

### **G. Create a profit margin feature**

```
df["Profit_Margin"] = (    df["Profit"] / df["Revenue"] * 100)
```

### **Common business features**

| Feature             | Calculation                |
| ------------------- | -------------------------- |
| Revenue             | Price × Quantity           |
| Discount            | Revenue × Discount Rate    |
| Final Revenue       | Revenue − Discount         |
| Profit              | Revenue − Cost             |
| Profit Margin       | Profit / Revenue × 100     |
| Order Month         | Extract month from date    |
| Customer Category   | Based on spending          |
| Average Order Value | Revenue / Number of Orders |

**Business application:** Create revenue, profit, customer categories, and monthly features to support business decisions.

**Remember:** Feature creation converts raw information into useful analytical variables. Make sure each feature has a clear business definition.

## **10. Exporting Datasets**

After data cleaning and analysis, analysts often need to save the results for reporting, sharing, or further analysis.

Pandas supports multiple export formats.

### **A. Export to CSV**

```
df.to_csv(    "final_sales_report.csv",    index=False)
```

### **B. Export to Excel**

```
df.to_excel(    "final_sales_report.xlsx",    index=False)
```

### **C. Export to JSON**

```
df.to_json(    "final_sales_report.json",    orient="records",    indent=4)
```

### **D. Export multiple DataFrames to separate Excel sheets**

```
with pd.ExcelWriter("Business_Report.xlsx") as writer:    df.to_excel(        writer,        sheet_name="Sales",        index=False    )    product_report.to_excel(        writer,        sheet_name="Products",        index=False    )    city_report.to_excel(        writer,        sheet_name="Cities",        index=False    )
```

### **E. Export only selected columns**

```
df[["Customer", "Revenue", "Profit"]].to_csv(    "profit_report.csv",    index=False)
```

### **F. Export selected rows**

```
high_value = df[df["Revenue"] > 30000]high_value.to_excel(    "high_value_sales.xlsx",    index=False)
```

### **Export format comparison**

| Format  | Function       | Common usage                 |
| ------- | -------------- | ---------------------------- |
| CSV     | `to_csv()`     | Data exchange                |
| Excel   | `to_excel()`   | Business reports             |
| JSON    | `to_json()`    | Application/API data         |
| Parquet | `to_parquet()` | Efficient analytical storage |

For Parquet, install an appropriate engine such as `pyarrow`:

```
pip install pyarrow
```

Then:

```
df.to_parquet(    "sales_data.parquet",    index=False)
```

**Business application:** Deliver cleaned data to business teams, export reports for Excel dashboards, or save datasets for future analysis.

**Remember:** Choose an export format based on who will use the data and what they need to do with it.

# **11. Complete Practical Project — E-commerce Business Analysis**

Now combine the advanced Pandas concepts in one business project.

**Scenario:** An electronics company wants to combine customer information, order details, and product information to prepare a sales performance report.

### **Step 1: Create three datasets**

```
import pandas as pdcustomers = pd.DataFrame({    "Customer_ID": [101, 102, 103, 104],    "Customer": ["Amit", "Neha", "Rahul", "Priya"],    "City": ["Indore", "Bhopal", "Pune", "Mumbai"]})orders = pd.DataFrame({    "Order_ID": [501, 502, 503, 504, 505],    "Customer_ID": [101, 102, 101, 103, 104],    "Product_ID": [1, 2, 3, 1, 2],    "Quantity": [1, 2, 1, 2, 1],    "Order_Date": [        "2026-01-05",        "2026-01-10",        "2026-02-15",        "2026-02-20",        "2026-03-05"    ]})products = pd.DataFrame({    "Product_ID": [1, 2, 3],    "Product": ["Laptop", "Mobile", "Tablet"],    "Price": [55000, 25000, 18000],    "Cost": [42000, 18000, 12000]
```

### **Step 2: Merge customer and order datasets**

```
sales = pd.merge(    orders,    customers,    on="Customer_ID",    how="left")
```

### **Step 3: Merge product information**

```
sales = pd.merge(    sales,    products,    on="Product_ID",    how="left")
```

Now the dataset contains customer, order, and product information.

### **Step 4: Create analytical features**

```
sales["Revenue"] = (    sales["Price"] * sales["Quantity"])sales["Total_Cost"] = (    sales["Cost"] * sales["Quantity"])sales["Profit"] = (    sales["Revenue"] - sales["Total_Cost"])sales["Profit_Margin"] = (    sales["Profit"] / sales["Revenue"] * 100)
```

### **Step 5: Extract date features**

```
sales["Order_Date"] = pd.to_datetime(    sales["Order_Date"])sales["Month"] = sales["Order_Date"].dt.month_name()sales["Quarter"] = sales["Order_Date"].dt.quarter
```

### **Step 6: Create a product performance report**

```
product_report = sales.groupby("Product").agg(    Total_Revenue=("Revenue", "sum"),    Total_Profit=("Profit", "sum"),    Units_Sold=("Quantity", "sum"),    Average_Revenue=("Revenue", "mean")).reset_index()print(product_report)
```

### **Step 7: Create a city performance report**

```
city_report = sales.groupby("City").agg(    Total_Revenue=("Revenue", "sum"),    Total_Profit=("Profit", "sum"),    Total_Orders=("Order_ID", "count")).reset_index()print(city_report)
```

### **Step 8: Create a monthly sales pivot table**

```
monthly_report = pd.pivot_table(    sales,    values="Revenue",    index="Product",    columns="Month",    aggfunc="sum",    fill_value=0)print(monthly_report)
```

### **Step 9: Create a customer-level performance report**

```
customer_report = sales.groupby(    ["Customer_ID", "Customer", "City"]).agg(    Total_Revenue=("Revenue", "sum"),    Total_Orders=("Order_ID", "count"),    Total_Quantity=("Quantity", "sum")).reset_index()
```

### **Step 10: Compare each order with its product's average revenue**

```
sales["Product_Average_Revenue"] = (    sales.groupby("Product")["Revenue"]    .transform("mean"))sales["Revenue_vs_Product_Average"] = (    sales["Revenue"] - sales["Product_Average_Revenue"])
```

### **Step 11: Export all reports to Excel**

```
with pd.ExcelWriter("Electronics_Business_Report.xlsx") as writer:    sales.to_excel(        writer,        sheet_name="Complete_Sales",        index=False    )    product_report.to_excel(        writer,        sheet_name="Product_Report",        index=False    )    city_report.to_excel(        writer,        sheet_name="City_Report",        index=False    )    customer_report.to_excel(        writer,        sheet_name="Customer_Report",        index=False    )    monthly_report.to_excel(        writer,        sheet_name="Monthly_Pivot"    )
```

## **Project Deliverables**

- Complete sales dataset with customer and product details.
- Revenue, cost, profit, and profit margin calculations.
- Product performance report.
- City performance report.
- Customer performance report.
- Monthly sales pivot table.
- Multi-sheet Excel business report.

**Business insights you can investigate:**

- Which product generates the highest revenue?
- Which city generates the highest profit?
- Which customers contribute the most revenue?
- How does product performance change month to month?
- Which orders perform above or below their product average?

## **12. Complete Business Analysis Workflow**

A Data Analyst typically follows a structured process to turn raw data into business insights.

## **End-to-End Pandas Workflow**

1. **Data Collection**

   Import CSV, Excel, JSON, or database datasets.
2. **Dataset Inspection**

   Use `head()`, `info()`, `describe()`, `shape`, and `dtypes`.
3. **Data Cleaning**

   Handle missing values, duplicates, inconsistent text, and incorrect data types.
4. **Data Integration**

   Combine related datasets using `merge()`, `join()`, and `concat()`.
5. **Data Transformation**

   Use `pivot()`, `melt()`, `apply()`, and `transform()`.
6. **Feature Creation**

   Calculate revenue, profit, margins, categories, and date-based features.
7. **Business Analysis**

   Use filtering, GroupBy, aggregation, and pivot tables.
8. **Report Generation**

   Export cleaned datasets and analytical reports.
9. **Business Insights**

   Communicate findings and support business decisions.

## **13. Important Advanced Pandas Commands — Quick Revision**

| Topic            | Function           | Purpose                                   |
| ---------------- | ------------------ | ----------------------------------------- |
| Merge            | `pd.merge()`       | Combine using common columns              |
| Join             | `df.join()`        | Combine using indexes                     |
| Concat           | `pd.concat()`      | Stack DataFrames                          |
| Pivot            | `df.pivot()`       | Restructure data                          |
| Pivot Table      | `pd.pivot_table()` | Summarize data                            |
| Melt             | `pd.melt()`        | Wide to long                              |
| Apply            | `df.apply()`       | Apply custom functions                    |
| Transform        | `df.transform()`   | Transform data while preserving alignment |
| GroupBy          | `df.groupby()`     | Group records                             |
| Aggregate        | `df.agg()`         | Calculate summaries                       |
| Feature Creation | `df["New"] = ...`  | Create new columns                        |
| CSV Export       | `df.to_csv()`      | Export CSV                                |
| Excel Export     | `df.to_excel()`    | Export Excel                              |
| JSON Export      | `df.to_json()`     | Export JSON                               |

## **14. Day 25 Practice Exercises**

Use these datasets to practice.

```
import pandas as pdcustomers = pd.DataFrame({    "Customer_ID": [1, 2, 3, 4],    "Customer": ["Amit", "Neha", "Rahul", "Priya"],    "City": ["Indore", "Bhopal", "Pune", "Mumbai"]})orders = pd.DataFrame({    "Order_ID": [101, 102, 103, 104, 105],    "Customer_ID": [1, 2, 1, 3, 4],    "Product": ["Laptop", "Mobile", "Tablet", "Laptop", "Mobile"],    "Quantity": [1, 2, 1, 2, 1],    "Price": [55000, 25000, 18000, 55000, 25000]})
```

**Day 25 Practice Checklist**

0/12 completed

Merge customers and orders using Customer_ID.

Perform an inner merge and a left merge. Compare the results.

Set Customer_ID as the index and perform an index-based join.

Create a second monthly sales DataFrame and concatenate it with the first.

Create a pivot table showing product sales by city.

Convert a wide monthly dataset into long format using melt().

Use apply() to classify orders as High Value or Regular.

Use transform() to calculate average sales for each product and add it to every order.

Create Revenue, Profit, and Profit_Margin columns.

Extract month and quarter from an order date column.

Create a customer performance report using GroupBy and aggregation.

Export the final dataset and reports into separate sheets of an Excel workbook.

Reset checklist

## **15. Interview Questions — Advanced Pandas**

**1. What is the difference between merge and join?**

Merge commonly combines DataFrames using common columns, while join is commonly used for index-based combinations.

**2. What is the difference between merge and concat?**

- Merge matches records using keys.
- Concat stacks DataFrames along rows or columns.

**3. What are the four types of merge?**

Inner, left, right, and outer.

**4. What is a pivot table?**

A pivot table summarizes data by organizing categories into rows and columns and applying calculations.

**5. What is the difference between pivot and pivot_table?**

`pivot()` reshapes data without aggregation, while `pivot_table()` can aggregate repeated combinations.

**6. What is melt?**

Melt converts wide-format data into long-format data.

**7. What is apply()?**

It applies a function to a Series or DataFrame.

**8. What is transform()?**

It performs a transformation and returns results aligned with the original DataFrame's index.

**9. What is feature creation?**

Creating new analytical columns using existing data.

**10. What is the purpose of reset_index()?**

It converts index labels into regular columns and creates a new default index.

**11. How do you export a DataFrame to Excel?**

```
df.to_excel("report.xlsx", index=False)
```

**12. Why do data analysts use Pandas?**

To import, clean, transform, combine, analyze, summarize, and export structured data efficiently.

## **16. Key Takeaways**

By the end of Day 25, you should understand:

- How to combine datasets using merge and join.
- How to stack datasets using concat.
- How to summarize data using pivot tables.
- How to restructure datasets using melt.
- How to apply custom business calculations.
- How to perform group-based transformations.
- How to create useful analytical features.
- How to export datasets into CSV, Excel, and JSON.
- How to complete an end-to-end business analysis workflow.

## **Day 25 Learning Outcome**

You should now be able to combine multiple business datasets, restructure information, create analytical features, generate summary reports, and export results using Pandas.

## **Phase 6 Completed**

Days 22–25

- Day 22 — NumPy
- Day 23 — Pandas Fundamentals
- Day 24 — Pandas Data Manipulation
- Day 25 — Advanced Pandas

## **17. Recommended Next Phase**

**PHASE 7 — DATA VISUALIZATION (Days 26–28)**

Suggested learning sequence:

- **Day 26 — Matplotlib:** Introduction, figures, axes, line charts, bar charts, histograms, scatter plots, labels, titles, legends.
- **Day 27 — Seaborn:** Statistical visualization, count plots, box plots, violin plots, heatmaps, pair plots, distribution plots.
- **Day 28 — Business Data Visualization:** Choosing the right chart, KPI visualization, sales dashboards, storytelling with data, and practical business reporting.

**Your learning progression so far:**

`Excel → Statistics → SQL → Python → NumPy → Pandas → Advanced Pandas → Data Visualization`

The key goal is to move from simply processing datasets to communicating meaningful business insights through clear, accurate visualizations.
