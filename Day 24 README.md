# **Day 24 — Pandas Data Manipulation**

Day 24 Learning Notes

## **1. Introduction to Data Manipulation**

**Data manipulation** is the process of selecting, filtering, sorting, cleaning, transforming, and summarizing data to make it useful for analysis.

In real-world Data Analytics, raw datasets are rarely ready for analysis. They may contain:

- Missing values.
- Duplicate records.
- Incorrect data types.
- Inconsistent text formats.
- Unnecessary columns.
- Incorrect dates.
- Unstructured or inconsistent information.

Pandas provides functions to handle these problems efficiently.

### **Example: Business scenario**

Suppose an electronics company has 10,000 sales transactions and wants to:

1. Find sales from Indore.
2. Identify transactions above ₹20,000.
3. Remove duplicate records.
4. Handle missing customer information.
5. Convert order dates into proper date format.
6. Calculate total sales by product.
7. Identify the best-performing city.

These tasks are examples of Pandas data manipulation.

### **Import Pandas**

```
import pandas as pddf = pd.read_csv("sales.csv")
```

## **2. Selecting Data**

**Selecting** means extracting specific rows, columns, or values from a DataFrame.

Pandas provides several methods for selecting data.

### **A. Selecting a single column**

```
df["Product"]
```

Returns a Series.

### **B. Selecting multiple columns**

```
df[["Product", "Sales", "City"]]
```

Returns a DataFrame.

### **C. Selecting rows using&#x20;**`iloc`

`iloc` selects rows and columns based on integer positions.

Syntax:

```
df.iloc[row_position, column_position]
```

Example:

```
# First rowdf.iloc[0]# First three rowsdf.iloc[0:3]# First row and second columndf.iloc[0, 1]
```

### **D. Selecting rows using&#x20;**`loc`

`loc` selects rows and columns using labels.

Syntax:

```
df.loc[row_label, column_label]
```

Example:

```
# Select row with index 0df.loc[0]# Select specific columnsdf.loc[:, ["Product", "Sales"]]# Select rows 0 to 2df.loc[0:2]
```

**Important difference:**

| `loc`                                       | `iloc`                                            |
| ------------------------------------------- | ------------------------------------------------- |
| Label-based selection                       | Position-based selection                          |
| Uses row/column labels                      | Uses integer positions                            |
| Label-based slices include the ending label | Position-based slices exclude the ending position |

### **Business application**

An analyst can select only the customer name, product, and sales columns from a large dataset to prepare a sales report.

**Remember:** Use `loc` for labels and `iloc` for positions.

## **3. Filtering Data**

**Filtering** means extracting records that satisfy one or more conditions.

It is one of the most frequently used operations in Data Analytics.

### **A. Filter using a single condition**

Find sales greater than ₹20,000.

```
high_sales = df[df["Sales"] > 20000]print(high_sales)
```

### **B. Filter using equality**

Find sales from Indore.

```
indore_sales = df[df["City"] == "Indore"]
```

### **C. Filter using multiple conditions**

Find sales greater than ₹20,000 in Indore.

```
result = df[    (df["Sales"] > 20000) &    (df["City"] == "Indore")]print(result)
```

### **D. Using OR condition**

Find sales from either Indore or Bhopal.

```
result = df[    (df["City"] == "Indore") |    (df["City"] == "Bhopal")]
```

### **E. Using NOT condition**

Exclude sales from Indore.

```
result = df[df["City"] != "Indore"]
```

### **F. Using&#x20;**`isin()`

Find records from selected cities.

```
result = df[    df["City"].isin(["Indore", "Bhopal", "Pune"])]
```

### **G. Using&#x20;**`between()`

Find transactions between ₹10,000 and ₹50,000, inclusive.

```
result = df[    df["Sales"].between(10000, 50000)]
```

### **Common filtering operators**

| Operator | Meaning               |
| -------- | --------------------- |
| `==`     | Equal to              |
| `!=`     | Not equal to          |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |
| `&`      | AND                   |
| `\\|`    | OR                    |
| `~`      | NOT                   |

