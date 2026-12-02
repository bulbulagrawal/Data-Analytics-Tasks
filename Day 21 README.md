# **PHASE 5 — PYTHON FOUNDATIONS (Days 19–21)**

# **Day 21 — Practical Python**

DETAILED STUDY NOTES | PYTHON FOR DATA ANALYTICS

## **1. Introduction to Practical Python**

Practical Python focuses on applying Python concepts to real-world data analysis tasks.

So far, we have learned:

- Day 19: Python Basics — Variables, Data Types, Operators, Strings, Lists, Tuples, Dictionaries, and Sets.
- Day 20: Logic & Functions — Conditions, Loops, Functions, Parameters, Return Values, Lambda, and List Comprehension.
- Day 21: Practical Python — Handling errors, working with files, reading CSV data, using modules and packages, and performing analytical exercises.

As a Data Analyst, Python helps you:

1. Read business data from files.
2. Handle missing or incorrect data.
3. Automate repetitive data-processing tasks.
4. Import reusable analytical tools.
5. Perform calculations on datasets.
6. Generate business summaries and reports.

**Important learning approach:** The objective is not to become a general software developer. The objective is to learn enough Python to work confidently with business data and solve analytical problems.

# **2. Exception Handling**

### **What is Exception Handling?**

Exception handling is a technique used to handle errors that occur while a Python program is running.

An exception is an error or unexpected situation that interrupts the normal execution of a program.

**Example:**

```
sales = 10000quantity = 0average = sales / quantityprint(average)
```

**Output:**

```
ZeroDivisionError: division by zero
```

The program stops because division by zero is not allowed.

Exception handling allows us to handle such situations without unexpectedly terminating the program.

### **Why Do We Need Exception Handling?**

In Data Analytics, errors can occur when:

- A CSV file does not exist.
- A dataset contains unexpected values.
- A calculation involves division by zero.
- A column contains invalid data.
- A file cannot be accessed.
- A user enters an incorrect value.

### **A. try and except**

The `try` block contains code that may generate an error.

The `except` block handles the error if it occurs.

**Syntax:**

```
try:    # Code that may generate an errorexcept:    # Code to handle the error
```

**Example:**

```
try:    sales = 10000    quantity = 0    average = sales / quantity    print(average)except:    print("An error occurred")
```

**Output:**

```
An error occurred
```

### **B. Handling Specific Exceptions**

It is better to handle specific exceptions instead of using a general `except` statement.

| Exception           | Meaning                       |
| ------------------- | ----------------------------- |
| `ZeroDivisionError` | Division by zero              |
| `ValueError`        | Invalid value                 |
| `TypeError`         | Incorrect data type           |
| `FileNotFoundError` | File does not exist           |
| `KeyError`          | Dictionary key does not exist |
| `IndexError`        | List index does not exist     |
| `ImportError`       | Module import problem         |

**Example 1: ZeroDivisionError**

```
try:    sales = 50000    orders = 0    average = sales / ordersexcept ZeroDivisionError:    print("Orders cannot be zero")
```

**Output:**

```
Orders cannot be zero
```

**Example 2: ValueError**

```
try:    age = int("Twenty")    print(age)except ValueError:    print("Please enter a valid number")
```

**Output:**

```
Please enter a valid number
```

**Example 3: FileNotFoundError**

```
try:    file = open("sales.csv", "r")except FileNotFoundError:    print("Sales file not found")
```

**Output:**

```
Sales file not found
```

### **C. Multiple except Blocks**

A program can handle different exceptions separately.

```
try:    num1 = int(input("Enter first number: "))    num2 = int(input("Enter second number: "))    result = num1 / num2    print("Result:", result)except ValueError:    print("Please enter numeric values")except ZeroDivisionError:    print("Cannot divide by zero")
```

### **D. else Statement**

The `else` block executes when no exception occurs in the `try` block.

**Syntax:**

```
try:    # Risky codeexcept Exception:    # Handle errorelse:    # Execute if no error occurs
```

**Example:**

```
try:    sales = 50000    orders = 10    average = sales / ordersexcept ZeroDivisionError:    print("Invalid calculation")else:    print("Average Sales:", average)
```

**Output:**

```
Average Sales: 5000.0
```

### **E. finally Statement**

The `finally` block always executes, whether an exception occurs or not.

