# **PHASE 7 — DATA CLEANING + EDA**

# **Day 26 — Data Quality & Cleaning**

Phase 7

Day 26 of Internship Curriculum

## **1. Introduction to Data Quality**

### **What is Data Quality?**

**Data Quality** refers to how accurate, complete, consistent, valid and reliable data is for analysis and business decision-making.

In simple words:

Data quality means ensuring that the data is correct, complete, consistent and usable before analyzing it.

For example, an e-commerce company has a sales dataset containing:

| Order_ID | Customer | Quantity | Price | City   |
| -------- | -------- | -------- | ----- | ------ |
| 101      | Rahul    | 2        | 25000 | Indore |
| 102      | Priya    | 1        | 35000 | Mumbai |
| 103      | Amit     | NULL     | 20000 | Delhi  |
| 104      | Rahul    | 2        | 25000 | Indore |
| 105      | Neha     | -3       | 15000 | Pune   |

Problems in this dataset:

- Order 103 has a missing quantity.
- Order 104 may be a duplicate.
- Order 105 has an invalid negative quantity.
- Customer or city names might have inconsistent formatting in other records.

If an analyst calculates revenue without checking these issues, the results may be incorrect.

### **Why is Data Cleaning important?**

- Improves accuracy of analysis.
- Prevents incorrect business conclusions.
- Removes duplicate records.
- Handles missing values.
- Corrects invalid data.
- Standardizes inconsistent information.
- Makes datasets suitable for reporting and visualization.

**Remember:** Poor-quality data produces unreliable analysis.

## **2. Data Quality & Cleaning Workflow**

Your prescribed workflow:

01

**RAW DATA**

Collect original data from files, databases or business systems.

02

**PROFILE**

Understand structure, columns, data types and quality issues.

03

**VALIDATE**

Check whether values follow business rules and expected formats.

04

**CLEAN**

Correct missing, duplicate, invalid and inconsistent records.

05

**TRANSFORM**

Standardize, convert and prepare data for analysis.

06

**READY DATA**

Produce a reliable dataset for analysis and reporting.

Let's understand every step.

## **3. Step 1 — Raw Data**

### **Definition**

Raw data is the original, unprocessed information collected from different sources before cleaning or transformation.

### **Common data sources**

- Excel spreadsheets
- CSV files
- SQL databases
- Websites and APIs
- CRM systems
- ERP systems
- Business applications
- Customer transaction systems

### **Example**

A company exports an Excel sales report directly from its billing software.

The file may contain:

- Missing customer names.
- Duplicate orders.
- Incorrect dates.
- Different spellings of product categories.
- Negative quantities.
- Extra spaces in text fields.

### **Loading raw data using Pandas**

```python
import pandas as pd

df = pd.read_csv("raw_sales.csv")

print(df.head())
```

For Excel:

```python
df = pd.read_excel("raw_sales.xlsx")
```

For JSON:

```python
df = pd.read_json("raw_sales.json")
```

**Remember:** Always preserve the original raw dataset before making changes.

## **4. Step 2 — Data Profiling**

### **Definition**

**Data Profiling** is the process of examining a dataset to understand its structure, contents, quality and potential problems.

It is generally the first technical step after loading raw data.

### **What should an analyst check?**

1. Number of rows and columns.
2. Column names.
3. Data types.
4. Missing values.
5. Duplicate records.
6. Unique values.
7. Minimum and maximum values.
8. Statistical summaries.
9. Inconsistent categories.

### **Important Pandas commands**

**A. Check the first five rows**

```python
df.head()
```

**B. Check the last five rows**

```python
df.tail()
```

**C. Check dataset dimensions**

```python
df.shape
```

Output example:

```plaintext
(1000, 8)
```

This means 1,000 rows and 8 columns.

**D. Check column names**

```python
df.columns
```

**E. Check data types and missing values**

```python
df.info()
```

**F. Statistical summary**

```python
df.describe()
```

**G. Count missing values**

```python
df.isnull().sum()
```

**H. Count duplicate rows**

```python
df.duplicated().sum()
```

**I. Check unique values**

```python
df.nunique()
```

**J. Inspect category values**

```python
df["City"].value_counts()
```

### **Profiling summary**

