# **PHASE 5 — PYTHON FOUNDATIONS (Days 19–21)**

# **Day 20 — Logic & Functions in Python**

DETAILED STUDY NOTES | PYTHON FOR DATA ANALYTICS

## **1. Introduction to Logic & Functions**

In Python, logic and functions help us control program execution, automate repetitive tasks, and perform calculations efficiently.

As a Data Analyst, you use these concepts to:

- Analyze business conditions.
- Categorize sales performance.
- Process multiple records.
- Automate repetitive calculations.
- Create reusable code.
- Filter and transform datasets.
- Perform data analysis efficiently.

**Example:** Suppose an e-commerce company wants to categorize sales:

- Sales above ₹50,000 → High Performance
- Sales between ₹20,000 and ₹50,000 → Medium Performance
- Sales below ₹20,000 → Low Performance

Python conditions can automatically categorize each transaction.

# **2. if / elif / else Statements**

### **What is an if statement?**

The `if` statement is used to execute a block of code when a particular condition is True.

Python uses conditional statements to make decisions.

### **A. if Statement**

**Syntax:**

```
if condition:    # Execute code
```

**Example:**

```
sales = 60000if sales > 50000:    print("High Sales")
```

**Output:**

```
High Sales
```

**Explanation:**

- Python checks whether sales are greater than 50,000.
- The condition is True.
- Therefore, it executes the print statement.

### **B. if-else Statement**

The `else` statement executes when the `if` condition is False.

**Syntax:**

```
if condition:    # If condition is Trueelse:    # If condition is False
```

**Example:**

```
sales = 30000if sales > 50000:    print("High Sales")else:    print("Low Sales")
```

**Output:**

```
Low Sales
```

### **C. if-elif-else Statement**

`elif` means Else If.

It is used when we need to check multiple conditions.

**Syntax:**

```
if condition1:    # Code 1elif condition2:    # Code 2elif condition3:    # Code 3else:    # Default code
```

**Example: Sales Performance Classification**

```
sales = 45000if sales >= 50000:    print("High Performance")elif sales >= 20000:    print("Medium Performance")else:    print("Low Performance")
```

**Output:**

```
Medium Performance
```

### **D. Nested if Statement**

A nested if means placing an `if` statement inside another `if` statement.

**Example:**

```
sales = 60000profit = 12000if sales >= 50000:    if profit >= 10000:        print("Excellent Performance")    else:        print("Good Sales but Low Profit")else:    print("Sales Target Not Achieved")
```

**Output:**

```
Excellent Performance
```

### **E. Comparison Operators**

Comparison operators are used to compare two values.

| Operator | Meaning                  | Example  |
| -------- | ------------------------ | -------- |
| `==`     | Equal to                 | `a == b` |
| `!=`     | Not equal to             | `a != b` |
| `>`      | Greater than             | `a > b`  |
| `<`      | Less than                | `a < b`  |
| `>=`     | Greater than or equal to | `a >= b` |
| `<=`     | Less than or equal to    | `a <= b` |

### **F. Logical Operators**

Logical operators combine multiple conditions.

| Operator | Meaning                             | Example                           |
| -------- | ----------------------------------- | --------------------------------- |
| `and`    | Both conditions must be True        | `age > 18 and age < 60`           |
| `or`     | At least one condition must be True | `sales > 50000 or profit > 10000` |
| `not`    | Reverses the condition              | `not (sales > 50000)`             |

**Business Example:**

```
sales = 60000profit = 12000if sales >= 50000 and profit >= 10000:    print("Target Achieved")else:    print("Target Not Achieved")
```

**Output:**

```
Target Achieved
```

**Business Applications:**

- Sales performance classification.
- Customer segmentation.
- Employee performance evaluation.
- Loan eligibility checks.
- Product category classification.

**Remember:** Use `if`, `elif`, and `else` when your program needs to make decisions based on conditions.

# **3. for Loops**

### **What is a for loop?**

A `for` loop is used to execute a block of code repeatedly for each item in a sequence.

Sequences can include:

- Lists
- Tuples
- Strings
- Dictionaries
- Sets
- Ranges

**Example:** Suppose a company has 5 sales transactions. Instead of printing each transaction manually, we can use a for loop.

### **A. Basic for Loop**

**Syntax:**

```
for variable in sequence:    # Code to execute
```

**Example:**

```
sales = [10000, 20000, 30000, 40000, 50000]for amount in sales:    print(amount)
```

**Output:**

