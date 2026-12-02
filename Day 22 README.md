# **PHASE 6 — NUMPY + PANDAS (Days 22–25)**

## **Day 22 — NumPy for Data Analytics**

Day 22 Learning Notes

## **1. Introduction to NumPy**

**NumPy (Numerical Python)** is a Python library used for numerical computing and working with arrays.

It allows data analysts to perform mathematical and statistical calculations efficiently on large amounts of numerical data.

In regular Python, we often use lists to store multiple values. NumPy provides a special data structure called an **array**, which is generally faster and more efficient for numerical operations.

**Why do data analysts use NumPy?**

- Perform calculations on large datasets.
- Work with one-dimensional and multidimensional data.
- Calculate mean, median, standard deviation, and other statistics.
- Perform mathematical operations without writing repetitive loops.
- Prepare numerical data for analysis and visualization.
- Support libraries such as Pandas, Matplotlib, and Scikit-learn.

**Install NumPy:**

```
pip install numpy
```

**Import NumPy:**

```
import numpy as np
```

`np` is the commonly used alias for NumPy.

## **2. Arrays**

An **array** is a collection of elements stored in a structured format.

NumPy arrays are useful for storing and performing calculations on numerical data.

### **Creating a NumPy array**

```
import numpy as npsales = np.array([1000, 2000, 3000, 4000, 5000])print(sales)
```

Output:

```
[1000 2000 3000 4000 5000]
```

### **Python List vs NumPy Array**

```
# Python listsales_list = [1000, 2000, 3000]# NumPy arraysales_array = np.array([1000, 2000, 3000])
```

**Difference:**

| Python List                                     | NumPy Array                                |
| ----------------------------------------------- | ------------------------------------------ |
| General-purpose collection                      | Designed for numerical computing           |
| Can contain mixed data types                    | Usually contains elements of one data type |
| Mathematical operations often require loops     | Supports direct element-wise operations    |
| Less efficient for large numerical calculations | Generally more memory-efficient and faster |

### **Practical example: Increase sales by 10%**

Using a Python list:

```
sales = [1000, 2000, 3000]new_sales = []for amount in sales:    new_sales.append(amount * 1.10)print(new_sales)
```

Using NumPy:

```
sales = np.array([1000, 2000, 3000])new_sales = sales * 1.10print(new_sales)
```

Output:

```
[1100. 2200. 3300.]
```

**Business application:** An analyst can calculate revised sales after applying a price increase or discount to thousands of transactions.

**Remember:** Use `np.array()` to convert a Python list into a NumPy array.

## **3. Dimensions**

A NumPy array can have one or multiple dimensions.

A dimension represents the number of axes in an array.

### **Types of arrays**

**A. 0-D Array (Scalar)**

Contains a single value.

```
a = np.array(50)print(a)print(a.ndim)
```

Output:

```
50
0
```

**B. 1-D Array**

Contains values in a single sequence.

```
sales = np.array([1000, 2000, 3000, 4000])print(sales)print(sales.ndim)
```

Output:

```
[1000 2000 3000 4000]
1
```

**C. 2-D Array**

Contains rows and columns, similar to a spreadsheet table.

```
sales = np.array([    [1000, 2000, 3000],    [4000, 5000, 6000]])print(sales)print(sales.ndim)
```

Output:

```
[[1000 2000 3000]
 [4000 5000 6000]]
2
```

**D. 3-D Array**

Contains multiple 2-D arrays.

```
sales = np.array([    [[100, 200], [300, 400]],    [[500, 600], [700, 800]]])print(sales.ndim)
```

Output:

```
3
```

### **Quick comparison**

**0-D — Scalar**

One single value

**1-D — Array**

One sequence of values

**2-D — Matrix**

Rows and columns

**Business application:** A 1-D array can represent monthly sales, while a 2-D array can represent sales across multiple products and months.

**Remember:** Use `.ndim` to find the number of dimensions.

## **4. Shape**

The **shape** of an array tells us how many elements exist along each dimension.

Use:

```
array.shape
```

### **Example 1: 1-D array**

```
sales = np.array([1000, 2000, 3000, 4000])print(sales.shape)
```

Output:

```
(4,)
```

This means the array contains 4 elements.

### **Example 2: 2-D array**

```
sales = np.array([    [1000, 2000, 3000],    [4000, 5000, 6000]])print(sales.shape)
```

