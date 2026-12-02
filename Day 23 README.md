# **PHASE 6 — NUMPY + PANDAS (Days 22–25)**

# **Day 23 — Pandas Fundamentals**

Day 23 Learning Notes

## **1. Introduction to Pandas**

**Pandas** is a Python library used for data manipulation, data cleaning, and data analysis.

It helps data analysts work with structured datasets in a table format, similar to Excel spreadsheets or SQL tables.

Pandas is commonly used to:

- Read data from CSV, Excel, and JSON files.
- Create and manage datasets.
- Inspect and understand raw data.
- Select rows and columns.
- Identify missing values.
- Clean and transform data.
- Prepare datasets for analysis and visualization.

### **Why is Pandas important for Data Analysts?**

Imagine an e-commerce company has 50,000 sales records.

The company wants to understand:

- Total sales revenue.
- Best-selling products.
- Top-performing cities.
- Customer purchase patterns.
- Monthly sales performance.

Pandas allows analysts to load, inspect, manipulate, and analyze this data efficiently.

### **Installing Pandas**

```
pip install pandas
```

For Excel file support, install `openpyxl` as well:

```
pip install openpyxl
```

### **Importing Pandas**

```
import pandas as pd
```

`pd` is the standard alias for Pandas.

**Remember:** Pandas is one of the most important Python libraries for practical Data Analytics.

## **2. Series**

A **Series** is a one-dimensional labeled data structure in Pandas.

It stores a collection of values with an index for each value.

You can think of a Series as a single column in an Excel spreadsheet.

### **Creating a Series**

```
import pandas as pdsales = pd.Series([10000, 20000, 30000, 40000])print(sales)
```

Output:

```
0    10000
1    20000
2    30000
3    40000
dtype: int64
```

Here:

- `0, 1, 2, 3` are index values.
- `10000, 20000, 30000, 40000` are data values.
- `int64` represents the data type.

### **Creating a Series with custom indexes**

```
sales = pd.Series(    [10000, 20000, 30000],    index=["January", "February", "March"])print(sales)
```

Output:

```
January     10000
February    20000
March       30000
dtype: int64
```

### **Accessing Series values**

```
print(sales["January"])print(sales["March"])
```

Output:

```
10000
30000
```

### **Series mathematical operations**

```
sales = pd.Series([10000, 20000, 30000])print(sales.sum())print(sales.mean())print(sales.max())
```

Output:

```
60000
20000.0
30000
```

### **Practical business example**

A company wants to track monthly sales:

```
monthly_sales = pd.Series(    [50000, 65000, 70000, 85000],    index=["Jan", "Feb", "Mar", "Apr"])print("Total Sales:", monthly_sales.sum())print("Average Sales:", monthly_sales.mean())
```

**Business application:** A Series can represent a single business metric, such as monthly revenue, customer ratings, or product quantities.

**Remember:** A Series is one-dimensional and is similar to a single spreadsheet column.

## **3. DataFrame**

A **DataFrame** is a two-dimensional labeled data structure consisting of rows and columns.

It is similar to:

- An Excel spreadsheet.
- A SQL database table.
- A structured business dataset.

A DataFrame can store multiple columns with different data types.

### **Creating a DataFrame**

```
import pandas as pddata = {    "Product": ["Laptop", "Mobile", "Tablet", "Monitor"],    "Price": [55000, 25000, 18000, 12000],    "Quantity": [10, 20, 15, 12],    "City": ["Indore", "Bhopal", "Mumbai", "Pune"]}df = pd.DataFrame(data)print(df)
```

Output:

```
   Product  Price  Quantity     City
0   Laptop  55000        10   Indore
1   Mobile  25000        20   Bhopal
2   Tablet  18000        15   Mumbai
3  Monitor  12000        12     Pune
```

### **Understanding the DataFrame**