```
10000
20000
30000
40000
50000
```

### **B. for Loop with range()**

The `range()` function generates a sequence of numbers.

**Syntax:**

```
range(start, stop, step)
```

- Start: Starting number (default 0).
- Stop: Ending limit (excluded).
- Step: Difference between numbers (default 1).

**Example 1:**

```
for i in range(5):    print(i)
```

**Output:**

```
0
1
2
3
4
```

**Example 2:**

```
for i in range(1, 6):    print(i)
```

**Output:**

```
1
2
3
4
5
```

### **C. Calculating Total Sales Using for Loop**

```
sales = [10000, 20000, 30000, 40000]total = 0for amount in sales:    total = total + amountprint("Total Sales:", total)
```

**Output:**

```
Total Sales: 100000
```

**Explanation:**

1. Initially, total = 0.
2. First sales value is added.
3. The next sales value is added.
4. This continues until all values are processed.
5. The final result is 100000.

### **D. for Loop with if Statement**

We can combine loops with conditions.

**Example: Find High Sales Transactions**

```
sales = [10000, 60000, 25000, 80000, 15000]for amount in sales:    if amount > 50000:        print(amount)
```

**Output:**

```
60000
80000
```

### **E. for Loop with enumerate()**

`enumerate()` provides both the index and value of each item.

```
products = ["Laptop", "Mobile", "Tablet"]for index, product in enumerate(products):    print(index, product)
```

**Output:**

```
0 Laptop
1 Mobile
2 Tablet
```

### **F. Nested for Loop**

A nested loop means one loop inside another loop.

```
regions = ["North", "South"]products = ["Laptop", "Mobile"]for region in regions:    for product in products:        print(region, product)
```

**Output:**

```
North Laptop
North Mobile
South Laptop
South Mobile
```

**Business Applications:**

- Processing multiple sales records.
- Calculating total revenue.
- Finding high-performing products.
- Generating reports.
- Processing customer lists.

**Remember:** Use a `for` loop when you want to process each item in a collection or repeat an operation a known number of times.

# **4. while Loops**

### **What is a while loop?**

A `while` loop executes a block of code repeatedly as long as a condition remains True.

Unlike a for loop, a while loop depends on a condition rather than directly iterating over a sequence.

**Syntax:**

```
while condition:    # Code to execute
```

### **A. Basic while Loop**

```
count = 1while count <= 5:    print(count)    count += 1
```

**Output:**

```
1
2
3
4
5
```

**Explanation:**

1. count starts at 1.
2. Python checks whether count is less than or equal to 5.
3. If True, it prints the value.
4. `count += 1` increases the value by 1.
5. The loop stops when count becomes 6.

### **B. while Loop for Sales Processing**

```
sales = [10000, 20000, 30000]i = 0total = 0while i < len(sales):    total += sales[i]    i += 1print("Total Sales:", total)
```

**Output:**

```
Total Sales: 60000
```

### **C. break Statement**

The `break` statement stops a loop immediately.

```
for i in range(1, 10):    if i == 5:        break    print(i)
```

**Output:**

```
1
2
3
4
```

### **D. continue Statement**

The `continue` statement skips the current iteration and moves to the next iteration.

```
for i in range(1, 6):    if i == 3:        continue    print(i)
```

**Output:**

```
1
2
4
5
```

### **E. Infinite Loop**

An infinite loop occurs when the condition never becomes False.

Example:

```
while True:    print("Processing Data")
```

This keeps running until it is manually interrupted or terminated.

**Important:** Always ensure that the loop has a suitable stopping condition when using `while`.

### **for Loop vs while Loop**

| for Loop                         | while Loop                                         |
| -------------------------------- | -------------------------------------------------- |
| Iterates over a sequence         | Runs while a condition is True                     |
| Useful when iteration is known   | Useful when repetition depends on a condition      |
| Often used with lists and ranges | Often used with counters and conditions            |
| Automatically moves to next item | Requires manual condition updates when appropriate |

**Business Applications:**

- Repeatedly checking conditions.
- Processing records until a condition is met.
- Validating user input.
- Running repeated calculations.

**Remember:** Use `while` when the number of repetitions is not known in advance and depends on a condition.

# **5. Functions in Python**

### **What is a Function?**

A function is a reusable block of code that performs a specific task.

Instead of writing the same code repeatedly, we can create a function and call it whenever required.

**Example:** A company needs to calculate profit for different products.

Without a function, we might write the same calculation many times.