**Important:** Put each condition in parentheses when combining conditions with `&` or `|`.

### **Business application**

- Find high-value customers.
- Identify low-performing products.
- Filter transactions by city.
- Find orders within a specific price range.

**Remember:** Filtering helps answer specific business questions from large datasets.

## **4. Sorting Data**

**Sorting** means arranging records in ascending or descending order based on one or more columns.

Pandas provides the `sort_values()` function.

### **A. Sort by one column — Ascending**

```
df.sort_values(by="Sales")
```

This arranges sales from lowest to highest.

### **B. Sort by one column — Descending**

```
df.sort_values(    by="Sales",    ascending=False)
```

This arranges sales from highest to lowest.

### **C. Sort by multiple columns**

```
df.sort_values(    by=["City", "Sales"],    ascending=[True, False])
```

This sorts:

- City alphabetically.
- Sales from highest to lowest within each city.

### **D. Save the sorted result**

```
sorted_df = df.sort_values(    by="Sales",    ascending=False)
```

### **E. Sort by index**

```
df.sort_index()
```

**Business application:** Identify the highest-revenue transactions, top-selling products, and best-performing salespeople.

**Remember:**

- `ascending=True` → Lowest to highest.
- `ascending=False` → Highest to lowest.

## **5. Handling Missing Values**

Missing values are records where information is unavailable or not recorded.

For example:

| Customer | Product | Sales | City   |
| -------- | ------- | ----- | ------ |
| Amit     | Laptop  | 55000 | Indore |
| Neha     | Mobile  | 25000 | Bhopal |
| Rahul    | Tablet  | NaN   | Pune   |
| Priya    | Monitor | 12000 | NaN    |

`NaN` means Not a Number and is commonly used by Pandas to represent missing numerical or other unavailable values.

Missing data can affect calculations and business decisions.

### **A. Identify missing values**

```
df.isnull()
```

Returns `True` where values are missing.

### **B. Count missing values in each column**

```
df.isnull().sum()
```

Example output:

```
Customer    0
Product     0
Sales       1
City        1
dtype: int64
```

### **C. Find rows containing missing values**

```
df[df.isnull().any(axis=1)]
```

### **D. Remove rows with missing values**

```
df.dropna()
```

This removes rows containing at least one missing value.

### **E. Remove columns containing missing values**

```
df.dropna(axis=1)
```

### **F. Fill missing values with a specific value**

```
df["Sales"] = df["Sales"].fillna(0)
```

This replaces missing sales values with zero.

Business caution

Do not automatically replace missing sales with zero. A missing value may mean that the transaction amount is unknown, not that no sale occurred.

### **G. Fill missing values with the mean**

```
df["Sales"] = df["Sales"].fillna(    df["Sales"].mean())
```

### **H. Fill missing values with the median**

```
df["Sales"] = df["Sales"].fillna(    df["Sales"].median())
```

Median can be more appropriate when the data contains extreme values.

### **I. Fill missing categorical values**

```
df["City"] = df["City"].fillna("Unknown")
```

### **J. Forward fill and backward fill**

Forward fill uses the previous available value.

```
df["Sales"] = df["Sales"].ffill()
```

Backward fill uses the next available value.

```
df["Sales"] = df["Sales"].bfill()
```

Use these only when the order and business meaning of the data justify carrying values forward or backward.

### **Missing value functions — Quick revision**

| Function         | Purpose                     |
| ---------------- | --------------------------- |
| `isnull()`       | Identify missing values     |
| `notnull()`      | Identify non-missing values |
| `isnull().sum()` | Count missing values        |
| `dropna()`       | Remove missing records      |
| `fillna()`       | Replace missing values      |
| `ffill()`        | Forward fill                |
| `bfill()`        | Backward fill               |

**Business application:** Clean incomplete customer records, sales transactions, and product information before analysis.

**Remember:** Always investigate why data is missing before deciding how to handle it.