| Component  | Meaning                    |
| ---------- | -------------------------- |
| Rows       | Individual records         |
| Columns    | Attributes or fields       |
| Index      | Row labels                 |
| Values     | Actual data                |
| Data types | Type of information stored |

### **Selecting a column**

```
print(df["Product"])
```

### **Selecting multiple columns**

```
print(df[["Product", "Price"]])
```

### **Selecting a row by position**

```
print(df.iloc[0])
```

`iloc` selects rows using integer positions.

### **Selecting a row by index label**

```
print(df.loc[0])
```

`loc` selects rows using index labels.

### **Adding a new column**

```
df["Total_Sales"] = df["Price"] * df["Quantity"]print(df)
```

Result:

| Product | Price  | Quantity | Total_Sales |
| ------- | ------ | -------- | ----------- |
| Laptop  | 55,000 | 10       | 550,000     |
| Mobile  | 25,000 | 20       | 500,000     |
| Tablet  | 18,000 | 15       | 270,000     |
| Monitor | 12,000 | 12       | 144,000     |

**Business application:** A DataFrame can represent an entire sales dataset containing product, customer, quantity, price, city, and revenue information.

**Remember:** A DataFrame is two-dimensional, whereas a Series is one-dimensional.

### **Series vs DataFrame**

| Series                      | DataFrame                      |
| --------------------------- | ------------------------------ |
| One-dimensional             | Two-dimensional                |
| Single column of values     | Multiple rows and columns      |
| Has an index                | Has row and column labels      |
| Created using `pd.Series()` | Created using `pd.DataFrame()` |

## **4. Reading CSV Files**

**CSV (Comma-Separated Values)** is a file format used to store tabular data.

Each line generally represents a row, and commas separate individual values.

Example CSV file: `sales.csv`

```
Product,Price,Quantity,City
Laptop,55000,10,Indore
Mobile,25000,20,Bhopal
Tablet,18000,15,Mumbai
Monitor,12000,12,Pune
```

### **Reading a CSV file using Pandas**

```
import pandas as pddf = pd.read_csv("sales.csv")print(df)
```

Pandas automatically reads the CSV file and converts it into a DataFrame.

### **Reading only selected columns**

```
df = pd.read_csv(    "sales.csv",    usecols=["Product", "Price"])print(df)
```

### **Reading a CSV file with a different separator**

Some files use semicolons instead of commas.

```
df = pd.read_csv("sales.csv", sep=";")
```

### **Handling missing values while reading**

```
df = pd.read_csv("sales.csv", na_values=["NA", "N/A", "missing"])
```

### **Saving a DataFrame to CSV**

```
df.to_csv("output_sales.csv", index=False)
```

`index=False` prevents Pandas from adding the DataFrame index as an extra column.

**Business application:** A sales analyst can import transaction records exported from an e-commerce platform, CRM, or billing system.

**Remember:** Use `pd.read_csv()` to load CSV data and `to_csv()` to export it.

## **5. Reading Excel Files**

Excel files are widely used in business reporting and Data Analytics.

Pandas can read `.xlsx` and `.xls` files, subject to the appropriate Excel engine being installed.

### **Reading an Excel file**

```
import pandas as pddf = pd.read_excel("sales.xlsx")print(df)
```

### **Reading a specific sheet**

```
df = pd.read_excel(    "sales.xlsx",    sheet_name="Sales")
```

### **Reading all sheets**

```
all_sheets = pd.read_excel(    "sales.xlsx",    sheet_name=None)print(all_sheets.keys())
```

This returns a dictionary of DataFrames, one for each worksheet.

### **Reading selected columns**

```
df = pd.read_excel(    "sales.xlsx",    usecols=["Product", "Price", "Quantity"])
```

### **Writing data to Excel**

```
df.to_excel(    "output_sales.xlsx",    sheet_name="Sales_Report",    index=False)
```

### **Writing multiple sheets**