Output:

```
(2, 3)
```

This means:

- 2 rows
- 3 columns

### **Useful array attributes**

| Attribute | Purpose                          |
| --------- | -------------------------------- |
| `.ndim`   | Returns number of dimensions     |
| `.shape`  | Returns dimensions of the array  |
| `.size`   | Returns total number of elements |
| `.dtype`  | Returns data type of elements    |

Example:

```
data = np.array([    [10, 20, 30],    [40, 50, 60]])print(data.ndim)   # 2print(data.shape)  # (2, 3)print(data.size)   # 6print(data.dtype)  # int64 (may vary)
```

**Business application:** Before analyzing a dataset, analysts check its shape to understand how many records and columns it contains.

**Remember:** `.shape` gives the structure, while `.size` gives the total number of elements.

## **5. Indexing**

**Indexing** means accessing a particular element from an array using its position.

NumPy uses zero-based indexing, which means the first element starts at index `0`.

### **Example: 1-D array**

```
sales = np.array([1000, 2000, 3000, 4000, 5000])print(sales[0])print(sales[2])print(sales[-1])
```

Output:

```
1000
3000
5000
```

- `sales[0]` → First element
- `sales[2]` → Third element
- `sales[-1]` → Last element

### **Indexing in a 2-D array**

```
sales = np.array([    [1000, 2000, 3000],    [4000, 5000, 6000]])print(sales[0, 0])print(sales[1, 2])
```

Output:

```
1000
6000
```

Syntax:

```
array[row_index, column_index]
```

**Business example:** Suppose rows represent salespeople and columns represent January, February, and March sales. You can retrieve a specific salesperson's monthly sales using row and column indexing.

**Remember:** NumPy indexing starts from `0`.

## **6. Slicing**

**Slicing** means extracting a portion of an array.

Syntax:

```
array[start:stop:step]
```

- `start`: Starting index (included).
- `stop`: Ending index (excluded).
- `step`: Number of positions to skip.

### **Example 1: Basic slicing**

```
sales = np.array([1000, 2000, 3000, 4000, 5000])print(sales[1:4])
```

Output:

```
[2000 3000 4000]
```

### **Example 2: From the beginning**

```
print(sales[:3])
```

Output:

```
[1000 2000 3000]
```

### **Example 3: From a position to the end**

```
print(sales[2:])
```

Output:

```
[3000 4000 5000]
```

### **Example 4: Using step**

```
print(sales[::2])
```

Output:

```
[1000 3000 5000]
```

### **Slicing in 2-D arrays**

```
sales = np.array([    [1000, 2000, 3000],    [4000, 5000, 6000],    [7000, 8000, 9000]])print(sales[0:2, 1:3])
```

Output:

```
[[2000 3000]
 [5000 6000]]
```

This extracts:

- First two rows
- Second and third columns

**Business application:** Extract sales for selected months, selected products, or selected groups of records.

**Remember:** The stop index is excluded from the result.

## **7. Vectorization**

**Vectorization** means performing operations on an entire NumPy array without writing an explicit Python loop.

It makes numerical code shorter and generally faster, especially for large datasets.

### **Without vectorization**

```
sales = [1000, 2000, 3000, 4000]new_sales = []for amount in sales:    new_sales.append(amount * 2)print(new_sales)
```

### **With vectorization**

```
sales = np.array([1000, 2000, 3000, 4000])new_sales = sales * 2print(new_sales)
```

Output:

```
[2000 4000 6000 8000]
```

### **Practical business example: Calculate GST**

Suppose an electronics company has product prices and wants to calculate prices after adding 18% GST.

```
prices = np.array([10000, 20000, 30000, 40000])gst = prices * 0.18final_price = prices + gstprint(final_price)
```

Output:

```
[11800. 23600. 35400. 47200.]
```

**Benefits of vectorization:**

- Less code.
- Faster numerical calculations in many cases.
- Easier data processing.
- Avoids repetitive loops for element-wise operations.

**Remember:** NumPy performs operations on arrays element by element.

## **8. Mathematical Operations**

NumPy provides built-in mathematical operations that can be applied directly to arrays.

### **A. Addition**

```
sales = np.array([1000, 2000, 3000])print(sales + 500)
```

Output:

```
[1500 2500 3500]
```

### **B. Subtraction**

```
sales = np.array([1000, 2000, 3000])print(sales - 200)
```