With a function, we write the logic once and reuse it.

### **A. Creating a Function**

Python uses the `def` keyword to define a function.

**Syntax:**

```
def function_name():    # Function body
```

**Example:**

```
def greet():    print("Welcome to Data Analytics")greet()
```

**Output:**

```
Welcome to Data Analytics
```

### **B. Function with Parameters**

Parameters allow us to pass information into a function.

**Syntax:**

```
def function_name(parameter1, parameter2):    # Function body
```

**Example:**

```
def calculate_profit(sales, cost):    profit = sales - cost    print("Profit:", profit)calculate_profit(50000, 30000)
```

**Output:**

```
Profit: 20000
```

### **C. Function with Multiple Parameters**

```
def calculate_total(price, quantity, discount):    total = (price * quantity) - discount    print("Final Amount:", total)calculate_total(1000, 5, 500)
```

**Output:**

```
Final Amount: 4500
```

### **D. Function with Default Parameters**

A default parameter has a predefined value that is used when the caller does not provide an argument.

```
def greet(name, country="India"):    print("Hello", name)    print("Country:", country)greet("Rahul")greet("Priya", "USA")
```

**Output:**

```
Hello Rahul
Country: India

Hello Priya
Country: USA
```

### **E. Function with Keyword Arguments**

Keyword arguments allow you to specify parameter names while calling a function.

```
def employee(name, salary):    print(name, salary)employee(salary=50000, name="Rahul")
```

**Output:**

```
Rahul 50000
```

### **F. Why Are Functions Important?**

- Code reusability.
- Reduces repetitive coding.
- Makes programs organized.
- Easier debugging.
- Improves readability.
- Makes complex analysis manageable.

**Business Applications:**

- Calculate employee salaries.
- Calculate product profit.
- Calculate monthly sales.
- Categorize customer purchases.
- Generate analytical summaries.

**Remember:** A function allows you to write code once and use it multiple times.

# **6. Parameters and Arguments**

Parameters and arguments are related to functions, but they are not exactly the same.

### **What are Parameters?**

Parameters are variables defined inside the function definition.

### **What are Arguments?**

Arguments are the actual values passed to a function when calling it.

**Example:**

```
def calculate_sales(amount, quantity):    total = amount * quantity    print(total)calculate_sales(500, 10)
```

Here:

- `amount` and `quantity` are parameters.
- `500` and `10` are arguments.

### **Types of Function Arguments**

**1. Positional Arguments**

Values are assigned according to their position.

```
def add(a, b):    print(a + b)add(10, 20)
```

Output:

```
30
```

**2. Keyword Arguments**

Values are assigned using parameter names.

```
def employee(name, age):    print(name, age)employee(age=25, name="Rahul")
```

**3. Default Arguments**

A parameter has a default value.

```
def tax(price, rate=10):    return price * rate / 100print(tax(1000))
```

Output:

```
100.0
```

\**4. Variable-Length Arguments (args)*

Used when we do not know how many positional arguments will be passed.

```
def total_sales(*sales):    print(sum(sales))total_sales(10000, 20000, 30000, 40000)
```

Output:

```
100000
```

\*\*5. Keyword Variable-Length Arguments (**kwargs)**

Used when we do not know how many keyword arguments will be passed.

```
def employee_details(**details):    print(details)employee_details(    name="Rahul",    age=25,    salary=50000)
```

Output:

```
{'name': 'Rahul', 'age': 25, 'salary': 50000}
```

### **Parameter vs Argument**

| Parameter           | Argument                    |
| ------------------- | --------------------------- |
| Defined in function | Passed during function call |
| Acts as a variable  | Provides the actual value   |
| Example: `a`, `b`   | Example: `10`, `20`         |

**Remember:** Parameters receive values; arguments provide values.

# **7. Return Values in Python**

### **What is a Return Value?**

The `return` statement sends a result from a function back to the place where the function was called.

Unlike `print()`, which displays a result, `return` allows us to store and reuse the result.

### **A. Function Using print()**

```
def add(a, b):    print(a + b)add(10, 20)
```

Output:

```
30
```

This displays the result but does not return it.

### **B. Function Using return**

```
def add(a, b):    return a + bresult = add(10, 20)print(result)
```

Output:

```
30
```

Now the result can be stored in a variable and reused.

### **C. Return Multiple Values**

Python allows a function to return multiple values.

```
def calculate(sales, cost):    profit = sales - cost    margin = profit / sales * 100    return profit, marginprofit, margin = calculate(50000, 30000)print("Profit:", profit)print("Profit Margin:", margin)
```