```
with pd.ExcelWriter("business_report.xlsx") as writer:    df.to_excel(writer, sheet_name="Sales", index=False)    monthly_sales.to_frame().to_excel(        writer,        sheet_name="Monthly_Sales"    )
```

**Business application:** An analyst can import an Excel sales workbook, process the data using Python, and export cleaned reports into new worksheets.

**Remember:**

- `pd.read_excel()` → Read Excel files.
- `df.to_excel()` → Export DataFrames to Excel.
- `sheet_name` → Specify the worksheet.

## **6. Reading JSON Files**

**JSON (JavaScript Object Notation)** is a data format used to exchange information between applications and systems.

It is commonly used in:

- REST APIs.
- Web applications.
- E-commerce platforms.
- CRM systems.
- Application databases and exports.

### **Example JSON data**

```
[
    {
        "Product": "Laptop",
        "Price": 55000,
        "Quantity": 10
    },
    {
        "Product": "Mobile",
        "Price": 25000,
        "Quantity": 20
    },
    {
        "Product": "Tablet",
        "Price": 18000,
        "Quantity": 15
    }
]
```

### **Reading a JSON file**

Suppose the file name is `sales.json`.

```
import pandas as pddf = pd.read_json("sales.json")print(df)
```

### **Creating a DataFrame from JSON-like data**

```
data = [    {"Product": "Laptop", "Price": 55000},    {"Product": "Mobile", "Price": 25000},    {"Product": "Tablet", "Price": 18000}]df = pd.DataFrame(data)print(df)
```

### **Exporting a DataFrame to JSON**

```
df.to_json(    "output_sales.json",    orient="records",    indent=4)
```

`orient="records"` stores each row as an individual JSON object.

### **CSV vs Excel vs JSON**

| Format | Common usage                      | Pandas function   |
| ------ | --------------------------------- | ----------------- |
| CSV    | Tabular data exchange             | `pd.read_csv()`   |
| Excel  | Business reports and spreadsheets | `pd.read_excel()` |
| JSON   | APIs and application data         | `pd.read_json()`  |

**Business application:** An analyst can retrieve product and customer information from an API in JSON format and convert it into a DataFrame for analysis.

**Remember:** Pandas supports multiple file formats, allowing analysts to work with data from different business systems.

## **7. Dataset Inspection**

**Dataset inspection** means examining a dataset to understand its structure, size, columns, data types, and statistical characteristics before performing analysis.

This is an important first step in the Data Analytics workflow.

Before analyzing a dataset, ask:

1. How many records are available?
2. How many columns are present?
3. What information does each column contain?
4. Which data types are used?
5. Are there missing values?
6. Are there unusual values or inconsistencies?

Pandas provides several functions to inspect a dataset.

Let's use this example:

```
import pandas as pddata = {    "Product": ["Laptop", "Mobile", "Tablet", "Monitor", "Keyboard"],    "Price": [55000, 25000, 18000, 12000, 2000],    "Quantity": [10, 20, 15, 12, 30],    "City": ["Indore", "Bhopal", "Mumbai", "Pune", "Indore"]}df = pd.DataFrame(data)
```

## **8. head()**

The `head()` function displays the first five rows of a DataFrame by default.

### **Syntax**

```
df.head()
```

### **Example**

```
print(df.head())
```

Output:

|   | Product  | Price | Quantity | City   |
| - | -------- | ----- | -------- | ------ |
| 0 | Laptop   | 55000 | 10       | Indore |
| 1 | Mobile   | 25000 | 20       | Bhopal |
| 2 | Tablet   | 18000 | 15       | Mumbai |
| 3 | Monitor  | 12000 | 12       | Pune   |
| 4 | Keyboard | 2000  | 30       | Indore |

### **Display the first three rows**

```
df.head(3)
```

**Business application:** Quickly check the first few transaction records after importing a sales dataset.

**Remember:** `head()` displays the first rows.

## **9. tail()**

The `tail()` function displays the last five rows of a DataFrame by default.

### **Syntax**

```
df.tail()
```