Output:

```
[ 800 1800 2800]
```

### **C. Multiplication**

```
sales = np.array([1000, 2000, 3000])print(sales * 2)
```

Output:

```
[2000 4000 6000]
```

### **D. Division**

```
sales = np.array([1000, 2000, 3000])print(sales / 2)
```

Output:

```
[ 500. 1000. 1500.]
```

### **E. Power**

```
numbers = np.array([2, 3, 4])print(numbers ** 2)
```

Output:

```
[ 4  9 16]
```

### **F. Square root**

```
numbers = np.array([16, 25, 36])print(np.sqrt(numbers))
```

Output:

```
[4. 5. 6.]
```

### **G. Maximum and Minimum**

```
sales = np.array([1000, 2500, 1800, 4000])print(np.max(sales))print(np.min(sales))
```

Output:

```
4000
1000
```

### **H. Conditional filtering**

You can also filter values using conditions.

```
sales = np.array([1000, 2500, 1800, 4000, 5000])high_sales = sales[sales > 2000]print(high_sales)
```

Output:

```
[2500 4000 5000]
```

**Business application:** Find transactions above ₹2,000, calculate discounts, increase product prices, and compare sales figures.

**Remember:** Mathematical operations can be applied directly to NumPy arrays.

## **9. Statistical Operations**

NumPy provides statistical functions that help analysts summarize numerical data.

Let's use the following sales data:

```
sales = np.array([1000, 2000, 3000, 4000, 5000])
```

### **A. Sum**

Calculates the total of all values.

```
print(np.sum(sales))
```

Output:

```
15000
```

### **B. Mean**

Calculates the average value.

```
print(np.mean(sales))
```

Output:

```
3000.0
```

Formula:

\\[ Mean = \frac{\text{Sum of values}}{\text{Number of values}} \\]

### **C. Median**

Returns the middle value after sorting the data.

```
print(np.median(sales))
```

Output:

```
3000.0
```

### **D. Minimum**

Returns the smallest value.

```
print(np.min(sales))
```

Output:

```
1000
```

### **E. Maximum**

Returns the largest value.

```
print(np.max(sales))
```

Output:

```
5000
```

### **F. Standard Deviation**

Measures how spread out the values are around the mean.

```
print(np.std(sales))
```

Output:

```
1414.21
```

### **G. Variance**

Measures the average squared deviation from the mean.

```
print(np.var(sales))
```

Output:

```
2000000.0
```

### **H. Percentile**

Returns the value below which a given percentage of observations falls.

```
print(np.percentile(sales, 25))print(np.percentile(sales, 50))print(np.percentile(sales, 75))
```

These calculate the 25th, 50th, and 75th percentiles.

### **Statistical functions quick reference**

| Function          | Purpose            |
| ----------------- | ------------------ |
| `np.sum()`        | Total              |
| `np.mean()`       | Average            |
| `np.median()`     | Middle value       |
| `np.min()`        | Minimum            |
| `np.max()`        | Maximum            |
| `np.std()`        | Standard deviation |
| `np.var()`        | Variance           |
| `np.percentile()` | Percentile         |
| `np.corrcoef()`   | Correlation matrix |

**Important: Population vs Sample Standard Deviation**

NumPy's default `np.std()` calculates population standard deviation (`ddof=0`).

For sample standard deviation, use:

```
np.std(sales, ddof=1)
```

Similarly, sample variance:

```
np.var(sales, ddof=1)
```

This distinction matters when analyzing a sample of a larger population.

**Business application:** A sales analyst can calculate average sales, identify unusually high or low transactions, and understand how consistent sales performance is.

## **10. Practical Business Example — Electronics Sales Analysis**

Let's analyze sales data for an electronics company.

```
import numpy as npsales = np.array([12000, 15000, 18000, 10000, 25000, 30000, 22000])# Total salestotal_sales = np.sum(sales)# Average salesaverage_sales = np.mean(sales)# Highest saleshighest_sales = np.max(sales)# Lowest saleslowest_sales = np.min(sales)# Median salesmedian_sales = np.median(sales)# Standard deviationsales_std = np.std(sales)# Transactions above averageabove_average = sales[sales > average_sales]print("Total Sales:", total_sales)print("Average Sales:", average_sales)print("Highest Sales:", highest_sales)print("Lowest Sales:", lowest_sales)print("Median Sales:", median_sales)
```