| Command              | Purpose                        |
| -------------------- | ------------------------------ |
| `head()`             | First rows                     |
| `tail()`             | Last rows                      |
| `shape`              | Dataset dimensions             |
| `columns`            | Column names                   |
| `info()`             | Data types and non-null counts |
| `describe()`         | Statistical summary            |
| `isnull().sum()`     | Missing values                 |
| `duplicated().sum()` | Duplicate rows                 |
| `nunique()`          | Unique value counts            |
| `value_counts()`     | Frequency of categories        |

**Remember:** Profiling helps identify problems before cleaning begins.

# **5. Step 3 — Data Validation**

### **Definition**

**Data Validation** is the process of checking whether data follows predefined rules, expected formats, acceptable ranges and business requirements.

In simple words:

Data validation checks whether the data is acceptable and logically correct.

### **Examples of validation rules**

| Column       | Validation rule                             |
| ------------ | ------------------------------------------- |
| Order_ID     | Must not be missing                         |
| Quantity     | Must be greater than zero                   |
| Price        | Must not be negative                        |
| Email        | Must follow an acceptable email format      |
| Order_Date   | Must be a valid date                        |
| Customer_Age | Must be within an acceptable business range |
| City         | Must belong to an approved list of cities   |
| Discount     | Must be within the allowed discount range   |

### **Python examples**

**A. Validate positive quantity**

```python
invalid_quantity = df[
    df["Quantity"] <= 0
]

print(invalid_quantity)
```

**B. Validate negative prices**

```python
invalid_price = df[
    df["Price"] < 0
]

print(invalid_price)
```

**C. Validate missing order IDs**

```python
missing_order_id = df[
    df["Order_ID"].isnull()
]

print(missing_order_id)
```

**D. Validate allowed categories**

```python
valid_categories = [
    "Laptop",
    "Mobile",
    "Tablet"
]

invalid_categories = df[
    ~df["Product"].isin(valid_categories)
]

print(invalid_categories)
```

**E. Validate date values**

```python
df["Order_Date"] = pd.to_datetime(
    df["Order_Date"],
    errors="coerce"
)

invalid_dates = df[
    df["Order_Date"].isnull()
]

print(invalid_dates)
```

Here, `errors="coerce"` converts invalid date values into `NaT` (Not a Time), which can then be investigated.

### **Data Validation vs Data Cleaning**

| Data Validation                 | Data Cleaning                           |
| ------------------------------- | --------------------------------------- |
| Identifies incorrect data       | Corrects or handles data problems       |
| Checks business rules           | Applies cleaning methods                |
| Finds invalid records           | Removes, corrects or flags records      |
| Example: Find negative quantity | Example: Correct a verified entry error |

**Remember:** Validation identifies problems; cleaning handles them.

# **6. Step 4 — Data Cleaning**

Data cleaning is the process of detecting, correcting, removing or handling inaccurate, incomplete, duplicate and inconsistent data.

Let's study the important data-cleaning problems.

## **A. Missing Values**

### **Definition**

Missing values occur when information is not available or recorded in a dataset.

They are commonly represented as:

- `NaN`
- `None`
- `NULL`
- Blank cells
- `NaT` for missing dates

### **Example**

| Customer | Age  | City   |
| -------- | ---- | ------ |
| Rahul    | 25   | Indore |
| Priya    | NULL | Mumbai |
| Amit     | 30   | NULL   |
| Neha     | NULL | Delhi  |

### **Why do missing values occur?**

- User did not enter information.
- Data collection failed.
- System or database error.
- Incorrect file import.
- Information was unavailable.
- Data was lost during integration.

### **Step 1: Identify missing values**

```python
df.isnull().sum()
```

To calculate missing-value percentages:

```python
missing_percentage = (
    df.isnull().sum() / len(df) * 100
)

print(missing_percentage)
```

### **Step 2: Remove missing values**

```python
df.dropna()
```

Remove rows where a specific column is missing:

```python
df.dropna(subset=["Customer"])
```

### **Step 3: Fill missing values**

Fill with a fixed value:

```python
df["City"] = df["City"].fillna("Unknown")
```

Fill numerical missing values with mean:

```python
df["Age"] = df["Age"].fillna(
    df["Age"].mean()
)
```

Fill numerical missing values with median:

```python
df["Salary"] = df["Salary"].fillna(
    df["Salary"].median()
)
```

