# **PHASE 9 — POWER BI + DATA MODELING + DAX**

# **Day 32 — Power Query (Data Cleaning & Transformation)**

**Objective:** Learn how to clean, transform, combine, and prepare raw datasets using Power Query in Power BI.

Power Query is one of the most important tools for Data Analysts because real-world business data is rarely clean and ready for analysis.

By the end of this session, interns should be able to clean raw datasets, remove duplicates, replace incorrect values, split and merge columns, combine multiple datasets, create conditional columns, and refresh queries.

## **1. What is Power Query?**

**Power Query** is a data preparation and transformation tool available in Microsoft Power BI and Excel.

It allows Data Analysts to connect to different data sources, clean raw data, transform columns, combine datasets, and prepare information for reporting.

Power Query follows the ETL process:

- **Extract:** Retrieve data from different sources.
- **Transform:** Clean and modify the data.
- **Load:** Load the prepared data into Power BI.

[What is Power Query: A Beginner's Guide \[2025\]](https://images.openai.com/static-rsc-4/u4v5zXRp-GLufihZOQu-6YXEjS_gfzEeFydhdtPf1Ezap3LWqWuhaR-Sxfls5dJ_ACTmq7ZmzI8OP5Aj_KufYi2krZLv2QdkaK0pUaNDJSQVojb-mPdvgw-52TbpOIqRDRap010XzzU_yLNtppACa7Z6HUxFyvIQV4KhdGT5KBg?purpose=inline)

[gorilla.bi](https://gorilla.bi/power-query/beginners-guide/?utm_source=chatgpt.com)

### **Why is Power Query important?**

Real-world datasets may contain:

- Duplicate records.
- Missing values.
- Incorrect spellings.
- Inconsistent formats.
- Unnecessary columns.
- Incorrect data types.
- Multiple datasets that need to be combined.

Power Query helps solve these problems without manually editing every record.

**Example:**

An e-commerce company receives sales data from multiple branches. Each branch provides an Excel file with different column names and formats.

A Data Analyst can use Power Query to standardize and combine these files into one clean dataset.

**Remember:** Power Query is used to prepare data before analysis and visualization.

## **2. Data Cleaning**

**Data Cleaning** is the process of identifying and correcting inaccurate, incomplete, duplicate, inconsistent, or irrelevant information in a dataset.

It improves data quality and helps ensure accurate business analysis.

### **Common Data Cleaning Operations**

| Operation          | Purpose                                  |
| ------------------ | ---------------------------------------- |
| Remove Duplicates  | Eliminate repeated records               |
| Replace Values     | Correct inconsistent or incorrect values |
| Remove Blank Rows  | Remove completely empty rows             |
| Handle Null Values | Manage missing information               |
| Rename Columns     | Make column names meaningful             |
| Change Data Types  | Correct the format of columns            |
| Filter Rows        | Remove unwanted records                  |
| Remove Columns     | Eliminate unnecessary information        |
| Trim/Clean Text    | Remove unwanted spaces and characters    |

### **Example: Raw Dataset**

| Customer ID | Customer Name | City   | Sales |
| ----------- | ------------- | ------ | ----- |
| 101         | Rahul Sharma  | Indore | 50000 |
| 102         | Priya Verma   | indore | 30000 |
| 101         | Rahul Sharma  | Indore | 50000 |
| 103         | Amit Patel    | Mumbai | null  |
| 104         | Neha Singh    | MUMBAI | 25000 |

Problems identified:

1. Customer ID 101 appears twice.
2. City names have inconsistent capitalization.
3. Sales information is missing for customer 103.
4. Data needs standardization.

**Business Application:** Clean customer and sales information before calculating revenue, customer counts, or regional performance.

## **3. Remove Duplicates**

**Remove Duplicates** is a Power Query transformation used to eliminate repeated records based on one or more selected columns.

Duplicate records can cause incorrect reporting, inflated sales figures, and inaccurate customer counts.

### **Example**

Before removing duplicates:

| Order ID | Customer | Sales |
| -------- | -------- | ----- |
| 101      | Rahul    | 5000  |
| 102      | Priya    | 3000  |
| 101      | Rahul    | 5000  |
| 103      | Amit     | 4000  |
| 102      | Priya    | 3000  |

After removing duplicates:

| Order ID | Customer | Sales |
| -------- | -------- | ----- |
| 101      | Rahul    | 5000  |
| 102      | Priya    | 3000  |
| 103      | Amit     | 4000  |

### **Steps in Power Query**

1. Open Power BI Desktop.
2. Select Home → Transform Data.
3. Select the required table.
4. Select the column or columns used to identify duplicates.
5. Go to Home → Remove Rows → Remove Duplicates.
6. Review the resulting records.

[Solved: Data Duplicating rows after merge - Microsoft Fabric Community](https://images.openai.com/static-rsc-4/Ua1Ja9jr72sxY8qWSAU2fe9RJd05JqLZSG0hRn3EO4ASxpWnEtzTCOF0AjvuFy6zc15ODKN0vmXupu2ywFllaw0k6wP-qR75a47AOhQ79LFLi7dsn3NUeEHMDtOIokfpT3iiLVSUSGpbmcJeJuZcW8P6JvtaZl9EFHDTNLhdQKY?purpose=inline)

[community.powerbi.com](https://community.powerbi.com/t5/Desktop/Data-Duplicating-rows-after-merge/td-p/2618947?utm_source=chatgpt.com)

### **Important Concept**

There is a difference between removing duplicates based on one column and multiple columns.

- Selecting Customer ID removes repeated customer IDs.
- Selecting Order ID and Product removes repeated combinations of those values.

**Remember:** Understand the business meaning of a duplicate before deleting it. Two orders from the same customer are not necessarily duplicates.

**Best Practice:** Identify the correct business key before removing duplicates.

## **4. Replace Values**

**Replace Values** is used to replace existing values in a column with new values.

It helps correct spelling errors, standardize categories, and maintain consistency.

### **Example**

Before replacement:

| Customer | City   |
| -------- | ------ |
| Rahul    | indore |
| Priya    | Indore |
| Amit     | INDORE |
| Neha     | mumBAI |
| Karan    | Mumbai |

After replacement and standardization:

| Customer | City   |
| -------- | ------ |
| Rahul    | Indore |
| Priya    | Indore |
| Amit     | Indore |
| Neha     | Mumbai |
| Karan    | Mumbai |

### **Steps**

1. Open Power Query Editor.
2. Select the required column.
3. Go to Transform → Replace Values.
4. Enter the existing value.
5. Enter the replacement value.
6. Click OK.

[Ersätt värden och fel - Power Query | Microsoft Learn](https://images.openai.com/static-rsc-4/JDIasLGp-wJOJGvG9nUmGMNTbVXzbP-q-wKScFD6OYVk2XjmPxw4yZ75e8wy1aF0zMx8vmDaSx2WElP_AkhpSBG9ljSJoR0hwmK4xAGFGb-_Dbv4sKt9VHmCU-xiTA9sCDo3I60g_nkGeY1iA7D3SJldqC3lPHw6LDE_TdSnC1k?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/sv-se/power-query/replace-values?utm_source=chatgpt.com)

### **Other Business Examples**

| Incorrect Value | Correct Value            |
| --------------- | ------------------------ |
| Indoree         | Indore                   |
| Mumbay          | Mumbai                   |
| Elec            | Electronics              |
| Accessorieses   | Accessories              |
| N/A             | Unknown (if appropriate) |

**Remember:** Replace Values is useful for standardizing inconsistent information.

**Best Practice:** Do not replace missing values with zero unless zero has a valid business meaning.

## **5. Split Columns**

**Split Column** divides one column into two or more separate columns based on a delimiter, character position, or other splitting rule.

It is useful when multiple pieces of information are stored in one column.

### **Example 1: Split Full Name**

Before splitting:

| Full Name    |
| ------------ |
| Rahul Sharma |
| Priya Verma  |
| Amit Patel   |

After splitting:

| First Name | Last Name |
| ---------- | --------- |
| Rahul      | Sharma    |
| Priya      | Verma     |
| Amit       | Patel     |

### **Steps**

1. Select the Full Name column.
2. Go to Transform.
3. Select Split Column.
4. Choose By Delimiter.
5. Select Space as the delimiter.
6. Choose the appropriate splitting option.
7. Click OK.

[How to Split Column Values into Multiple Columns in Power BI](https://images.openai.com/static-rsc-4/jkZ2Qjl6GKNriKGPX-zJiVDbs5knI1XBT1VQFLMXH4O0MhLStM3aGqAPsmmCwV0Ay42WkomugtOCWhpT9KCknFDEu2VkmY624Ughqs4-Xt7OY9QWIoSNvGatnazA7-NuooprjmFnmtYyFgRKWbAJm2Zx0bur2zLOPj_muEqK1Qk?purpose=inline)

[rigordatasolutions.com](https://www.rigordatasolutions.com/post/how-to-split-column-values-into-multiple-columns-in-power-bi?utm_source=chatgpt.com)

### **Example 2: Split Product Code**

Original data:

| Product Code |
| ------------ |
| ELEC-101     |
| ELEC-102     |
| ACC-201      |

After splitting by hyphen:

| Category Code | Product Number |
| ------------- | -------------- |
| ELEC          | 101            |
| ELEC          | 102            |
| ACC           | 201            |

### **Types of Splitting**

- By Delimiter – Space, comma, hyphen, etc.
- By Number of Characters – Split after a specified number of characters.
- By Positions – Split at specified character positions.
- By Lowercase to Uppercase – Split when text changes from lowercase to uppercase.

**Remember:** Split Column separates combined information into meaningful fields.

## **6. Merge Queries**

**Merge Queries** combines two or more tables horizontally by matching common columns.

It works similarly to SQL JOIN operations.

For example, an e-commerce company has separate Customer and Orders tables. We want to combine them to identify which customer placed each order.

### **Example**

**Customers Table**

| Customer ID | Customer Name | City   |
| ----------- | ------------- | ------ |
| 101         | Rahul         | Indore |
| 102         | Priya         | Mumbai |
| 103         | Amit          | Pune   |

**Orders Table**

| Order ID | Customer ID | Sales |
| -------- | ----------- | ----- |
| 501      | 101         | 5000  |
| 502      | 102         | 3000  |
| 503      | 103         | 4000  |

After merging:

| Order ID | Customer ID | Customer Name | City   | Sales |
| -------- | ----------- | ------------- | ------ | ----- |
| 501      | 101         | Rahul         | Indore | 5000  |
| 502      | 102         | Priya         | Mumbai | 3000  |
| 503      | 103         | Amit          | Pune   | 4000  |

### **Steps to Merge Queries**

1. Open Power Query Editor.
2. Select the Orders table.
3. Go to Home → Merge Queries.
4. Select the Customers table.
5. Select Customer ID in both tables.
6. Choose the required Join Kind.
7. Click OK.
8. Expand the merged column.
9. Select the required customer fields.

[Criando tabelas computadas em fluxos de dados - Power Query | Microsoft Learn](https://images.openai.com/static-rsc-4/-ZlfjifSGSdN5Yg-TIIheqeb3dxTU_fBiL5DoO5shba7UDURTjXpyO8KnuBiY9_ehgRJn33AH5HwvXmXt-E24yPaZhpuW4EUSrN3qH4RhkUHm55UXvgK5c7vdnJfIVtCy_JDXIP4tLrOzBBd9Xktf-PmIOGyZIoyFqltgfcxcB0?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-br/power-query/dataflows/computed-tables?utm_source=chatgpt.com)

### **Types of Merge Joins**

Power Query supports different join types.

| Join Type   | Meaning                                                 |
| ----------- | ------------------------------------------------------- |
| Left Outer  | All rows from first table and matching rows from second |
| Right Outer | All rows from second table and matching rows from first |
| Full Outer  | All rows from both tables                               |
| Inner       | Only matching rows from both tables                     |
| Left Anti   | Rows from first table with no match in second           |
| Right Anti  | Rows from second table with no match in first           |

[Power BI Merge & Append: A Step-by-Step Guide to Combining Data | by Mohammad Atif | Medium](https://images.openai.com/static-rsc-4/8U5fqVFnhT6V9EFhVvNvoPPWnYf3vffIEW63zZBhfv-k_lvLMIgiKP3YRwx7vlEL_c1PS1-lQQIV7KSJxpUJCw9cCnDFMKe2L3CazToNkcEwZZtO-_Q7SDqPwTBaH_KZ6upsrvED1-Fe4NCRSAchMBsK9Z_3_yODhKQT-0G0DQ4?purpose=inline)

[medium.com](https://medium.com/%40matif2k13/power-bi-merge-append-a-step-by-step-guide-to-combining-data-ef17d54d5e00?utm_source=chatgpt.com)

### **SQL Comparison**

| Power Query                 | SQL             |
| --------------------------- | --------------- |
| Merge Queries – Inner       | INNER JOIN      |
| Merge Queries – Left Outer  | LEFT JOIN       |
| Merge Queries – Right Outer | RIGHT JOIN      |
| Merge Queries – Full Outer  | FULL OUTER JOIN |

**Remember:** Merge Queries combines columns by matching records, similar to SQL JOIN.

**Business Application:** Combine customer information with orders, product information with sales, or employee details with department records.

## **7. Append Queries**

**Append Queries** combines two or more tables vertically by adding rows from one table to another.

It is useful when multiple datasets have the same or similar structure.

### **Example**

**January Sales**

| Order ID | Product | Sales |
| -------- | ------- | ----- |
| 101      | Laptop  | 50000 |
| 102      | Mouse   | 1000  |

**February Sales**

| Order ID | Product  | Sales |
| -------- | -------- | ----- |
| 103      | Keyboard | 2000  |
| 104      | Monitor  | 15000 |

After Append:

| Order ID | Product  | Sales |
| -------- | -------- | ----- |
| 101      | Laptop   | 50000 |
| 102      | Mouse    | 1000  |
| 103      | Keyboard | 2000  |
| 104      | Monitor  | 15000 |

### **Steps to Append Queries**

1. Open Power Query Editor.
2. Go to Home → Append Queries.
3. Select Two Tables or Three or More Tables.
4. Choose the required tables.
5. Click OK.
6. Review the combined dataset.

[Data Transformation in Power BI. In order to get data ready for Power BI… | by Oluwatosin Obalana | Medium](https://images.openai.com/static-rsc-4/MRCYvmk3s-mJxI-XUJE7P97Pk3OZA0XwlJHd985pFX-Y43NTUjgh18GB8N1a0a_183y_pPssBLL11fRzPgKLUsa85zbPkAjgYoqPUiRnDbMkvTxGfOZPXmLYnuuU8O0syP9VKGck2jFQbuuMBPao3UnlUrRfhh08poTPU7WxYqs?purpose=inline)

[medium.com](https://medium.com/%40obalanatosin16/data-transformation-in-power-bi-84874a6589ff?utm_source=chatgpt.com)

### **Important: Merge vs Append**

This is one of the most important concepts in Power Query.

**MERGE**

Horizontal

Combines columns using matching keys.

Customers + Orders

**APPEND**

Vertical

Combines rows from multiple tables.

January + February Sales

| Merge Queries          | Append Queries            |
| ---------------------- | ------------------------- |
| Adds columns           | Adds rows                 |
| Matches common keys    | Combines table structures |
| Similar to SQL JOIN    | Similar to SQL UNION ALL  |
| Horizontal combination | Vertical combination      |

**Remember:**

- Merge = Side by side.
- Append = One below another.

**Best Practice:** Ensure column names and data types are consistent before appending datasets.

## **8. Data Types**

A Data Type defines the kind of information stored in a column.

Correct data types are essential for accurate calculations, filtering, sorting, and visualization.

### **Common Power Query Data Types**

| Data Type            | Example          | Purpose                  |
| -------------------- | ---------------- | ------------------------ |
| Text                 | Rahul, Laptop    | Names and categories     |
| Whole Number         | 100, 250         | Integer values           |
| Decimal Number       | 125.50           | Decimal values           |
| Fixed Decimal Number | 99.99            | Currency-style precision |
| Date                 | 23-12-2026       | Calendar dates           |
| Date/Time            | 23-12-2026 10:30 | Date with time           |
| Time                 | 10:30 AM         | Time values              |
| True/False           | TRUE, FALSE      | Logical values           |
| Percentage           | 15%              | Percentage measurements  |

### **Example**

| Column        | Correct Data Type |
| ------------- | ----------------- |
| Order ID      | Whole Number      |
| Customer Name | Text              |
| Product Name  | Text              |
| Order Date    | Date              |
| Quantity      | Whole Number      |
| Sales Amount  | Decimal Number    |
| Discount      | Percentage        |

### **Steps to Change Data Types**

1. Select the required column.
2. Go to Transform.
3. Select Data Type.
4. Choose the appropriate type.
5. Confirm the change.

[Power BI Desktop의 데이터 형식 - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/gvXF6e4GjI4aGtjaM8vL_yHFFoQKgvBz9hpqBiS02uX1TrIaylJrDWWPR2Py30SL5voJgfYVTY1SGfiAjHuuNSgMd5MwV7bPD-bC3R4CfPOeh-eObAZyAYfHrkzqsqx7DDxxGQSDNsCqFX8_2htFZnUZYM6O21oQ3Hq3ITEXKGk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ko-kr/power-bi/connect-data/desktop-data-types?utm_source=chatgpt.com)

### **Why are Data Types Important?**

Suppose Sales Amount is imported as Text instead of Decimal Number.

Power BI may not be able to perform numerical aggregation correctly.

Correcting the data type makes it possible to calculate totals, averages, and other numerical measures.

**Remember:** Always verify data types before creating reports or calculations.

## **9. Conditional Columns**

A **Conditional Column** creates a new column based on specified logical conditions.

It works similarly to IF, IF-ELSE, and CASE WHEN statements in programming and SQL.

### **Example: Sales Performance Classification**

Suppose we have this dataset:

| Product  | Sales |
| -------- | ----- |
| Laptop   | 50000 |
| Mouse    | 1000  |
| Monitor  | 15000 |
| Keyboard | 4000  |

We want to classify sales into categories.

Business rules:

- Sales greater than or equal to ₹30,000 = High Sales.
- Sales greater than or equal to ₹10,000 = Medium Sales.
- Otherwise = Low Sales.

Result:

| Product  | Sales | Sales Category |
| -------- | ----- | -------------- |
| Laptop   | 50000 | High Sales     |
| Mouse    | 1000  | Low Sales      |
| Monitor  | 15000 | Medium Sales   |
| Keyboard | 4000  | Low Sales      |

### **Steps to Create a Conditional Column**

1. Open Power Query Editor.
2. Select Add Column.
3. Click Conditional Column.
4. Enter the new column name.
5. Define the first condition.
6. Add additional conditions.
7. Define the Else result.
8. Click OK.

[Solved: Conditional Column based on number ranges - Microsoft Fabric Community](https://images.openai.com/static-rsc-4/DqjmviMYaLE4tMZ63yZQQe16OidTQRxZytRwfWym6iOft_34OKh1r21HbvPV5O0u4S5KSkDWKhPgUUtXhpXM2q3OprplbX-w2G52MUM4YtgpKcCc8IyEt610sD9qWcO1vDIygnS4tkm7xqk3ZkMkJfaho0yQhZyGpkBH6CLLvoY?purpose=inline)

[community.fabric.microsoft.com](https://community.fabric.microsoft.com/t5/Desktop/Conditional-Column-based-on-number-ranges/td-p/3611810?utm_source=chatgpt.com)

### **Example: SQL CASE WHEN Equivalent**

```sql
SELECT
    Product,
    Sales,
    CASE
        WHEN Sales >= 30000 THEN 'High Sales'
        WHEN Sales >= 10000 THEN 'Medium Sales'
        ELSE 'Low Sales'
    END AS Sales_Category
FROM Sales;
```

### **Example: Power Query M Code**

```powerquery
if [Sales] >= 30000 then "High Sales"
else if [Sales] >= 10000 then "Medium Sales"
else "Low Sales"
```

**Remember:** Conditional Columns help create business categories using logical rules.

**Business Applications:**

- Customer segmentation.
- Sales performance classification.
- Employee performance categories.
- Product pricing categories.
- Order priority classification.

## **10. Query Refresh**

**Query Refresh** is the process of retrieving updated data from the original data source and applying the saved Power Query transformations again.

Business datasets change regularly. New orders arrive, customers are added, and sales figures are updated.

Refresh helps keep reports up to date.

### **Example**

Suppose an e-commerce company maintains its monthly sales data in an Excel file.

Initially:

| Month    | Revenue |
| -------- | ------- |
| January  | 50000   |
| February | 60000   |

After adding March:

| Month    | Revenue |
| -------- | ------- |
| January  | 50000   |
| February | 60000   |
| March    | 75000   |

After refreshing the Power BI report, the newly available March data can be included.

### **Steps to Refresh Data**

1. Update the original Excel or database source.
2. Open Power BI Desktop.
3. Select Home → Refresh.
4. Power BI retrieves the latest available source data.
5. Power Query transformations are evaluated again.
6. The data model and dependent visuals are updated.

[Data refresh in Power BI (Обновление данных в Power BI) - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/_uy7YweJqRoEvIHJr7okryVunUVY_oa0wPgnurQPtWfUNlT2Y39rulxsrMSGo39NQwPRUFrjoO2IbqhaK6965wrUr2jbdTV7h8Tailu0tmeYrercK0cTPDf5ClZPVqRtHwjC03Bl_CrxpGS5_vHtWrzJRNKDiraVlr9jAZupYO8?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ru-ru/power-bi/connect-data/refresh-data?utm_source=chatgpt.com)

### **Types of Refresh**

| Refresh Type        | Explanation                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------- |
| Desktop Refresh     | Refresh data in Power BI Desktop                                                             |
| Service Refresh     | Refresh a published semantic model in Power BI Service                                       |
| Scheduled Refresh   | Automatically refresh data at configured times                                               |
| Manual Refresh      | User starts refresh manually                                                                 |
| Incremental Refresh | Refresh only configured portions of historical data instead of processing the entire history |

**Important:** Refresh behavior depends on the connection mode and data source.

- Import Mode: Data is loaded into the model and refreshed periodically.
- DirectQuery Mode: Queries the underlying source when visuals request data; it does not import the full dataset in the same way.
- Scheduled Refresh: Requires suitable credentials and source connectivity; on-premises sources may require a gateway.

**Remember:** Refresh keeps reports updated with the latest available source data.

## **11. Complete Practical Example — Lotus Electronics**

**Scenario:** You are working as a Data Analyst at Lotus Electronics.

The company receives sales data from three branches:

- Indore Branch
- Mumbai Branch
- Pune Branch

Each branch provides a separate Excel file.

Your manager wants one consolidated sales dataset for Power BI reporting.

### **Raw Data Problems**

- Duplicate order records.
- Inconsistent city names.