**Output:**

```
Profit: 20000
Profit Margin: 40.0
```

### **D. Return with Conditional Logic**

```
def sales_status(sales):    if sales >= 50000:        return "High"    elif sales >= 20000:        return "Medium"    else:        return "Low"status = sales_status(60000)print(status)
```

Output:

```
High
```

### **print() vs return**

| print()                                                 | return                         |
| ------------------------------------------------------- | ------------------------------ |
| Displays output                                         | Sends result back              |
| Mainly used for displaying information                  | Used to reuse results          |
| Does not provide the printed value as a function result | Provides a value to the caller |
| Does not stop the function by itself                    | Ends the function execution    |

**Business Applications:**

- Calculate profit and revenue.
- Return customer segments.
- Generate KPI values.
- Calculate percentages.
- Reuse analytical results in other functions.

**Remember:** Use `return` when you want to use the calculated result somewhere else in your program.

# **8. Lambda Functions**

### **What is a Lambda Function?**

A Lambda function is a small anonymous function that can contain only one expression.

It is used when we need a simple function without defining it using the `def` keyword.

### **Syntax**

```
lambda arguments: expression
```

### **A. Basic Lambda Example**

Using a normal function:

```
def square(x):    return x * xprint(square(5))
```

Using Lambda:

```
square = lambda x: x * xprint(square(5))
```

**Output:**

```
25
```

### **B. Lambda with Multiple Arguments**

```
add = lambda a, b: a + bprint(add(10, 20))
```

**Output:**

```
30
```

### **C. Lambda with Conditional Logic**

```
sales_status = lambda sales: "High" if sales >= 50000 else "Low"print(sales_status(60000))
```

**Output:**

```
High
```

### **D. Lambda with map()**

`map()` applies a function to every item in an iterable.

Example: Increase all sales values by 10%.

```
sales = [10000, 20000, 30000]updated_sales = list(map(lambda x: x * 1.10, sales))print(updated_sales)
```

**Output:**

```
[11000.0, 22000.0, 33000.0]
```

### **E. Lambda with filter()**

`filter()` selects items that satisfy a condition.

Example: Find sales above ₹20,000.

```
sales = [10000, 25000, 30000, 15000, 50000]high_sales = list(filter(lambda x: x > 20000, sales))print(high_sales)
```

**Output:**

```
[25000, 30000, 50000]
```

### **F. Lambda with sorted()**

Lambda can be used to customize sorting.

```
employees = [    ("Rahul", 50000),    ("Priya", 70000),    ("Amit", 40000)]result = sorted(employees, key=lambda x: x[1])print(result)
```

**Output:**

```
[('Amit', 40000), ('Rahul', 50000), ('Priya', 70000)]
```

### **Lambda vs Normal Function**

| Normal Function                       | Lambda Function               |
| ------------------------------------- | ----------------------------- |
| Defined using `def`                   | Defined using `lambda`        |
| Can contain multiple statements       | Contains one expression       |
| Has a function name in its definition | Anonymous by default          |
| Suitable for complex logic            | Suitable for short operations |

**Business Applications:**

- Apply discounts.
- Filter high-value sales.
- Sort employees by salary.
- Calculate commissions.
- Transform numerical data.

**Remember:** Use Lambda for short, simple operations. Use normal functions when logic becomes complex.

# **9. List Comprehension**

### **What is List Comprehension?**

List comprehension is a short and efficient way to create a new list from an existing iterable.

It allows us to write loops and conditions in a single line.

### **A. Normal for Loop**

Suppose we want to create a list of squares.

```
numbers = [1, 2, 3, 4, 5]squares = []for num in numbers:    squares.append(num ** 2)print(squares)
```

**Output:**

```
[1, 4, 9, 16, 25]
```

### **B. Using List Comprehension**

The same operation can be written in one line.

**Syntax:**

```
new_list = [expression for item in iterable]
```

**Example:**

```
numbers = [1, 2, 3, 4, 5]squares = [num ** 2 for num in numbers]print(squares)
```

**Output:**

```
[1, 4, 9, 16, 25]
```

### **C. List Comprehension with if Condition**

**Syntax:**

```
new_list = [expression for item in iterable if condition]
```

**Example: Find Even Numbers**

```
numbers = [1, 2, 3, 4, 5, 6, 7, 8]even_numbers = [num for num in numbers if num % 2 == 0]print(even_numbers)
```