```
try:    file = open("sales.csv", "r")    print(file.read())except FileNotFoundError:    print("File not found")finally:    print("Process completed")
```

### **F. Raising Exceptions**

The `raise` keyword is used to generate an exception intentionally when a condition is invalid.

```
sales = -5000try:    if sales < 0:        raise ValueError("Sales cannot be negative")except ValueError as e:    print(e)
```

**Output:**

```
Sales cannot be negative
```

### **Business Example: Sales Validation**

Suppose an organization receives sales records and wants to ensure that sales values are valid.

```
def validate_sales(sales):    try:        if sales < 0:            raise ValueError("Invalid sales amount")        print("Valid Sales:", sales)    except ValueError as e:        print("Error:", e)validate_sales(50000)validate_sales(-10000)
```

**Output:**

```
Valid Sales: 50000
Error: Invalid sales amount
```

**Remember:**

- `try` = Test risky code.
- `except` = Handle errors.
- `else` = Execute when no error occurs.
- `finally` = Always execute.
- `raise` = Generate an exception intentionally.

**Best Practice:** Avoid silently ignoring errors. Display meaningful error messages and handle only exceptions you can reasonably recover from.

# **3. File Handling in Python**

### **What is File Handling?**

File handling means creating, opening, reading, writing, and closing files using Python.

As a Data Analyst, you regularly work with files containing business information.

Examples:

- Sales reports.
- Customer records.
- Employee data.
- Product information.
- Financial reports.
- CSV and text files.

Python allows us to automate these operations.

### **A. Opening a File**

Python uses the `open()` function to open files.

**Syntax:**

```
file = open("filename", "mode")
```

Here:

- Filename = Name or path of the file.
- Mode = Operation to perform.

### **B. File Opening Modes**

| Mode | Meaning                                  |
| ---- | ---------------------------------------- |
| `r`  | Read file                                |
| `w`  | Write file (overwrites existing content) |
| `a`  | Append content to file                   |
| `x`  | Create a new file; fails if it exists    |
| `rb` | Read binary file                         |
| `wb` | Write binary file                        |

### **C. Reading a File**

The `read()` method reads the contents of a file.

First, create a file named `sales.txt` containing:

```
January Sales: 50000
February Sales: 60000
March Sales: 75000
```

Python code:

```
file = open("sales.txt", "r")content = file.read()print(content)file.close()
```

**Output:**

```
January Sales: 50000
February Sales: 60000
March Sales: 75000
```

### **D. Reading a File Line by Line**

The `readline()` method reads one line at a time.

```
file = open("sales.txt", "r")print(file.readline())print(file.readline())file.close()
```

**Output:**

```
January Sales: 50000

February Sales: 60000
```

Alternatively, use a loop to read all lines:

```
with open("sales.txt", "r") as file:    for line in file:        print(line.strip())
```

### **E. Writing to a File**

The `write()` method writes information into a file.

```
file = open("report.txt", "w")file.write("Monthly Sales Report\n")file.write("Total Sales: 185000")file.close()
```

This creates a new file or overwrites an existing file.

### **F. Appending to a File**

The append mode adds new content without deleting the existing content.

```
file = open("report.txt", "a")file.write("\nApril Sales: 90000")file.close()
```

### **G. Using with Statement**

The `with` statement is the recommended way to handle files.

It automatically closes the file after the operation is complete.

**Syntax:**

```
with open("filename", "mode") as file:    # File operations
```

**Example:**

```
with open("sales.txt", "r") as file:    content = file.read()    print(content)
```

No need to manually call `file.close()`.

### **H. File Handling Methods**

| Method         | Purpose                           |
| -------------- | --------------------------------- |
| `open()`       | Opens a file                      |
| `read()`       | Reads entire content              |
| `readline()`   | Reads one line                    |
| `readlines()`  | Reads all lines into a list       |
| `write()`      | Writes content                    |
| `writelines()` | Writes multiple strings           |
| `close()`      | Closes the file                   |
| `seek()`       | Changes the file position         |
| `tell()`       | Returns the current file position |

**Business Applications:**

- Reading sales reports.
- Creating automated reports.
- Saving analysis results.
- Maintaining processing logs.
- Working with business data files.

**Remember:** Use `with open()` because it safely manages file closure, even when an error occurs.

# **4. Working with CSV Files**

### **What is CSV?**

CSV stands for Comma-Separated Values.