Fill categorical missing values with mode:

```python
df["Product"] = df["Product"].fillna(
    df["Product"].mode()[0]
)
```

### **Mean vs Median vs Mode**

| Method      | Best used when                                                        |
| ----------- | --------------------------------------------------------------------- |
| Mean        | Numerical data without extreme skew or influential outliers           |
| Median      | Numerical data with skewness or outliers                              |
| Mode        | Categorical data or most frequent value                               |
| Fixed value | Missing category has a meaningful label, such as Unknown              |
| Drop        | Missing records cannot be reliably recovered and removal is justified |

**Important:** Do not automatically fill every missing value. Understand why it is missing and whether filling it could distort analysis.

## **B. Duplicate Records**

### **Definition**

Duplicate records are repeated rows or records representing the same entity or transaction more than once.

### **Example**

| Order_ID | Customer | Revenue |
| -------- | -------- | ------- |
| 101      | Rahul    | 25000   |
| 102      | Priya    | 35000   |
| 103      | Amit     | 20000   |
| 101      | Rahul    | 25000   |

Order 101 appears twice.

### **Why do duplicates occur?**

- Repeated data entry.
- Multiple file imports.
- System synchronization errors.
- Repeated transactions in exported reports.
- Incorrect database joins.

### **Identify duplicates**

```python
df.duplicated().sum()
```

Display duplicate rows:

```python
duplicates = df[
    df.duplicated(keep=False)
]

print(duplicates)
```

### **Remove duplicates**

```python
df = df.drop_duplicates()
```

Remove duplicates based on a specific column:

```python
df = df.drop_duplicates(
    subset=["Order_ID"],
    keep="first"
)
```

### **Important parameters**

| Parameter      | Meaning                                |
| -------------- | -------------------------------------- |
| `subset`       | Columns used to identify duplicates    |
| `keep="first"` | Keep first occurrence                  |
| `keep="last"`  | Keep last occurrence                   |
| `keep=False`   | Mark/remove all duplicated occurrences |

**Business application:** Prevent double-counting orders and overstating sales revenue.

**Remember:** Confirm which columns define a duplicate before deleting records. Two rows with the same customer may represent two genuine purchases.

## **C. Invalid Values**

### **Definition**

Invalid values are values that violate business rules, logical conditions or acceptable data ranges.

### **Examples**

| Column     | Invalid value         | Reason                          |
| ---------- | --------------------- | ------------------------------- |
| Quantity   | -5                    | Negative quantity               |
| Price      | -1000                 | Negative selling price          |
| Age        | 250                   | Implausible age                 |
| Discount   | 150%                  | Exceeds allowed range           |
| Order_Date | 45/15/2026            | Invalid date                    |
| Profit     | Incorrect calculation | Does not match revenue and cost |

### **Identify invalid values**

Negative quantities:

```python
df[df["Quantity"] < 0]
```

Negative prices:

```python
df[df["Price"] < 0]
```

Invalid discounts:

```python
df[
    (df["Discount"] < 0) |
    (df["Discount"] > 100)
]
```

Age outside an illustrative range:

```python
df[
    (df["Age"] < 0) |
    (df["Age"] > 120)
]
```

### **Handle invalid values**

If a record is confirmed to be incorrect, possible actions include:

- Correct it using a verified source.
- Mark it as invalid.
- Set it to missing for further investigation.
- Exclude it from a specific analysis if justified.

Example:

```python
df.loc[
    df["Quantity"] < 0,
    "Quantity"
] = pd.NA
```

This flags negative quantities as missing, but the original values should be retained in an audit copy when necessary.

**Remember:** Never change a value just because it looks unusual. Verify it first.

## **D. Incorrect Data Types**

### **Definition**

Incorrect data types occur when a column is stored in a format that does not match its actual meaning.

### **Example**

| Column      | Incorrect type | Correct type                        |
| ----------- | -------------- | ----------------------------------- |
| Order_Date  | Object/String  | Datetime                            |
| Quantity    | String         | Integer                             |
| Price       | String         | Float                               |
| Customer_ID | Float          | String or Integer, depending on use |
| Is_Active   | String         | Boolean                             |

### **Why does this happen?**

- Incorrect CSV import.
- Mixed formats in one column.
- Extra characters.
- Currency symbols.
- Dates stored as text.
- Missing values affecting type inference.