## **6. Removing Duplicates**

A duplicate record is a repeated row or repeated business entry.

Example:

| Order_ID | Customer | Sales |
| -------- | -------- | ----- |
| 101      | Amit     | 5000  |
| 102      | Neha     | 7000  |
| 103      | Rahul    | 4000  |
| 102      | Neha     | 7000  |

Order 102 appears twice.

Duplicates can cause incorrect sales totals and customer counts.

### **A. Identify duplicate rows**

```
df.duplicated()
```

Returns `True` for duplicate rows after the first occurrence.

### **B. Count duplicates**

```
df.duplicated().sum()
```

### **C. Remove duplicate rows**

```
df.drop_duplicates()
```

### **D. Remove duplicates using a specific column**

```
df.drop_duplicates(    subset=["Order_ID"])
```

This keeps the first occurrence of each Order_ID.

### **E. Keep the last occurrence**

```
df.drop_duplicates(    subset=["Order_ID"],    keep="last")
```

### **F. Remove all occurrences of duplicated entries**

```
df.drop_duplicates(    subset=["Order_ID"],    keep=False)
```

### **G. Update the original DataFrame**

```
df.drop_duplicates(inplace=True)
```

**Business application:** Prevent duplicate orders from inflating revenue reports or duplicate customers from distorting customer counts.

**Remember:** Check the business key, such as Order_ID, before removing duplicates. Two similar-looking transactions may be legitimate separate purchases.

## **7. Type Conversion**

Type conversion means changing a column from one data type to another.

For example:

- Text to number.
- Number to string.
- Text to date.
- Integer to decimal.

Correct data types are necessary for accurate calculations and analysis.

### **A. Check existing data types**

```
print(df.dtypes)
```

### **B. Convert a column to integer**

```
df["Quantity"] = df["Quantity"].astype(int)
```

Only use this if all values are valid integers and there are no missing values.

### **C. Convert a column to float**

```
df["Sales"] = df["Sales"].astype(float)
```

### **D. Convert a column to string**

```
df["Customer"] = df["Customer"].astype(str)
```

### **E. Convert text to numeric**

```
df["Sales"] = pd.to_numeric(    df["Sales"],    errors="coerce")
```

`errors="coerce"` converts invalid values into `NaN` instead of raising an error.

### **F. Convert a column to category**

```
df["City"] = df["City"].astype("category")
```

This can be useful for repeated categorical values.

### **Business application**

Suppose a sales amount is imported as text:

```
"5000"
"7000"
"9000"
```

You must convert it into a numerical type before calculating the total.

**Remember:** Always check the data type after conversion.

```
print(df.dtypes)
```

## **8. String Operations**

String operations help clean and manipulate text-based columns.

Pandas provides the `.str` accessor for working with text values.

Example dataset:

```
data = {    "Customer": [" amit ", "NEHA", "rahul ", " PRIYA "],    "City": ["indore", "BHOPAL", "Pune", "mumbai"]}df = pd.DataFrame(data)
```

### **A. Convert text to uppercase**

```
df["Customer"] = df["Customer"].str.upper()
```

Output examples:

```
AMIT
NEHA
RAHUL
PRIYA
```

### **B. Convert text to lowercase**

```
df["City"] = df["City"].str.lower()
```

### **C. Convert first character to uppercase**

```
df["City"] = df["City"].str.title()
```

### **D. Remove leading and trailing spaces**

```
df["Customer"] = df["Customer"].str.strip()
```

This removes unnecessary spaces from both ends.

### **E. Replace text**

```
df["City"] = df["City"].str.replace(    "indore",    "Indore",    regex=False)
```

### **F. Find text containing a specific word**

```
result = df[    df["Customer"].str.contains(        "Amit",        case=False,        na=False    )]
```

### **G. Find the length of text**

```
df["Customer_Length"] = df["Customer"].str.len()
```

### **H. Check whether text starts with a value**

```
df[    df["Customer"].str.startswith("A", na=False)]
```

### **Common string functions**