It is a common file format used to store tabular data.

Each row represents a record, and each column represents a field.

CSV files are widely used in Data Analytics because they are supported by Excel, Python, databases, and many reporting tools.

### **Example: sales.csv**

```
Order_ID,Customer,Product,Sales,Profit
101,Rahul,Laptop,50000,8000
102,Priya,Mobile,30000,5000
103,Amit,Tablet,20000,3000
104,Neha,Laptop,60000,10000
```

### **A. Reading CSV Using the csv Module**

Python provides a built-in module called `csv`.

First, import the module.

```
import csv
```

**Example:**

```
import csvwith open("sales.csv", "r") as file:    reader = csv.reader(file)    for row in reader:        print(row)
```

**Output:**

```
['Order_ID', 'Customer', 'Product', 'Sales', 'Profit']
['101', 'Rahul', 'Laptop', '50000', '8000']
['102', 'Priya', 'Mobile', '30000', '5000']
['103', 'Amit', 'Tablet', '20000', '3000']
['104', 'Neha', 'Laptop', '60000', '10000']
```

Notice that values are read as strings.

### **B. Reading CSV Using DictReader**

`DictReader` reads CSV rows as dictionaries.

Column headers become dictionary keys.

```
import csvwith open("sales.csv", "r") as file:    reader = csv.DictReader(file)    for row in reader:        print(row["Customer"], row["Sales"])
```

**Output:**

```
Rahul 50000
Priya 30000
Amit 20000
Neha 60000
```

### **C. Writing Data to CSV**

Python provides `csv.writer()` to write data into CSV files.

```
import csvdata = [    ["Order_ID", "Product", "Sales"],    [101, "Laptop", 50000],    [102, "Mobile", 30000],    [103, "Tablet", 20000]]with open("new_sales.csv", "w", newline="") as file:    writer = csv.writer(file)    writer.writerows(data)
```

This creates a file named `new_sales.csv`.

### **D. Reading CSV Using pandas**

For Data Analytics, Pandas is one of the most important Python libraries.

It makes reading and analyzing CSV files much easier.

First, install Pandas if required:

```
pip install pandas
```

Import Pandas:

```
import pandas as pd
```

Read the CSV:

```
df = pd.read_csv("sales.csv")print(df)
```

**Output:**

| Order_ID | Customer | Product | Sales | Profit |
| -------- | -------- | ------- | ----- | ------ |
| 101      | Rahul    | Laptop  | 50000 | 8000   |
| 102      | Priya    | Mobile  | 30000 | 5000   |
| 103      | Amit     | Tablet  | 20000 | 3000   |
| 104      | Neha     | Laptop  | 60000 | 10000  |

### **E. Important Pandas CSV Operations**

| Operation            | Syntax                                 | Purpose                        |
| -------------------- | -------------------------------------- | ------------------------------ |
| Read CSV             | `pd.read_csv("sales.csv")`             | Read CSV                       |
| Display first rows   | `df.head()`                            | First 5 rows                   |
| Display last rows    | `df.tail()`                            | Last 5 rows                    |
| Dataset shape        | `df.shape`                             | Rows and columns               |
| Column names         | `df.columns`                           | List of columns                |
| Data information     | `df.info()`                            | Data types and non-null counts |
| Statistical summary  | `df.describe()`                        | Numerical summary              |
| Check missing values | `df.isnull().sum()`                    | Missing value count            |
| Remove duplicates    | `df.drop_duplicates()`                 | Remove duplicate rows          |
| Save CSV             | `df.to_csv("output.csv", index=False)` | Export data                    |

### **F. Handling CSV Files with Different Paths**

If your CSV file is inside another folder:

```
df = pd.read_csv("data/sales.csv")
```

For Windows, you can use:

```
df = pd.read_csv(r"C:\Users\YourName\Documents\sales.csv")
```

The `r` creates a raw string so backslashes are interpreted correctly.

### **G. Handling Missing Values in CSV**

```
import pandas as pddf = pd.read_csv("sales.csv")print(df.isnull().sum())
```

Fill missing values in the Sales column with zero, if that is appropriate for the business context:

```
df["Sales"] = df["Sales"].fillna(0)
```

**Remember:** The `csv` module is useful for basic CSV reading and writing. Pandas is generally more convenient for data analysis, cleaning, and manipulation.

# **5. Modules in Python**