### **Check data types**

```python
df.dtypes
```

### **Convert data types**

Convert to integer:

```python
df["Quantity"] = df["Quantity"].astype("Int64")
```

Convert to float:

```python
df["Price"] = pd.to_numeric(
    df["Price"],
    errors="coerce"
)
```

Convert to datetime:

```python
df["Order_Date"] = pd.to_datetime(
    df["Order_Date"],
    errors="coerce"
)
```

Convert to string:

```python
df["Customer_ID"] = (
    df["Customer_ID"].astype("string")
)
```

### **Why use&#x20;**`errors="coerce"`**?**

It converts values that cannot be parsed into missing values instead of stopping the conversion with an error.

**Business application:** Correct data types ensure that dates can be sorted chronologically and prices can be calculated accurately.

## **E. Inconsistent Categories**

### **Definition**

Inconsistent categories occur when the same category is represented in multiple formats or spellings.

### **Example**

| Original City |
| ------------- |
| Indore        |
| indore        |
| INDORE        |
| Indore        |
| indore        |

These values refer to the same city but may be treated as separate categories.

### **Why does this happen?**

- Different data entry styles.
- Uppercase and lowercase differences.
- Spelling mistakes.
- Extra spaces.
- Abbreviations.
- Different naming conventions.

### **Step 1: Identify categories**

```python
df["City"].unique()
```

Count category values:

```python
df["City"].value_counts()
```

### **Step 2: Remove extra spaces**

```python
df["City"] = df["City"].str.strip()
```

### **Step 3: Standardize case**

```python
df["City"] = df["City"].str.title()
```

### **Step 4: Replace inconsistent spellings**

```python
df["City"] = df["City"].replace({
    "Indor": "Indore",
    "Mumbay": "Mumbai",
    "Banglore": "Bangalore"
})
```

### **Complete example**

```python
df["City"] = (
    df["City"]
    .str.strip()
    .str.title()
)

df["City"] = df["City"].replace({
    "Indor": "Indore",
    "Mumbay": "Mumbai"
})
```

**Business application:** Standardizing city names ensures correct city-wise sales reports and prevents one city from appearing as multiple categories.

## **F. Formatting Problems**

### **Definition**

Formatting problems occur when data is represented inconsistently or contains unwanted characters, spaces, symbols or formatting differences.

### **Examples**

| Original Value      | Standardized Value     |
| ------------------- | ---------------------- |
| `" Rahul "`         | `"Rahul"`              |
| `"₹25,000"`         | `25000`                |
| `" 10% "`           | `10`                   |
| `"rahul@GMAIL.COM"` | `"rahul@gmail.com"`    |
| `"01-12-2026"`      | Consistent date format |

### **Common formatting problems**

- Leading and trailing spaces.
- Inconsistent capitalization.
- Currency symbols inside numeric columns.
- Percentage signs in numeric values.
- Different date formats.
- Special characters.
- Inconsistent phone number formats.

### **Remove spaces**

```python
df["Customer"] = df["Customer"].str.strip()
```

### **Convert text to lowercase**

```python
df["Email"] = df["Email"].str.lower()
```

### **Remove currency symbols and commas**

```python
df["Price"] = (
    df["Price"]
    .astype("string")
    .str.replace("₹", "", regex=False)
    .str.replace(",", "", regex=False)
)

df["Price"] = pd.to_numeric(
    df["Price"],
    errors="coerce"
)
```

### **Standardize date format**

```python
df["Order_Date"] = pd.to_datetime(
    df["Order_Date"],
    dayfirst=True,
    errors="coerce"
)
```

**Remember:** Formatting problems can prevent correct sorting, filtering, grouping and calculations.

# **7. Step 5 — Data Transformation**

### **Definition**

**Data Transformation** is the process of converting cleaned data into a suitable structure or format for analysis and reporting.

Cleaning fixes data quality problems. Transformation prepares data for business use.

### **Common transformations**

- Changing data types.
- Creating calculated columns.
- Standardizing text.
- Extracting dates.
- Combining columns.
- Splitting columns.
- Creating business categories.
- Converting units.
- Renaming columns.

### **Example: Create Revenue column**

```python
df["Revenue"] = (
    df["Quantity"] * df["Price"]
)
```

### **Extract month from date**