| Function            | Purpose                   |
| ------------------- | ------------------------- |
| `.str.upper()`      | Convert to uppercase      |
| `.str.lower()`      | Convert to lowercase      |
| `.str.title()`      | Title case                |
| `.str.strip()`      | Remove surrounding spaces |
| `.str.replace()`    | Replace text              |
| `.str.contains()`   | Search for text           |
| `.str.len()`        | Count characters          |
| `.str.startswith()` | Check starting characters |
| `.str.endswith()`   | Check ending characters   |

**Business application:** Standardize customer names, city names, product categories, and email addresses before reporting.

**Remember:** Use `.str` for string operations on Pandas columns.

## **9. Date and Time Operations**

Date and time data is important for analyzing business trends.

Examples:

- Daily sales.
- Monthly revenue.
- Quarterly performance.
- Customer purchase frequency.
- Delivery timelines.

Pandas provides `pd.to_datetime()` and the `.dt` accessor for date/time operations.

### **A. Convert text to datetime**

```
df["Order_Date"] = pd.to_datetime(    df["Order_Date"])
```

### **B. Extract year**

```
df["Year"] = df["Order_Date"].dt.year
```

### **C. Extract month**

```
df["Month"] = df["Order_Date"].dt.month
```

### **D. Extract month name**

```
df["Month_Name"] = df["Order_Date"].dt.month_name()
```

### **E. Extract day**

```
df["Day"] = df["Order_Date"].dt.day
```

### **F. Extract weekday**

```
df["Weekday"] = df["Order_Date"].dt.day_name()
```

### **G. Extract quarter**

```
df["Quarter"] = df["Order_Date"].dt.quarter
```

### **H. Filter records by date**

Find orders after 1 January 2026.

```
result = df[    df["Order_Date"] > "2026-01-01"]
```

### **I. Calculate date differences**

Suppose you have Order_Date and Delivery_Date:

```
df["Delivery_Days"] = (    df["Delivery_Date"] - df["Order_Date"]).dt.days
```

### **J. Format dates for display**

```
df["Order_Date_Formatted"] = (    df["Order_Date"].dt.strftime("%d-%m-%Y"))
```

Note: `strftime()` creates formatted text, not a datetime value.

### **Common date functions**

| Function           | Purpose                    |
| ------------------ | -------------------------- |
| `pd.to_datetime()` | Convert to datetime        |
| `.dt.year`         | Extract year               |
| `.dt.month`        | Extract month number       |
| `.dt.month_name()` | Extract month name         |
| `.dt.day`          | Extract day                |
| `.dt.day_name()`   | Extract weekday            |
| `.dt.quarter`      | Extract quarter            |
| `.dt.days`         | Extract difference in days |
| `.dt.strftime()`   | Format date as text        |

**Business application:** Analyze monthly revenue, compare quarterly performance, and calculate average delivery time.

**Remember:** Convert date columns into datetime format before using `.dt` operations.

## **10. GroupBy**

**GroupBy** is used to divide a dataset into groups based on one or more columns and perform calculations on each group.

It follows three basic steps:

1. Split the data into groups.
2. Apply a calculation.
3. Combine the results.

This is commonly called the **Split–Apply–Combine** process.

### **Example dataset**

```
import pandas as pddata = {    "Product": ["Laptop", "Mobile", "Laptop", "Mobile", "Tablet", "Tablet"],    "City": ["Indore", "Bhopal", "Indore", "Mumbai", "Pune", "Bhopal"],    "Sales": [55000, 25000, 60000, 30000, 18000, 20000],    "Quantity": [1, 2, 1, 2, 1, 2]}df = pd.DataFrame(data)
```

### **A. Group sales by product**

```
product_sales = df.groupby("Product")["Sales"].sum()print(product_sales)
```

This calculates total sales for each product.

### **B. Group sales by city**

```
city_sales = df.groupby("City")["Sales"].sum()print(city_sales)
```

### **C. Group by multiple columns**