**Output:**

```
[2, 4, 6, 8]
```

### **D. List Comprehension with if-else**

**Syntax:**

```
new_list = [    value_if_true if condition else value_if_false    for item in iterable]
```

**Example: Categorize Sales**

```
sales = [60000, 15000, 40000, 8000]status = [    "High" if amount >= 50000 else "Low"    for amount in sales]print(status)
```

**Output:**

```
['High', 'Low', 'Low', 'Low']
```

### **E. List Comprehension with String**

```
names = ["rahul", "priya", "amit"]upper_names = [name.upper() for name in names]print(upper_names)
```

**Output:**

```
['RAHUL', 'PRIYA', 'AMIT']
```

### **F. List Comprehension with Multiple Conditions**

```
numbers = [10, 15, 20, 25, 30, 35, 40]result = [    num for num in numbers    if num > 15 and num < 40]print(result)
```

**Output:**

```
[20, 25, 30, 35]
```

### **G. Practical Data Analytics Example**

Suppose an e-commerce company wants to identify high-value transactions.

```
sales = [12000, 55000, 23000, 78000, 15000, 90000]high_sales = [    amount for amount in sales    if amount >= 50000]print("High Value Transactions:", high_sales)print("Total High Value Sales:", sum(high_sales))
```

**Output:**

```
High Value Transactions: [55000, 78000, 90000]

Total High Value Sales: 223000
```

### **List Comprehension vs for Loop**

| for Loop                                  | List Comprehension              |
| ----------------------------------------- | ------------------------------- |
| Requires multiple lines                   | Usually one line                |
| Easier for complex operations             | Best for simple transformations |
| Can perform multiple statements           | Contains one expression         |
| Uses append() to build a list when needed | Creates the list directly       |

**Remember:** List comprehension makes list creation shorter, cleaner, and often faster. Avoid making it too complicated or difficult to read.

# **10. Important Built-in Functions for Data Analytics**

Python provides many built-in functions that help with data processing and analysis.

| Function      | Purpose                      | Example              |
| ------------- | ---------------------------- | -------------------- |
| `len()`       | Counts items                 | `len(sales)`         |
| `sum()`       | Calculates total             | `sum(sales)`         |
| `max()`       | Finds maximum                | `max(sales)`         |
| `min()`       | Finds minimum                | `min(sales)`         |
| `round()`     | Rounds a number              | `round(12.567, 2)`   |
| `type()`      | Checks data type             | `type(sales)`        |
| `range()`     | Generates number sequence    | `range(1, 6)`        |
| `sorted()`    | Sorts values                 | `sorted(sales)`      |
| `enumerate()` | Returns index and value      | `enumerate(sales)`   |
| `abs()`       | Returns absolute value       | `abs(-10)`           |
| `any()`       | Checks if any item is True   | `any([False, True])` |
| `all()`       | Checks if all items are True | `all([True, True])`  |

### **Practical Example**

```
sales = [10000, 25000, 40000, 55000, 70000]print("Total:", sum(sales))print("Average:", sum(sales) / len(sales))print("Maximum:", max(sales))print("Minimum:", min(sales))print("Count:", len(sales))print("Sorted:", sorted(sales))
```

**Output:**

```
Total: 200000
Average: 40000.0
Maximum: 70000
Minimum: 10000
Count: 5
Sorted: [10000, 25000, 40000, 55000, 70000]
```

# **11. Complete Practical Project — Sales Performance Analysis**

Let's combine the concepts learned today into one practical Data Analytics example.

**Business Scenario:**

An e-commerce company wants to analyze sales transactions and classify its performance.

### **Step 1: Create Sales Data**

```
sales = [15000, 60000, 25000, 80000, 12000, 55000]print("Sales Data:", sales)
```

### **Step 2: Calculate Total Sales**

```
total_sales = 0for amount in sales:    total_sales += amountprint("Total Sales:", total_sales)
```

### **Step 3: Calculate Average Sales Using a Function**

```
def calculate_average(data):    return sum(data) / len(data)average_sales = calculate_average(sales)print("Average Sales:", average_sales)
```

### **Step 4: Classify Sales Using if-elif-else**

```
def classify_sales(amount):    if amount >= 50000:        return "High"    elif amount >= 20000:        return "Medium"    else:        return "Low"
```

### **Step 5: Apply Classification Using for Loop**

```
for amount in sales:    print(amount, "=", classify_sales(amount))
```

**Output:**