```python
df["Month"] = (
    df["Order_Date"].dt.month_name()
)
```

### **Extract year**

```python
df["Year"] = (
    df["Order_Date"].dt.year
)
```

### **Create customer category**

```python
df["Customer_Category"] = df["Age"].apply(
    lambda age: (
        "Young" if age < 30
        else "Adult" if age < 60
        else "Senior"
    )
)
```

### **Rename columns**

```python
df = df.rename(columns={
    "Cust_Name": "Customer_Name",
    "Prod_Name": "Product_Name"
})
```

**Business application:** Create revenue, profit, month and customer-segment columns to make sales analysis easier.

# **8. Step 6 — Ready Data**

### **Definition**

Ready data is cleaned, validated and transformed data that is suitable for analysis, visualization, reporting or further processing.

### **What should ready data contain?**

- Correct data types.
- Appropriate missing-value handling.
- No unintended duplicate records.
- Valid business values.
- Standardized categories.
- Consistent formatting.
- Verified calculations.
- Documented cleaning decisions.

### **Final verification**

```python
# Check dataset structure
print(df.shape)

# Check missing values
print(df.isnull().sum())

# Check duplicates
print(df.duplicated().sum())

# Check data types
print(df.dtypes)

# Statistical summary
print(df.describe())
```

### **Export cleaned dataset**

CSV:

```python
df.to_csv(
    "cleaned_sales.csv",
    index=False
)
```

Excel:

```python
df.to_excel(
    "cleaned_sales.xlsx",
    index=False
)
```

**Remember:** The objective is not to make the dataset look perfect. It is to make it reliable and fit for its intended analysis.

# **9. Complete Practical Project — Sales Data Cleaning**

Let's clean a fictional electronics sales dataset using Pandas.

### **Step 1: Create a raw dataset**

```python
import pandas as pd
import numpy as np

data = {
    "Order_ID": [101, 102, 103, 104, 104, 105],
    "Customer": [
        " Rahul ",
        "Priya",
        None,
        "Amit",
        "Amit",
        "Neha"
    ],
    "City": [
        "indore",
        "Mumbai ",
        "DELHI",
        "Indor",
        "Indor",
        "PUNE"
    ],
    "Quantity": [2, 1, np.nan, 3, 3, -2],
    "Price": [
        "25000",
        "35000",
        "20000",
        "15000",
        "15000",
        "10000"
    ]
}

df = pd.DataFrame(data)

print(df)
```

### **Step 2: Profile the dataset**

```python
print(df.head())
print(df.shape)
print(df.info())
print(df.describe(include="all"))
print(df.isnull().sum())
print(df.duplicated().sum())
```

### **Step 3: Clean text formatting**

```python
df["Customer"] = (
    df["Customer"]
    .str.strip()
)

df["City"] = (
    df["City"]
    .str.strip()
    .str.title()
)
```

### **Step 4: Standardize categories**

```python
df["City"] = df["City"].replace({
    "Indor": "Indore"
})
```

### **Step 5: Convert data types**

```python
df["Price"] = pd.to_numeric(
    df["Price"],
    errors="coerce"
)

df["Quantity"] = pd.to_numeric(
    df["Quantity"],
    errors="coerce"
)
```

### **Step 6: Handle missing values**

```python
df["Customer"] = df["Customer"].fillna(
    "Unknown"
)

df["Quantity"] = df["Quantity"].fillna(
    df["Quantity"].median()
)
```

### **Step 7: Handle duplicates**

```python
df = df.drop_duplicates(
    subset=["Order_ID"],
    keep="first"
)
```

In this example, we assume `Order_ID` uniquely identifies a transaction and the first record is the valid one. In a real project, investigate duplicate IDs before choosing which record to retain.

### **Step 8: Validate quantity and price**

```python
df.loc[
    df["Quantity"] <= 0,
    "Quantity"
] = np.nan

df.loc[
    df["Price"] < 0,
    "Price"
] = np.nan
```

For this demonstration, we flag invalid values as missing rather than invent replacements. The affected records should be reviewed or excluded from relevant calculations until resolved.

### **Step 9: Create Revenue**

```python
df["Revenue"] = (
    df["Quantity"] * df["Price"]
)
```

### **Step 10: Verify and export**