```
result = df.groupby(    ["City", "Product"])["Sales"].sum()print(result)
```

This calculates product sales within each city.

### **D. Group by and reset index**

```
result = (    df.groupby("Product")["Sales"]    .sum()    .reset_index())print(result)
```

`reset_index()` converts grouped index labels back into regular columns.

### **E. Count records in each group**

```
df.groupby("Product")["Sales"].count()
```

### **F. Calculate average sales by product**

```
df.groupby("Product")["Sales"].mean()
```

### **Business application**

A company can use GroupBy to calculate:

- Total sales by product.
- Revenue by city.
- Orders by customer.
- Quantity sold by category.
- Sales by salesperson.

**Remember:** GroupBy is essential for summarizing business data by categories.

## **11. Aggregation**

**Aggregation** means summarizing multiple records into one or more calculated values.

Common aggregation functions include:

- Sum.
- Count.
- Average.
- Minimum.
- Maximum.
- Median.
- Standard deviation.

Pandas provides the `.agg()` method for applying one or multiple aggregation functions.

### **A. Single aggregation**

```
df["Sales"].agg("sum")
```

### **B. Multiple aggregations on one column**

```
df["Sales"].agg([    "sum",    "mean",    "min",    "max",    "count"])
```

### **C. Multiple aggregations using GroupBy**

```
result = df.groupby("Product")["Sales"].agg(    ["sum", "mean", "min", "max", "count"])print(result)
```

### **D. Aggregate different columns separately**

```
result = df.groupby("Product").agg(    Total_Sales=("Sales", "sum"),    Average_Sales=("Sales", "mean"),    Total_Quantity=("Quantity", "sum"),    Maximum_Sales=("Sales", "max"))print(result)
```

This produces a structured summary table.

### **E. GroupBy with multiple aggregations**

```
result = df.groupby("City").agg({    "Sales": ["sum", "mean", "max"],    "Quantity": ["sum", "mean"]})print(result)
```

### **GroupBy vs Aggregation**

| GroupBy                         | Aggregation                    |
| ------------------------------- | ------------------------------ |
| Divides data into groups        | Calculates summary values      |
| Defines categories              | Applies calculations           |
| Example: Group by City          | Example: Calculate total sales |
| Can be used without aggregation | Often applied after grouping   |

### **Real-world business example**

Suppose a sales manager wants this report:

| Product | Total Sales | Average Sales | Total Quantity |
| ------- | ----------- | ------------- | -------------- |
| Laptop  | 115,000     | 57,500        | 2              |
| Mobile  | 55,000      | 27,500        | 4              |
| Tablet  | 38,000      | 19,000        | 3              |

This report can be generated using GroupBy and aggregation.

**Remember:** GroupBy decides how data is divided, and aggregation decides what calculations are performed.

## **12. Complete Practical Project — E-commerce Sales Data Manipulation**

Now combine all Day 24 topics in one practical business example.

### **Step 1: Create a sample dataset**

```
import pandas as pddata = {    "Order_ID": [101, 102, 103, 104, 105, 105, 107],    "Customer": [" Amit ", "NEHA", "Rahul", "Priya", "Rohit", "Rohit", "Anjali"],    "Product": ["Laptop", "Mobile", "Tablet", "Laptop", "Monitor", "Monitor", "Mobile"],    "Sales": [55000, 25000, None, 60000, 12000, 12000, 30000],    "Quantity": [1, 2, 1, 1, 3, 3, 2],    "City": ["Indore", "Bhopal", "Pune", "Indore", None, None, "Mumbai"],    "Order_Date": [        "2026-01-05",        "2026-01-10",        "2026-02-15",        "2026-02-20",        "2026-03-05",        "2026-03-05",        "2026-03-12"    ]}df = pd.DataFrame(data)print(df)
```

### **Step 2: Inspect the dataset**

```
print(df.head())print(df.shape)print(df.info())print(df.isnull().sum())
```

### **Step 3: Clean customer names**

```
df["Customer"] = (    df["Customer"]    .str.strip()    .str.title())
```