```
15000 = Low
60000 = High
25000 = Medium
80000 = High
12000 = Low
55000 = High
```

### **Step 6: Extract High Sales Using List Comprehension**

```
high_sales = [    amount for amount in sales    if amount >= 50000]print("High Sales:", high_sales)
```

**Output:**

```
High Sales: [60000, 80000, 55000]
```

### **Step 7: Calculate High Sales Total Using Lambda and filter()**

```
high_sales = list(    filter(lambda x: x >= 50000, sales))print("High Sales Total:", sum(high_sales))
```

**Output:**

```
High Sales Total: 195000
```

### **Step 8: Generate Final Business Summary**

```
print("----- SALES REPORT -----")print("Total Transactions:", len(sales))print("Total Sales:", sum(sales))print("Average Sales:", round(calculate_average(sales), 2))print("Highest Sales:", max(sales))print("Lowest Sales:", min(sales))print("High Performance Transactions:", len(high_sales))print("High Performance Revenue:", sum(high_sales))
```

**Expected Output:**

```
----- SALES REPORT -----

Total Transactions: 6
Total Sales: 247000
Average Sales: 41166.67
Highest Sales: 80000
Lowest Sales: 12000
High Performance Transactions: 3
High Performance Revenue: 195000
```

Practical learning outcome

You have used conditions, loops, functions, parameters, return values, Lambda, list comprehension, and built-in functions to generate a business sales summary.

# **12. Practice Tasks**

Try solving these exercises yourself in Jupyter Notebook.

**Day 20 Practice Checklist**

0/8 completed

**Task 1.** Write a Python program to check whether a number is positive, negative, or zero.

Hint: Use if, elif, and else.

**Task 2.** Create a list of 10 sales values and calculate the total using a for loop.

Hint: Initialize total = 0.

**Task 3.** Print all even numbers between 1 and 50 using a while loop.

Hint: Use the modulo operator %.

**Task 4.** Create a function to calculate employee annual salary using monthly salary.

Hint: Annual Salary = Monthly Salary × 12.

**Task 5.** Create a function that accepts sales and cost and returns profit and profit margin.

Hint: Use return to send two values.

**Task 6.** Use Lambda to calculate a 10% discount on a product price.

Hint: Return price \* 0.90.

**Task 7.** Use list comprehension to extract sales values greater than ₹30,000.

Hint: Add an if condition inside the comprehension.

**Task 8.** Use if-elif-else and a function to classify employee performance based on sales targets.

Hint: High: >= 100000, Medium: >= 50000, otherwise Low.

Reset checklist

# **13. Quick Revision — Day 20**

| Topic              | What to Remember                            |
| ------------------ | ------------------------------------------- |
| if                 | Executes code when a condition is True      |
| elif               | Checks additional conditions                |
| else               | Executes when previous conditions are False |
| for loop           | Iterates through a sequence                 |
| while loop         | Repeats while a condition is True           |
| break              | Terminates a loop                           |
| continue           | Skips the current iteration                 |
| Function           | Reusable block of code                      |
| Parameters         | Variables defined in a function             |
| Arguments          | Values passed to a function                 |
| return             | Sends a result back to the caller           |
| Lambda             | Small anonymous function                    |
| map()              | Applies a function to every item            |
| filter()           | Selects items based on a condition          |
| List Comprehension | Creates a list using a compact expression   |

## **14. Key Takeaways**

## **Day 20 — What You Should Remember**

**1. Conditional Statements**

Use `if`, `elif`, and `else` to make decisions based on business conditions.

**2. Loops**

Use `for` and `while` to automate repetitive operations and process multiple records.

**3. Functions**

Use `def` to create reusable blocks of code.

**4. Parameters & Arguments**

Parameters receive values; arguments provide the actual values.

**5. Return Values**

Use `return` to send calculated results back for further processing.

**6. Lambda**

Use Lambda for short, one-expression functions.

**7. List Comprehension**

Use list comprehension to create and filter lists in a concise way.

## **Final Learning Outcome**

By completing Day 20, you should be able to write conditional logic, automate repetitive tasks using loops, create reusable functions, process multiple arguments, return calculated values, use Lambda expressions, and transform datasets using list comprehension.

**Most Important Concept for Data Analysts:**

Learn to combine conditions + loops + functions to automate business calculations and process large collections of data efficiently.

**Next:** Day 21 — Python for Data Analysis: NumPy, Pandas, Series, DataFrames, reading CSV/Excel files, and basic data exploration.