```python
print(df)
print(df.isnull().sum())
print(df.dtypes)

df.to_csv(
    "cleaned_sales.csv",
    index=False
)
```

## **10. Data Cleaning in Excel and Power Query**

Data cleaning is not limited to Python. Data Analysts also use Excel and Power Query for cleaning business datasets.

[Power Query Data Cleaning | Remove Errors, Duplicates & More](https://images.openai.com/static-rsc-4/sNl0hmODI1rYIoBH3hmvw1Ituf85crAjDOoQjTKJvKADvi1KgWGpBZPaBkOQCYR70y5v_VbW-xLabmvILm4ld4wLWWNkupXvtycvchaHRgferWoFPmSsE_rntQPvTVBgo9_u6wm3wdVnHyweUtdlAk9uG9AeU8Eo2tbEgRn0tyw?purpose=inline)

[centreofpower.com](https://www.centreofpower.com/post/power-query-data-cleaning-how-to-remove-errors-duplicates-rows-columns?utm_source=chatgpt.com)

### **Common Excel cleaning functions**

| Function / Feature | Purpose                          |
| ------------------ | -------------------------------- |
| `TRIM()`           | Removes extra spaces             |
| `CLEAN()`          | Removes non-printing characters  |
| `UPPER()`          | Converts text to uppercase       |
| `LOWER()`          | Converts text to lowercase       |
| `PROPER()`         | Capitalizes words                |
| `SUBSTITUTE()`     | Replaces specific text           |
| `IFERROR()`        | Handles formula errors           |
| `COUNTBLANK()`     | Counts blank cells               |
| `COUNTIF()`        | Counts cells meeting a condition |
| Remove Duplicates  | Removes duplicate records        |
| Data Validation    | Restricts acceptable input       |

### **Useful Excel examples**

Remove extra spaces:

```excel
=TRIM(A2)
```

Standardize capitalization:

```excel
=PROPER(A2)
```

Convert to lowercase:

```excel
=LOWER(A2)
```

Remove unwanted characters:

```excel
=CLEAN(A2)
```

Replace a spelling:

```excel
=SUBSTITUTE(A2,"Indor","Indore")
```

Count blank cells:

```excel
=COUNTBLANK(A2:A100)
```

Handle formula errors:

```excel
=IFERROR(A2/B2,0)
```

### **Power Query cleaning operations**

- Remove Rows.
- Remove Duplicates.
- Replace Values.
- Trim and Clean.
- Change Data Type.
- Split Columns.
- Merge Queries.
- Filter Rows.
- Remove Errors.
- Fill Down and Fill Up.

**Business application:** Power Query can import monthly sales files, apply repeatable cleaning steps and refresh the results when new data arrives.

## **11. Data Validation in Excel**

Excel provides built-in Data Validation to restrict incorrect inputs.

### **Example: Restrict quantity to positive whole numbers**

1. Select the Quantity column.
2. Open the Data tab.
3. Select Data Validation.
4. Choose Whole Number.
5. Set the minimum value to 1.
6. Click OK.

[Standard Excel Validation Without Formulas – Hands-On Lab TTC](https://images.openai.com/static-rsc-4/8cz8ZurpJJjqsJs2mIJa8OoMiuNpBC0_D5oJLOySYATiZ8kEExPovqVPCztyprq8Ucg8QocXtmNPMwEiQ1u0lunFbry0CP0QtlDK_F1eYDb0L70EnckhJzFRhoJR5BUQwzJgNrMozjnAT825ZjdjNQTlwWe_G1IrmMaR4mYecxE?purpose=inline)

### **Other validation examples**

| Requirement                | Excel validation |
| -------------------------- | ---------------- |
| Age between 18 and 100     | Whole Number     |
| Discount between 0 and 100 | Decimal          |
| Valid order date           | Date             |
| Approved product list      | List             |
| Text length limit          | Text Length      |

### **Why is Data Validation useful?**

It prevents or reduces incorrect data entry at the point where data is collected.

**Remember:** Data cleaning fixes existing problems; data validation helps prevent future problems.

## **12. Common Data Cleaning Mistakes**

| Mistake                               | Better approach                            |
| ------------------------------------- | ------------------------------------------ |
| Deleting all rows with missing values | Investigate missingness and its impact     |
| Removing every duplicate customer     | Identify the actual unique record key      |
| Automatically deleting outliers       | Verify whether values are genuine          |
| Converting every column to text       | Choose suitable data types                 |
| Replacing missing values with zero    | Use zero only when it is logically correct |
| Ignoring inconsistent categories      | Standardize categories carefully           |
| Overwriting the raw file              | Preserve the original data                 |
| Cleaning without validation           | Recheck the final dataset                  |

## **13. Quick Revision**

| Topic             | Key concept               | Pandas command         |
| ----------------- | ------------------------- | ---------------------- |
| Data Profiling    | Understand dataset        | `df.info()`            |
| Missing Values    | Identify blanks           | `df.isnull().sum()`    |
| Remove Missing    | Remove incomplete rows    | `df.dropna()`          |
| Fill Missing      | Replace missing values    | `df.fillna()`          |
| Duplicates        | Identify repeated rows    | `df.duplicated()`      |
| Remove Duplicates | Remove repeated rows      | `df.drop_duplicates()` |
| Invalid Values    | Check business rules      | Boolean filtering      |
| Data Types        | Check column types        | `df.dtypes`            |
| Convert Types     | Change column type        | `astype()`             |
| Categories        | Find unique categories    | `unique()`             |
| Formatting        | Remove extra spaces       | `str.strip()`          |
| Validation        | Check acceptable values   | `isin()`               |
| Transformation    | Create calculated columns | `df["New"] = ...`      |
| Export            | Save cleaned data         | `to_csv()`             |

## **14. Practice Tasks**

Use an e-commerce dataset containing:

`Order_ID`, `Customer_Name`, `City`, `Product`, `Quantity`, `Price`, `Discount`, `Order_Date`.

**Day 26 practical checklist**

0/16 completed

Load a raw CSV file using Pandas.

Check the first and last five records.

Find the number of rows and columns.

Check all column data types.

Identify missing values and calculate their percentages.

Find and investigate duplicate Order_ID values.

Identify negative quantities and prices.

Find inconsistent city and product names.

Remove extra spaces from text columns.

Standardize text capitalization.

Convert Price and Quantity into numeric types.

Convert Order_Date into datetime.

Handle missing values using appropriate methods.

Create a Revenue column.

Validate the final cleaned dataset.

Export the cleaned dataset to CSV and Excel.

Reset checklist

## **15. Interview Questions and Answers**

**Q1. What is data cleaning?**

Data cleaning is the process of identifying and handling missing, duplicate, invalid, inconsistent and incorrectly formatted data.

**Q2. What is data profiling?**

Data profiling examines the structure, content, quality and characteristics of a dataset.

**Q3. What are missing values?**

Missing values are data points where information is unavailable or not recorded.

**Q4. What is the difference between&#x20;**`dropna()`**&#x20;and&#x20;**`fillna()`**?**

`dropna()` removes rows or columns with missing values, while `fillna()` replaces missing values with specified values.

**Q5. What are duplicate records?**

Duplicate records are repeated rows or records that represent the same underlying entity or transaction.

**Q6. How do you remove duplicates in Pandas?**

Using `df.drop_duplicates()`.

**Q7. What are invalid values?**

Values that violate business rules, logical conditions or expected ranges.

**Q8. What is data type conversion?**

It is the process of changing a column from one data type to another, such as string to integer or string to datetime.

**Q9. What is inconsistent categorical data?**

It occurs when the same category is represented using different spellings, cases or formats.

**Q10. What is data validation?**

Data validation checks whether data follows defined business rules, formats and acceptable ranges.

**Q11. What is the difference between data cleaning and data transformation?**

Cleaning fixes data quality problems. Transformation changes the structure or format of data to prepare it for analysis.

**Q12. Why should raw data be preserved?**

It provides an original reference for verification, auditing and repeating the cleaning process.

**Q13. What is the purpose of&#x20;**`errors="coerce"`**&#x20;in Pandas?**

It converts values that cannot be parsed into missing values instead of raising an exception.

**Q14. What is the difference between&#x20;**`isnull()`**&#x20;and&#x20;**`notnull()`**?**

`isnull()` identifies missing values, while `notnull()` identifies non-missing values.

**Q15. How can an analyst prevent incorrect data entry in Excel?**

By using Data Validation rules such as dropdown lists, number restrictions, date restrictions and text-length limits.