### **Step 4: Handle missing sales**

For this example, let's remove rows where sales are unknown rather than assume that missing sales mean zero.

```
df = df.dropna(subset=["Sales"])
```

### **Step 5: Handle missing cities**

```
df["City"] = df["City"].fillna("Unknown")
```

### **Step 6: Remove duplicate orders**

```
df = df.drop_duplicates(    subset=["Order_ID"])
```

This assumes Order_ID uniquely identifies an order and that the first occurrence is the correct record. In a real project, investigate conflicting duplicates before choosing which record to retain.

### **Step 7: Convert data types**

```
df["Sales"] = pd.to_numeric(df["Sales"])df["Order_Date"] = pd.to_datetime(    df["Order_Date"])
```

### **Step 8: Create a new calculated column**

```
df["Total_Revenue"] = (    df["Sales"] * df["Quantity"])
```

This example treats Sales as a per-unit price. If Sales already represents the transaction total, do not multiply it by Quantity again.

### **Step 9: Extract date information**

```
df["Month"] = df["Order_Date"].dt.month_name()df["Year"] = df["Order_Date"].dt.year
```

### **Step 10: Filter high-value records**

```
high_value_orders = df[    df["Total_Revenue"] > 50000]print(high_value_orders)
```

### **Step 11: Sort by revenue**

```
df = df.sort_values(    by="Total_Revenue",    ascending=False)
```

### **Step 12: Group sales by product**

```
product_report = df.groupby("Product").agg(    Total_Revenue=("Total_Revenue", "sum"),    Total_Quantity=("Quantity", "sum"),    Average_Revenue=("Total_Revenue", "mean")).reset_index()print(product_report)
```

### **Step 13: Group sales by city**

```
city_report = df.groupby("City").agg(    Total_Revenue=("Total_Revenue", "sum"),    Total_Orders=("Order_ID", "count")).reset_index()print(city_report)
```

### **Step 14: Export cleaned data**

```
df.to_csv(    "cleaned_sales_data.csv",    index=False)product_report.to_excel(    "product_sales_report.xlsx",    index=False)
```

## **Project Outcome**

After completing this exercise, you have:

- Cleaned customer names.
- Handled missing values.
- Removed duplicate orders.
- Converted data types.
- Extracted date information.
- Created calculated columns.
- Filtered and sorted records.
- Generated product and city reports.
- Exported cleaned data and summary reports.

This is a practical example of a data analyst's daily Pandas workflow.

## **13. Important Pandas Commands — Quick Revision**

| Topic                   | Command                   |
| ----------------------- | ------------------------- |
| Select column           | `df["Sales"]`             |
| Select multiple columns | `df[["Sales", "City"]]`   |
| Select by label         | `df.loc[]`                |
| Select by position      | `df.iloc[]`               |
| Filter                  | `df[df["Sales"] > 20000]` |
| Sort                    | `df.sort_values()`        |
| Check missing values    | `df.isnull().sum()`       |
| Remove missing rows     | `df.dropna()`             |
| Fill missing values     | `df.fillna()`             |
| Find duplicates         | `df.duplicated()`         |
| Remove duplicates       | `df.drop_duplicates()`    |
| Convert data type       | `df.astype()`             |
| Convert to numeric      | `pd.to_numeric()`         |
| Convert to datetime     | `pd.to_datetime()`        |
| Uppercase text          | `.str.upper()`            |
| Remove spaces           | `.str.strip()`            |
| Extract month           | `.dt.month`               |
| Group data              | `df.groupby()`            |
| Aggregate               | `.agg()`                  |
| Reset index             | `.reset_index()`          |

## **14. Day 24 Practice Exercises**

Use this dataset to practice the concepts.