### **What is a Module?**

A module is a Python file containing reusable code such as functions, variables, and classes.

Modules help organize code and avoid writing the same logic repeatedly.

Python provides built-in modules, and we can also create our own modules.

### **A. Importing a Module**

Python uses the `import` keyword to import modules.

**Syntax:**

```
import module_name
```

**Example:**

```
import mathprint(math.sqrt(25))
```

**Output:**

```
5.0
```

### **B. Common Built-in Modules**

| Module        | Purpose                     |
| ------------- | --------------------------- |
| `math`        | Mathematical calculations   |
| `statistics`  | Statistical calculations    |
| `random`      | Random number generation    |
| `datetime`    | Date and time operations    |
| `csv`         | CSV file handling           |
| `os`          | Operating system operations |
| `json`        | JSON data handling          |
| `collections` | Specialized data structures |

### **C. Math Module**

```
import mathprint(math.sqrt(64))print(math.ceil(10.3))print(math.floor(10.8))print(math.pi)
```

**Output:**

```
8.0
11
10
3.141592653589793
```

### **D. Statistics Module**

Useful for basic statistical calculations.

```
import statisticssales = [10000, 20000, 30000, 40000, 50000]print("Mean:", statistics.mean(sales))print("Median:", statistics.median(sales))
```

**Output:**

```
Mean: 30000
Median: 30000
```

### **E. Datetime Module**

Useful for working with dates.

```
from datetime import datetoday = date.today()print("Today's Date:", today)
```

### **F. Import Specific Functions**

Instead of importing the complete module, we can import a specific function.

```
from math import sqrtprint(sqrt(100))
```

**Output:**

```
10.0
```

### **G. Using Aliases**

Aliases provide shorter names for modules.

```
import statistics as statssales = [10000, 20000, 30000]print(stats.mean(sales))
```

**Output:**

```
20000
```

### **H. Creating Your Own Module**

Suppose you create a Python file named:

`calculations.py`

Inside the file:

```
def calculate_profit(sales, cost):    return sales - costdef calculate_average(values):    return sum(values) / len(values)
```

Now create another file named:

`main.py`

Import your module:

```
import calculationsprofit = calculations.calculate_profit(50000, 30000)print("Profit:", profit)
```

**Output:**

```
Profit: 20000
```

**Business Applications:**

- Reusing analytical calculations.
- Managing date operations.
- Performing statistical calculations.
- Organizing data-processing code.

**Remember:** A module is a Python file that contains reusable code.

# **6. Packages in Python**

### **What is a Package?**

A package is a collection of related Python modules organized together.

Packages help organize larger projects and provide reusable functionality.

**Difference:**

- Module = A single Python file.
- Package = A collection of related modules.

### **Common Python Packages for Data Analytics**