### **Expected business interpretation**

- Total sales show overall revenue.
- Average sales show typical transaction size.
- Highest and lowest sales identify extremes.
- Median sales provide a middle-value reference.
- Standard deviation helps understand sales variation.
- Above-average transactions identify higher-value purchases.

This is a basic example of how NumPy supports business analysis.

## **11. Important NumPy Commands — Quick Revision**

| Command           | Meaning              | Example                    |
| ----------------- | -------------------- | -------------------------- |
| `np.array()`      | Create an array      | `np.array([1,2,3])`        |
| `.ndim`           | Number of dimensions | `sales.ndim`               |
| `.shape`          | Array shape          | `sales.shape`              |
| `.size`           | Total elements       | `sales.size`               |
| `.dtype`          | Data type            | `sales.dtype`              |
| `np.sum()`        | Total                | `np.sum(sales)`            |
| `np.mean()`       | Average              | `np.mean(sales)`           |
| `np.median()`     | Median               | `np.median(sales)`         |
| `np.std()`        | Standard deviation   | `np.std(sales)`            |
| `np.var()`        | Variance             | `np.var(sales)`            |
| `np.max()`        | Maximum              | `np.max(sales)`            |
| `np.min()`        | Minimum              | `np.min(sales)`            |
| `np.sqrt()`       | Square root          | `np.sqrt(sales)`           |
| `np.percentile()` | Percentile           | `np.percentile(sales, 75)` |

## **12. NumPy Practice Exercises**

Try these exercises using your own Python environment or Jupyter Notebook.

**Day 22 Practice Checklist**

0/10 completed

Create a NumPy array containing 10 daily sales values.

Find the total and average sales.

Find the maximum and minimum sales.

Create a 2-D array containing sales for 3 products across 4 months.

Display the shape, dimensions, and total number of elements.

Extract the sales values of the first two products using slicing.

Increase all sales values by 15% using vectorization.

Find all transactions greater than ₹5,000.

Calculate median, variance, and standard deviation.

Calculate the 25th, 50th, and 75th percentiles.

Reset checklist

## **13. Interview Questions — NumPy**

**1. What is NumPy?**

NumPy is a Python library used for numerical computing and array-based operations.

**2. What is an array?**

An array is a structured collection of elements that supports efficient numerical operations.

**3. What is the difference between a Python list and a NumPy array?**

Lists are general-purpose collections, while NumPy arrays are optimized for numerical calculations.

**4. What is the difference between&#x20;**`ndim`**&#x20;and&#x20;**`shape`**?**

- `ndim` returns the number of dimensions.
- `shape` returns the size of the array along each dimension.

**5. What is indexing?**

Accessing an element using its position.

**6. What is slicing?**

Extracting a portion of an array.

**7. What is vectorization?**

Performing operations on entire arrays without explicitly writing loops.

**8. What is the difference between mean and median?**

Mean is the average, while median is the middle value in sorted data.

**9. What does&#x20;**`np.std()`**&#x20;calculate?**

Standard deviation, which measures the spread of values around the mean.

**10. What is the difference between&#x20;**`np.std()`**&#x20;and&#x20;**`np.var()`**?**

Standard deviation is the square root of variance.

## **14. Key Takeaways**

By the end of Day 22, you should understand:

- How to create NumPy arrays.
- The difference between 0-D, 1-D, 2-D, and 3-D arrays.
- How to check array dimensions and shape.
- How to access elements using indexing.
- How to extract data using slicing.
- How vectorization simplifies numerical calculations.
- How to perform mathematical operations on arrays.
- How to calculate statistical measures using NumPy.

**Most important concept:** NumPy helps data analysts process numerical data efficiently and perform calculations across entire datasets without repeatedly writing loops.

## **15. Day 22 Learning Outcome**

## **You can now use NumPy for basic numerical analysis.**

You should be able to take numerical sales data, organize it into arrays, perform calculations, and generate basic statistical summaries.

**Next: Day 23 — Pandas Basics**

- Introduction to Pandas
- Series
- DataFrames
- Creating DataFrames
- Reading CSV and Excel files
- Viewing and inspecting data
- Selecting columns and rows

**Connection between NumPy and Pandas:** NumPy is especially useful for numerical arrays and calculations. Pandas builds on numerical computing concepts and provides convenient tools for working with structured, table-like business datasets.