```
import pandas as pddata = {    "Order_ID": [201, 202, 203, 204, 205, 206, 206],    "Customer": ["Amit", "Neha", "Rahul", "Priya", "Rohit", "Anjali", "Anjali"],    "Product": ["Laptop", "Mobile", "Tablet", "Laptop", "Mobile", "Monitor", "Monitor"],    "Sales": [55000, 25000, 18000, 60000, None, 12000, 12000],    "Quantity": [1, 2, 1, 1, 2, 3, 3],    "City": ["Indore", "Bhopal", "Pune", "Indore", None, "Mumbai", "Mumbai"],    "Order_Date": ["2026-01-05", "2026-01-10", "2026-02-15", "2026-02-20", "2026-03-05", "2026-03-12", "2026-03-12"]}df = pd.DataFrame(data)
```

**Day 24 Practice Checklist**

0/15 completed

Select only Customer, Product, and Sales columns.

Find all transactions where Sales are greater than ₹20,000.

Filter records from Indore using loc or a condition.

Sort sales in descending order.

Count missing values in each column.

Fill missing City values with 'Unknown'.

Remove duplicate Order_ID records after checking the duplicate entries.

Convert Sales to a numeric data type.

Convert Customer names to uppercase and remove extra spaces.

Convert Order_Date into datetime format.

Extract Year and Month from Order_Date.

Group the dataset by Product and calculate total Sales.

Calculate total Quantity and average Sales by City.

Create a revenue column using Sales multiplied by Quantity, where Sales is a unit price.

Export the cleaned dataset to a CSV file.

Reset checklist

## **15. Interview Questions — Pandas Data Manipulation**

**1. What is data manipulation?**

The process of selecting, filtering, sorting, cleaning, and transforming data for analysis.

**2. What is the difference between&#x20;**`loc`**&#x20;and&#x20;**`iloc`**?**

`loc` uses labels, while `iloc` uses integer positions.

**3. How do you filter records in Pandas?**

```
df[df["Sales"] > 20000]
```

**4. How do you sort data in descending order?**

```
df.sort_values("Sales", ascending=False)
```

**5. How do you identify missing values?**

```
df.isnull().sum()
```

**6. What is the difference between&#x20;**`dropna()`**&#x20;and&#x20;**`fillna()`**?**

- `dropna()` removes missing records.
- `fillna()` replaces missing values.

**7. How do you remove duplicates?**

```
df.drop_duplicates()
```

**8. What is&#x20;**`astype()`**&#x20;used for?**

It converts a column into a specified data type.

**9. What is the&#x20;**`.str`**&#x20;accessor?**

It provides string operations for text columns.

**10. What is&#x20;**`pd.to_datetime()`**&#x20;used for?**

It converts values into date/time format.

**11. What is GroupBy?**

It divides data into groups to perform calculations on each group.

**12. What is aggregation?**

It summarizes data using calculations such as sum, average, count, minimum, and maximum.

**13. What is the difference between&#x20;**`sum()`**&#x20;and&#x20;**`count()`**?**

- `sum()` calculates the total of values.
- `count()` counts non-missing values.

**14. What is&#x20;**`reset_index()`**&#x20;used for?**

It converts index labels into regular columns and creates a default index.

## **16. Key Takeaways**

By the end of Day 24, you should be able to:

- Select specific rows and columns.
- Filter records using conditions.
- Sort data in ascending and descending order.
- Identify and handle missing values.
- Find and remove duplicate records.
- Convert columns into correct data types.
- Clean and standardize text.
- Extract useful information from date/time columns.
- Group datasets using `groupby()`.
- Summarize data using aggregation functions.
- Export cleaned datasets and reports.

## **Day 24 Learning Outcome**

You should now be able to take a raw business dataset and transform it into clean, structured, analysis-ready data using Pandas.

**Next: Day 25 — Pandas Advanced Analysis**

Suggested topics:

- Apply and map functions
- Pivot tables
- Crosstab
- Merge and join
- Concatenation
- Transformations
- Advanced GroupBy
- Exporting analytical reports

**Complete Data Analytics workflow:**

`Import Data → Inspect Data → Clean Data → Manipulate Data → Group Data → Aggregate Data → Generate Business Insights`