[A Simple Way to Speed Up Your Python Code — Stay Up to Date](https://images.openai.com/static-rsc-4/-Ao0Vrzbxty_5KV3cacJmfJyH-gte7SXELvBSpIOGixmFtYyLaCerBXwFNkcH_TyY5rk2GzCL8vQnnnGE5HQnyapjriOfgqoJ3N-VOyyPkhq1TLjy81dIvC6Qf_oRa0ZBGo8y8vvngQ-CMgcSuyNUpkwuuLYApRRmpKIvWzQELw?purpose=inline)

**1. NumPy**

Used for numerical calculations, arrays, and mathematical operations.

Installation:

```
pip install numpy
```

[Pandas Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/Vw42U4uDeNpVgoHgeK9b1j9ke9CswOaq0AYfLomgFgAeGDW_Cjnj-rVgZueOSAFPSm6t37xkVAcgPsi4PqIMKJgbuy8Cg7as481BXw-jLZjBZRNM-T43InbPJdk9QIXjB-j1uZeHOA8oaEZH7rpe0R9uidr6c06Et2B9GEbNsBA?purpose=inline)

**2. Pandas**

Used for data cleaning, manipulation, analysis, and working with tabular datasets.

```
pip install pandas
```

[File:Created with Matplotlib-logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/f7SYK49XGCQ5xOP2XJG7ss0N4Us_RnlxM2dBGcQEuKTY_4Pm83gm74cpOhPbtqIQO93Ocfi2Q8Uhkyu8IVVHQNtTxwfszBvg18F_PnOJsptJXfbGg4ANR_YNEJ1E4DY17Nff6ZDhtslLTKGRbkzCDpkCqYdshAf0Xs1ssHqNA8o?purpose=inline)

**3. Matplotlib**

Used to create charts and data visualizations.

```
pip install matplotlib
```

[Classroom-techcertify](https://images.openai.com/static-rsc-4/b-7Z415XSWg2AbgvIXMiCZHSwQDtTM2BSqEXHitmXcPRejAZMyCCSA0agCAjHTAsYuiLk_cK5394DpRVNf9WQ5uLgvy0Pa045_3BowBFsYCp-I1IrvjUG5Sv34XvR5e9nxG2ko9OTwDEs79fwpBN0JQ1OFHJ956Emod0KAXc8sk?purpose=inline)

**4. Seaborn**

Used for statistical data visualization.

```
pip install seaborn
```

### **A. Installing Packages Using pip**

`pip` is Python's package installer.

**Syntax:**

```
pip install package_name
```

Examples:

```
pip install pandas
pip install numpy
pip install matplotlib
pip install seaborn
```

### **B. Importing Packages**

After installation, import the package into your Python program.

```
import pandas as pdimport numpy as npimport matplotlib.pyplot as pltimport seaborn as sns
```

### **C. Practical Example Using NumPy**

```
import numpy as npsales = np.array([10000, 20000, 30000, 40000])print("Total Sales:", np.sum(sales))print("Average Sales:", np.mean(sales))print("Maximum Sales:", np.max(sales))
```

**Output:**

```
Total Sales: 100000
Average Sales: 25000.0
Maximum Sales: 40000
```

### **D. Practical Example Using Pandas**

```
import pandas as pddata = {    "Product": ["Laptop", "Mobile", "Tablet"],    "Sales": [50000, 30000, 20000]}df = pd.DataFrame(data)print(df)
```

**Output:**

| Product | Sales |
| ------- | ----- |
| Laptop  | 50000 |
| Mobile  | 30000 |
| Tablet  | 20000 |

### **Module vs Package vs Library**

| Term    | Meaning                               | Example       |
| ------- | ------------------------------------- | ------------- |
| Module  | A Python code file                    | `math`, `csv` |
| Package | Organized collection of modules       | `email`       |
| Library | Reusable code collection or ecosystem | Pandas, NumPy |

These terms are sometimes used informally with overlapping meanings. For practical learning, focus on how to install, import, and use them.

**Remember:** Packages extend Python's capabilities and make data analysis easier.

# **7. Virtual Environments**

### **What is a Virtual Environment?**

A virtual environment is an isolated Python environment used to manage packages and dependencies for a particular project.

It allows different projects to use different package versions without interfering with one another.

### **Why Do We Need Virtual Environments?**

Suppose you have two projects:

**Project A**

- Pandas version 2.x
- NumPy version 1.x

**Project B**

\- Different package versions required.

Without isolated environments, package installations and upgrades can create compatibility problems.

Virtual environments solve this problem.

### **A. Creating a Virtual Environment**

Python provides the built-in `venv` module.

**Syntax:**

```
python -m venv environment_name
```

Example:

```
python -m venv analytics_env
```

This creates a folder named `analytics_env`.

### **B. Activating a Virtual Environment**

**Windows CMD:**

```
analytics_env\Scripts\activate
```

**Windows PowerShell:**

```
.\analytics_env\Scripts\Activate.ps1
```

**Mac/Linux:**

```
source analytics_env/bin/activate
```

After activation, the environment name usually appears in the terminal.

Example:

```
(analytics_env)
```

### **C. Installing Packages Inside the Environment**

```
pip install pandas
pip install numpy
pip install matplotlib
```

These packages are installed in the active environment.

### **D. Checking Installed Packages**

```
pip list
```

Displays the installed packages and their versions.

### **E. Saving Dependencies**

Use:

```
pip freeze > requirements.txt
```

This creates a file containing installed package versions.

Example:

```
numpy==...
pandas==...
matplotlib==...
```

The exact versions depend on your environment.

### **F. Installing Dependencies from requirements.txt**

```
pip install -r requirements.txt
```

This installs the packages listed in the file.

### **G. Deactivating a Virtual Environment**

```
deactivate
```

This exits the active virtual environment.

### **Complete Virtual Environment Workflow**

**Create Project**

**Create Virtual Environment**

python -m venv analytics_env

**Activate Environment**

**Install Packages**

pandas, numpy, matplotlib

**Run Analytics Project**

**Best Practice:** Keep your virtual environment separate for each project and do not commit the environment folder to Git. Keep `requirements.txt` so the project dependencies can be recreated.

# **8. Analytics-Oriented Coding Exercises**

This is the most important part of Day 21.

The goal is to combine Python fundamentals with practical business data analysis.

## **Exercise 1 — Basic Sales Analysis**

**Business Scenario:**

An e-commerce company wants to calculate total sales, average sales, highest sales, and lowest sales.

**Dataset:**

```
sales = [15000, 25000, 30000, 45000, 60000, 75000]
```

**Solution:**

```
sales = [15000, 25000, 30000, 45000, 60000, 75000]total_sales = sum(sales)average_sales = sum(sales) / len(sales)maximum_sales = max(sales)minimum_sales = min(sales)print("Total Sales:", total_sales)print("Average Sales:", average_sales)print("Maximum Sales:", maximum_sales)print("Minimum Sales:", minimum_sales)
```

**Output:**

```
Total Sales: 250000
Average Sales: 41666.67
Maximum Sales: 75000
Minimum Sales: 15000
```

**Business Insight:**

The company generated ₹2,50,000 in total sales, with average sales of approximately ₹41,666.67 per transaction.

## **Exercise 2 — Sales Performance Classification**

**Business Scenario:**

A company wants to classify each sales transaction into performance categories.

Rules:

- Sales >= ₹50,000 → High
- Sales >= ₹20,000 → Medium
- Otherwise → Low

**Solution:**

```
sales = [15000, 60000, 25000, 80000, 10000]for amount in sales:    if amount >= 50000:        print(amount, "High")    elif amount >= 20000:        print(amount, "Medium")    else:        print(amount, "Low")
```

**Output:**

```
15000 Low
60000 High
25000 Medium
80000 High
10000 Low
```

**Business Insight:**

This classification helps management identify high-value transactions and low-performing sales.

## **Exercise 3 — Customer Segmentation**

**Business Scenario:**

An e-commerce company wants to classify customers based on their total purchase amount.

Rules:

- Purchase >= ₹50,000 → Premium Customer
- Purchase >= ₹20,000 → Regular Customer
- Otherwise → Basic Customer

**Solution:**

```
customers = {    "Rahul": 60000,    "Priya": 35000,    "Amit": 10000,    "Neha": 80000}for name, purchase in customers.items():    if purchase >= 50000:        category = "Premium Customer"    elif purchase >= 20000:        category = "Regular Customer"    else:        category = "Basic Customer"    print(name, ":", category)
```

**Output:**

```
Rahul : Premium Customer
Priya : Regular Customer
Amit : Basic Customer
Neha : Premium Customer
```

**Business Insight:**

The company can use customer segmentation to design loyalty programs, targeted offers, and marketing campaigns.

## **Exercise 4 — Read and Analyze a CSV File**

**Business Scenario:**

A company receives its sales report in CSV format and wants to calculate the total revenue and profit.

**CSV File: sales.csv**

```
Order_ID,Product,Sales,Cost
101,Laptop,50000,42000
102,Mobile,30000,25000
103,Tablet,20000,17000
104,Laptop,60000,50000
```

**Solution:**

```
import pandas as pddf = pd.read_csv("sales.csv")df["Profit"] = df["Sales"] - df["Cost"]total_sales = df["Sales"].sum()total_profit = df["Profit"].sum()average_sales = df["Sales"].mean()print("Sales Report")print("Total Sales:", total_sales)print("Total Profit:", total_profit)print("Average Sales:", average_sales)print(df)
```

**Output:**

```
Sales Report

Total Sales: 160000
Total Profit: 26000
Average Sales: 40000
```

**Business Insight:**

The company generated ₹1,60,000 revenue and ₹26,000 profit from four transactions.

## **Exercise 5 — Identify High-Value Transactions**

**Business Scenario:**

Management wants to identify transactions with sales greater than ₹40,000.

**Solution:**

```
import pandas as pddf = pd.read_csv("sales.csv")high_sales = df[df["Sales"] > 40000]print(high_sales)
```

**Output:**

| Order_ID | Product | Sales | Cost  |
| -------- | ------- | ----- | ----- |
| 101      | Laptop  | 50000 | 42000 |
| 104      | Laptop  | 60000 | 50000 |

**Business Insight:**

The company can identify high-value transactions and understand which products contribute significantly to revenue.

## **Exercise 6 — Handle Missing Data**

**Business Scenario:**

A dataset contains missing sales values.

The analyst needs to identify and handle them.

**Example Dataset:**

```
import pandas as pddata = {    "Product": ["Laptop", "Mobile", "Tablet", "Monitor"],    "Sales": [50000, None, 20000, None]}df = pd.DataFrame(data)print("Missing Values:")print(df.isnull().sum())
```

**Output:**

```
Product    0
Sales      2
```

Fill missing values with zero if the business rules justify treating missing sales as zero:

```
df["Sales"] = df["Sales"].fillna(0)print(df)
```

**Output:**

| Product | Sales |
| ------- | ----- |
| Laptop  | 50000 |
| Mobile  | 0     |
| Tablet  | 20000 |
| Monitor | 0     |

**Business Insight:**

Missing values should be investigated before replacement. Zero is appropriate only when missing means no sales, not when the value is unknown.

## **Exercise 7 — Generate a Business Summary**

**Business Scenario:**

Create an automated report containing key sales metrics.

```
import pandas as pddf = pd.read_csv("sales.csv")df["Profit"] = df["Sales"] - df["Cost"]summary = {    "Total Sales": df["Sales"].sum(),    "Total Profit": df["Profit"].sum(),    "Average Sales": df["Sales"].mean(),    "Maximum Sales": df["Sales"].max(),    "Minimum Sales": df["Sales"].min(),    "Total Orders": df["Order_ID"].nunique()}for metric, value in summary.items():    print(metric, ":", round(value, 2))
```

**Output:**

```
Total Sales : 160000
Total Profit : 26000
Average Sales : 40000.0
Maximum Sales : 60000
Minimum Sales : 20000
Total Orders : 4
```

This is a simple example of automated business reporting using Python.

# **9. Important Python Commands Cheat Sheet**

### **A. File Handling**

| Command       | Purpose                       |
| ------------- | ----------------------------- |
| `open()`      | Open a file                   |
| `read()`      | Read file content             |
| `write()`     | Write content                 |
| `close()`     | Close a file                  |
| `with open()` | Safely manage file operations |

### **B. CSV Handling**

| Command            | Purpose                  |
| ------------------ | ------------------------ |
| `import csv`       | Import CSV module        |
| `csv.reader()`     | Read CSV records         |
| `csv.writer()`     | Write CSV records        |
| `csv.DictReader()` | Read CSV as dictionaries |
| `pd.read_csv()`    | Read CSV using Pandas    |
| `df.to_csv()`      | Export DataFrame to CSV  |

### **C. Modules and Packages**

| Command               | Purpose                  |
| --------------------- | ------------------------ |
| `import math`         | Import math module       |
| `import statistics`   | Import statistics module |
| `import pandas as pd` | Import Pandas            |
| `import numpy as np`  | Import NumPy             |
| `pip install pandas`  | Install Pandas           |
| `pip list`            | Show installed packages  |
| `pip freeze`          | Show package versions    |

### **D. Virtual Environment**

| Command                           | Purpose                 |
| --------------------------------- | ----------------------- |
| `python -m venv env`              | Create environment      |
| `env\Scripts\activate`            | Activate on Windows CMD |
| `deactivate`                      | Deactivate environment  |
| `pip freeze > requirements.txt`   | Save dependencies       |
| `pip install -r requirements.txt` | Install dependencies    |

# **10. Important Interview Questions**

**Q1. What is exception handling in Python?**

Exception handling is a technique for managing runtime errors using `try`, `except`, `else`, and `finally`.

**Q2. What is the difference between an error and an exception?**

An error is a general term for a problem in a program. An exception is a runtime event that Python can raise and that can often be handled using exception handling.

**Q3. What is the difference between&#x20;**`w`**&#x20;and&#x20;**`a`**&#x20;file modes?**

- `w`: Writes content and overwrites existing content.
- `a`: Adds content to the end of an existing file.

**Q4. What is the advantage of using&#x20;**`with open()`**?**

It automatically closes the file after the operation completes, even if an exception occurs.

**Q5. What is CSV?**

CSV is a Comma-Separated Values format used to store tabular data.

**Q6. What is the difference between the CSV module and Pandas?**

- CSV module: Provides basic CSV reading and writing.
- Pandas: Provides advanced data analysis, cleaning, filtering, and manipulation.

**Q7. What is a Python module?**

A module is a Python file containing reusable code.

**Q8. What is a Python package?**

A package organizes related Python modules into a collection.

**Q9. What is pip?**

Pip is Python's package installer used to install and manage external packages.

**Q10. What is a virtual environment?**

A virtual environment is an isolated Python environment used to manage project-specific packages and dependencies.

**Q11. What is the difference between NumPy and Pandas?**

- NumPy focuses on numerical computing and arrays.
- Pandas focuses on tabular data manipulation and analysis.

**Q12. Why is Pandas important for Data Analysts?**

Pandas simplifies reading, cleaning, filtering, transforming, and summarizing datasets.

# **11. Day 21 Practice Exercises**

Try these exercises independently using Jupyter Notebook.

**Day 21 Practice Checklist**

0/8 completed

**Exercise 1.** Write a program using try-except to handle division by zero.

Hint: Use ZeroDivisionError.

**Exercise 2.** Create a text file and write a monthly sales report into it.

Hint: Use with open() and write().

**Exercise 3.** Read a CSV file containing customer details using csv.DictReader().

Hint: Access the values using column names.

**Exercise 4.** Read a sales CSV file using Pandas and display the first five records.

Hint: Use pd.read_csv() and df.head().

**Exercise 5.** Calculate total sales, average sales, maximum sales, and minimum sales using Pandas.

Hint: Use sum(), mean(), max(), and min().

**Exercise 6.** Create a function to calculate profit and use exception handling to validate negative sales or costs.

Hint: Combine def, return, raise, and try-except.

**Exercise 7.** Install Pandas and NumPy inside a new virtual environment.

Hint: Use python -m venv and pip install.

**Exercise 8.** Create a business summary showing revenue, profit, average order value, and order count from a CSV dataset.

Hint: Use Pandas aggregation functions.

Reset checklist

# **12. Key Takeaways**

## **Day 21 — What You Should Remember**

**1. Exception Handling**

Use `try`, `except`, `else`, `finally`, and `raise` to handle unexpected situations.

**2. File Handling**

Learn to read, write, append, and manage files using Python.

**3. CSV**

Understand how to import and export tabular business data using the CSV module and Pandas.

**4. Modules**

Modules contain reusable Python code and can be imported when required.

**5. Packages**

Packages provide additional capabilities for data processing, numerical calculations, and visualization.

**6. Virtual Environments**

Keep project dependencies isolated and manageable.

**7. Analytics-Oriented Exercises**

Apply Python concepts to real-world business problems such as sales analysis, customer segmentation, data validation, and automated reporting.

## **Final Learning Outcome**

By completing Day 21, you should be able to:

- Handle common Python runtime errors.
- Read and write files.
- Import and export CSV datasets.
- Use Python modules and packages.
- Create and manage virtual environments.
- Perform basic business data analysis.
- Generate simple analytical summaries using Python.

**Most Important Workflow to Remember**

**IMPORT BUSINESS DATA**

**HANDLE ERRORS**

**READ & CLEAN DATA**

**PERFORM CALCULATIONS**

**ANALYZE BUSINESS METRICS**

GENERATE INSIGHTS

## **13. Completion of Phase 5 — Python Foundations**

You have now completed the three-day Python Foundations phase.

| Day    | Topics            | Expected Skill                                                |
| ------ | ----------------- | ------------------------------------------------------------- |
| Day 19 | Python Basics     | Understand Python syntax and data types                       |
| Day 20 | Logic & Functions | Write conditions, loops, and reusable functions               |
| Day 21 | Practical Python  | Work with files, CSV data, packages, and analytical exercises |

### **What comes next?**

Your next step should be moving from basic Python programming into actual data analysis.

**Recommended next phase: Python for Data Analysis**

- NumPy arrays and numerical operations.
- Pandas Series and DataFrames.
- Reading Excel and CSV datasets.
- Data inspection and exploration.
- Data cleaning and missing values.
- Filtering, sorting, and grouping.
- Aggregations and basic statistical analysis.

The focus should remain on using Python to answer business questions, analyze datasets, and generate insights—not on learning advanced software-development concepts unnecessarily.