### **Example**

```
print(df.tail())
```

### **Display the last two rows**

```
df.tail(2)
```

**Business application:** Check the most recently appended records in a dataset, assuming the data is ordered chronologically.

**Remember:** `tail()` displays the last rows.

### **head() vs tail()**

| Function      | Purpose       |
| ------------- | ------------- |
| `df.head()`   | First 5 rows  |
| `df.head(10)` | First 10 rows |
| `df.tail()`   | Last 5 rows   |
| `df.tail(3)`  | Last 3 rows   |

## **10. info()**

The `info()` function provides a concise summary of a DataFrame.

It shows:

- Number of rows.
- Column names.
- Number of non-null values.
- Data types.
- Memory usage.

### **Syntax**

```
df.info()
```

### **Example output**

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5 entries, 0 to 4
Data columns (total 4 columns):
 #   Column    Non-Null Count  Dtype
---  ------    --------------  -----
 0   Product   5 non-null      object
 1   Price     5 non-null      int64
 2   Quantity  5 non-null      int64
 3   City      5 non-null      object

dtypes: int64(2), object(2)
```

### **Understanding the output**

| Output         | Meaning                      |
| -------------- | ---------------------------- |
| RangeIndex     | Number of row indexes        |
| Data columns   | Number of columns            |
| Non-Null Count | Number of non-missing values |
| Dtype          | Column data type             |
| Memory usage   | Approximate memory occupied  |

**Important:** `info()` is especially useful for detecting missing values and incorrect column data types.

**Business application:** Before calculating revenue, an analyst can check whether the `Price` and `Quantity` columns contain numerical values.

**Remember:** Use `info()` to understand the structure and completeness of a dataset.

## **11. describe()**

The `describe()` function generates descriptive statistical summaries of numerical columns by default.

It provides:

| Statistic | Meaning                      |
| --------- | ---------------------------- |
| count     | Number of non-missing values |
| mean      | Average                      |
| std       | Standard deviation           |
| min       | Minimum value                |
| 25%       | First quartile               |
| 50%       | Median                       |
| 75%       | Third quartile               |
| max       | Maximum value                |

### **Syntax**

```
df.describe()
```

### **Example**

```
print(df.describe())
```

For the example dataset:

| Statistic | Price   | Quantity |
| --------- | ------- | -------- |
| count     | 5       | 5        |
| mean      | 22400   | 17.4     |
| std       | 20428.9 | 8.26     |
| min       | 2000    | 10       |
| 25%       | 12000   | 12       |
| 50%       | 18000   | 15       |
| 75%       | 25000   | 20       |
| max       | 55000   | 30       |

*Values are rounded for readability.*

### **Describe all columns**

```
df.describe(include="all")
```

This includes summary information for categorical columns too, such as:

- Unique: Number of distinct values.
- Top: Most frequent value.
- Freq: Frequency of the most common value.

### **Describe only categorical columns**

```
df.describe(include="object")
```

**Business application:** Identify average product prices, sales quantity variation, and unusual high or low values.

**Remember:** `describe()` is a quick way to understand the statistical characteristics of your data.

## **12. shape**

The `shape` attribute returns the number of rows and columns in a DataFrame.

### **Syntax**

```
df.shape
```

Example:

```
print(df.shape)
```

Output:

```
(5, 4)
```

Meaning:

- 5 rows.
- 4 columns.

### **Get only the number of rows**

```
print(df.shape[0])
```

### **Get only the number of columns**

```
print(df.shape[1])
```

**Business application:** Check whether an imported dataset has the expected number of records and fields.

**Remember:** `shape` is an attribute, not a function. Do not use `df.shape()`.

## **13. columns**

The `columns` attribute returns the names of all columns in a DataFrame.

### **Syntax**

```
df.columns
```

Example:

```
print(df.columns)
```

Output:

```
Index(['Product', 'Price', 'Quantity', 'City'], dtype='object')
```

### **Convert column names into a list**

```
print(df.columns.tolist())
```

Output:

```
['Product', 'Price', 'Quantity', 'City']
```

### **Rename column names**

```
df.columns = [    "Product_Name",    "Product_Price",    "Units_Sold",    "Location"]print(df.columns)
```

### **Rename selected columns**

```
df.rename(    columns={"Price": "Product_Price"},    inplace=True)
```

**Business application:** Check and standardize column names before using them in reports or analysis scripts.

**Remember:** Use `df.columns` to view column names and `rename()` to change selected names.

## **14. dtypes**

The `dtypes` attribute displays the data type of each column.

### **Syntax**

```
df.dtypes
```

Example output:

```
Product     object
Price        int64
Quantity     int64
City        object
dtype: object
```

### **Common Pandas data types**

| Data type        | Meaning                       | Example              |
| ---------------- | ----------------------------- | -------------------- |
| `int64`          | Integer values                | 100, 500             |
| `float64`        | Decimal values                | 99.50, 250.75        |
| `object`         | Commonly text or mixed values | Laptop, Indore       |
| `bool`           | True or False                 | True                 |
| `datetime64[ns]` | Date and time values          | 2026-12-02           |
| `category`       | Categorical values            | Small, Medium, Large |

### **Why are data types important?**

Suppose a sales dataset contains:

| Product | Price |
| ------- | ----- |
| Laptop  | 55000 |
| Mobile  | 25000 |
| Tablet  | 18000 |

If the `Price` column is imported as text instead of numbers, mathematical calculations may fail or behave unexpectedly.

### **Convert a column to numeric**

```
df["Price"] = pd.to_numeric(df["Price"])
```

### **Convert a column to string**

```
df["Product"] = df["Product"].astype(str)
```

### **Convert a date column to datetime**

```
df["Order_Date"] = pd.to_datetime(df["Order_Date"])
```

**Business application:** Ensure that dates are recognized as dates, sales amounts as numbers, and product names as text before analysis.

**Remember:** Always check data types before performing calculations.

## **15. Complete Dataset Inspection Example**

Let's combine all the important inspection functions into one practical example.

```
import pandas as pddata = {    "Product": ["Laptop", "Mobile", "Tablet", "Monitor", "Keyboard"],    "Price": [55000, 25000, 18000, 12000, 2000],    "Quantity": [10, 20, 15, 12, 30],    "City": ["Indore", "Bhopal", "Mumbai", "Pune", "Indore"]}df = pd.DataFrame(data)# First 5 rowsprint(df.head())# Last 5 rowsprint(df.tail())# Dataset informationdf.info()# Statistical summaryprint(df.describe())# Number of rows and columnsprint(df.shape)# Column namesprint(df.columns)# Data typesprint(df.dtypes)
```

### **Recommended inspection workflow**

## **Dataset Inspection Workflow**

1. **Load the dataset**

   `pd.read_csv()` or `pd.read_excel()`
2. **Preview records**

   `df.head()` and `df.tail()`
3. **Check dataset structure**

   `df.shape`, `df.columns`
4. **Check data types and missing values**

   `df.info()` and `df.dtypes`
5. **Understand statistical characteristics**

   `df.describe()`
6. **Prepare for data cleaning and analysis**

   Identify missing values, incorrect data types, and unusual records.

## **16. Important Pandas Commands — Quick Revision**

| Command           | Purpose                    |
| ----------------- | -------------------------- |
| `pd.Series()`     | Create a Series            |
| `pd.DataFrame()`  | Create a DataFrame         |
| `pd.read_csv()`   | Read CSV                   |
| `pd.read_excel()` | Read Excel                 |
| `pd.read_json()`  | Read JSON                  |
| `df.to_csv()`     | Export CSV                 |
| `df.to_excel()`   | Export Excel               |
| `df.to_json()`    | Export JSON                |
| `df.head()`       | First 5 rows               |
| `df.tail()`       | Last 5 rows                |
| `df.info()`       | Dataset information        |
| `df.describe()`   | Statistical summary        |
| `df.shape`        | Rows and columns           |
| `df.columns`      | Column names               |
| `df.dtypes`       | Column data types          |
| `df.iloc[]`       | Select by integer position |
| `df.loc[]`        | Select by index label      |

## **17. Practical Exercises — Pandas Fundamentals**

Use the following dataset to practice:

```
import pandas as pddata = {    "Customer": ["Amit", "Neha", "Rahul", "Priya", "Rohit"],    "Product": ["Laptop", "Mobile", "Tablet", "Laptop", "Monitor"],    "Sales": [55000, 25000, 18000, 60000, 12000],    "Quantity": [1, 2, 1, 1, 3],    "City": ["Indore", "Bhopal", "Pune", "Indore", "Mumbai"]}df = pd.DataFrame(data)
```

**Day 23 Practice Checklist**

0/12 completed

Create a Pandas Series containing five monthly sales values.

Create the DataFrame using the provided dataset.

Display the first three records using head().

Display the last two records using tail().

Find the number of rows and columns using shape.

Display all column names using columns.

Check the data types using dtypes.

Display the complete dataset summary using info().

Generate statistical information using describe().

Select only the Customer and Sales columns.

Calculate total sales using df['Sales'].sum().

Export the DataFrame into a CSV file named customer_sales.csv.

Reset checklist

## **18. Interview Questions — Pandas**

**1. What is Pandas?**

Pandas is a Python library used for data manipulation, cleaning, and analysis.

**2. What is a Series?**

A one-dimensional labeled data structure.

**3. What is a DataFrame?**

A two-dimensional data structure containing rows and columns.

**4. What is the difference between Series and DataFrame?**

Series is one-dimensional, while DataFrame is two-dimensional.

**5. How do you read a CSV file?**

```
pd.read_csv("sales.csv")
```

**6. How do you read an Excel file?**

```
pd.read_excel("sales.xlsx")
```

**7. How do you read JSON data?**

```
pd.read_json("sales.json")
```

**8. What is the use of&#x20;**`head()`**?**

It displays the first five rows by default.

**9. What is the use of&#x20;**`tail()`**?**

It displays the last five rows by default.

**10. What does&#x20;**`info()`**&#x20;do?**

It provides information about rows, columns, non-null values, data types, and memory usage.

**11. What does&#x20;**`describe()`**&#x20;do?**

It generates descriptive statistical summaries.

**12. What is the difference between&#x20;**`shape`**&#x20;and&#x20;**`dtypes`**?**

- `shape` gives the number of rows and columns.
- `dtypes` gives the data type of each column.

**13. Is&#x20;**`shape`**&#x20;a function or an attribute?**

It is an attribute.

## **19. Key Takeaways**

By the end of Day 23, you should understand:

- What Pandas is and why analysts use it.
- How to create and work with Series.
- How to create and work with DataFrames.
- How to import CSV, Excel, and JSON files.
- How to inspect datasets before analysis.
- How to use `head()` and `tail()`.
- How to understand dataset information using `info()`.
- How to generate statistical summaries using `describe()`.
- How to check dataset dimensions using `shape`.
- How to identify column names using `columns`.
- How to check column data types using `dtypes`.

## **Day 23 Learning Outcome**

You should now be able to import a business dataset, convert it into a Pandas DataFrame, inspect its structure, and understand the data before starting the cleaning and analysis process.

**Next: Day 24 — Data Cleaning & Manipulation**

- Handling missing values
- Removing duplicates
- Filtering rows
- Sorting data
- Selecting columns
- Renaming columns
- Changing data types
- Applying functions
- Creating calculated columns

**Practical Data Analyst workflow so far:**

`NumPy → Pandas → Import Dataset → Inspect Dataset → Clean Dataset → Analyze Dataset → Generate Insights`
