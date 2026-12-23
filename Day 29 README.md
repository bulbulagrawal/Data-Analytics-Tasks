# **PHASE 8 — DATA VISUALIZATION & STORYTELLING**

# **Day 29 — Matplotlib + Seaborn**



Phase 8

Day 29 of Internship Curriculum



## **1. Introduction to Data Visualization**

### **What is Data Visualization?**

**Data Visualization** is the process of representing data and information graphically using charts, graphs, plots and dashboards.

It helps analysts understand complex datasets, identify patterns, compare values and communicate findings effectively.

In simple words:

**Data Visualization converts raw data into visual information that is easier to understand and interpret.**

### **Why is Data Visualization important?**

- Makes complex data easier to understand.
- Identifies trends and patterns.
- Helps compare business performance.
- Highlights unusual values and outliers.
- Supports faster decision-making.
- Communicates analytical findings to management.
- Makes business reports more effective.

### **Real-world business example**

An e-commerce company has sales data for 12 months.

A table containing thousands of sales records can be difficult to understand.

Using visualizations, an analyst can quickly identify:

- Which month generated the highest revenue?
- Which product category performs best?
- Which city contributes the most sales?
- Is revenue increasing or decreasing?
- Are there unusual sales transactions?

[Ecommerce Dashboard Design - Warp & Weft — A Sustainable Fashion by Fazil Studio on Dribbble](https://images.openai.com/static-rsc-4/VHKgBWMNQVfLB-kG7BkG8OH_bN4lEwfbPaPlA-Z7SsWJ_ozU7yH1ibQomS-rIz3DClIZI7vFQw_l6et_PMV4kAjadcaHDIikgtAuojBsApmKP3lKiH-CByQnNOECF-7cEH-XJ5Ty59w2MwXyzwXfXgHGEVYc6Q-JaY7J5rLqYrs?purpose=inline)

[Shaheer Kamal's Data Analyst Portfolio](https://images.openai.com/static-rsc-4/JfDbja535ldi7XsyxMl5dcWWU8-Gah9jaQ8e1xpNnmS4Os2jpUYQRUZxKqlQXq7BZVy4DpOthKkYU81hkd4NIGWzUVoJ_CQCyRUrD-CYXSzVUPstRwg_kvqr5AEfxkgW5TQJ4B3EdNshKzmJwpHoic-OWf0XWQmsPhdEdSzAf6k?purpose=inline)

[Data Analyst](https://images.openai.com/static-rsc-4/wm8_G9WEN3nGBPBRc5pOOG1qxji578wisUIXAbtUrHPVyTUYnM7y-8Q1G-UEfme-UvylfNiSplFDN75Ix4Cd1yCy1Grir1SxnIKq8xH3pl7qLexbzRu1lkQJO7Ird0B9VHCdADNyNBloCYHJSsIjcW9m0e2KsmxH-bXb4FlKeRc?purpose=inline)

[Case study 3: E-commerce analysis (Excel,Power BI) | Kaggle](https://images.openai.com/static-rsc-4/wnPBy6Y60YjfA898b5DIFX8HffSe5HNeK338cAMxYlZTgxedX_13y_rXZnbV49kvTfm16I0rbMB227SIoK2rYHvFQ5ghDDZvD9jg5nyiLhdITVZT3APS_270MKIhhlT1kBYSvpsy3FGaIiy2Xnnnb_paBnqdJ7-F61GfP2B2cSU?purpose=inline)

14

## **2. Introduction to Matplotlib**

### **What is Matplotlib?**

**Matplotlib** is a Python data visualization library used to create static, animated and interactive visualizations.

It is commonly used to create:

- Bar charts
- Line charts
- Pie charts
- Histograms
- Scatter plots
- Box plots
- Area charts

### **Installation**

```bash
pip install matplotlib
```

### **Importing Matplotlib**

```python
import matplotlib.pyplot as plt
```

Here:

- `matplotlib` is the visualization library.
- `pyplot` is a module that provides chart-creation functions.
- `plt` is the commonly used alias.

### **Basic chart structure**

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 25]

plt.plot(x, y)

plt.title("Sample Chart")
plt.xlabel("X Axis")
plt.ylabel("Y Axis")

plt.show()
```

### **Important Matplotlib functions**

| Function             | Purpose                |
| -------------------- | ---------------------- |
| `plt.figure()`       | Creates a figure       |
| `plt.plot()`         | Creates a line chart   |
| `plt.bar()`          | Creates a bar chart    |
| `plt.pie()`          | Creates a pie chart    |
| `plt.hist()`         | Creates a histogram    |
| `plt.scatter()`      | Creates a scatter plot |
| `plt.boxplot()`      | Creates a box plot     |
| `plt.fill_between()` | Creates a filled area  |
| `plt.title()`        | Adds a chart title     |
| `plt.xlabel()`       | Adds X-axis label      |
| `plt.ylabel()`       | Adds Y-axis label      |
| `plt.legend()`       | Displays a legend      |
| `plt.grid()`         | Displays grid lines    |
| `plt.show()`         | Displays the chart     |
| `plt.savefig()`      | Saves the chart        |

## **3. Introduction to Seaborn**

### **What is Seaborn?**

**Seaborn** is a Python data visualization library built on top of Matplotlib. It provides a high-level interface for creating attractive statistical graphics.

Seaborn makes it easier to create visualizations that help analyze distributions, relationships, categories and correlations.

### **Installation**

```bash
pip install seaborn
```

### **Importing Seaborn**

```python
import seaborn as sns
import matplotlib.pyplot as plt
```

### **Why use Seaborn?**

- Attractive default chart styles.
- Easy statistical visualization.
- Simple integration with Pandas DataFrames.
- Built-in color palettes.
- Easy distribution and relationship analysis.
- Convenient correlation heatmaps.

### **Matplotlib vs Seaborn**

| Feature            | Matplotlib                     | Seaborn                           |
| ------------------ | ------------------------------ | --------------------------------- |
| Type               | General plotting library       | Statistical visualization library |
| Built on           | Python plotting infrastructure | Matplotlib                        |
| Customization      | Extensive                      | High-level and convenient         |
| Default appearance | Basic                          | More styled                       |
| DataFrame support  | Supported                      | Particularly convenient           |
| Statistical plots  | Requires more manual work      | Many built-in functions           |
| Best use           | Detailed chart customization   | Statistical data exploration      |

**Remember:** Seaborn is built on Matplotlib. Both libraries can be used together.

## **4. Chart Selection — Choosing the Right Chart**

One of the most important skills for a Data Analyst is selecting the correct chart for the business question.

Different charts communicate different types of information.

[막대그래프란 무엇인가? 정의와 특징 알아보기](https://images.openai.com/static-rsc-4/_-PppGQ6APliKvZV818VvK_JIDTAdLHA8H8tN-xxO_-sBc43ucz0rO8CdqQCCD7a55z0g6fNZMuNazFZgtWHUWP7On9CskywRQxI3H2KkgSeKeQag8UNrvuvkm_uhHKp1hx35CPJ3uvf20sEYeyhNGEn5ttcpGB8CLmqemYm240?purpose=inline)

[Data Visualization with Seaborn — Part 2📊 | by Shaloo Mathew | LearnPython | Medium](https://images.openai.com/static-rsc-4/DWXns828DVuGAym7AK_YT9LgcZJ9TIW8NWuJTW-ZX_rPoL6ul6W2ytZFiO37F4fYf7-ojEPI4XKDt1kJnVUGYyJ-n17Gg8eDwREhToRKhu9BRl6h9M_nOCr8lQ3SloU3Fsi8DnWGklBA1iWxmIYXyvEehqvKJCQY5KLsugE52ds?purpose=inline)

[Data Storytelling: Displaying One Dimension | QuantHub](https://images.openai.com/static-rsc-4/TlVPLizX-w4OiJWcg9Ir-fTepWVvyPRzN9uDVL93skUj2bcxezgZElBy7qDgAR16qJrYOLfG3zUObHyBFeqVSK_LxPRxSRg8wtwlo3A1FD4P38_NwHls__xOqqNrwdCEM6oM7A8S_HYhCnIZ82H7bALUAnH091vet0er5fmmSfg?purpose=inline)

12

### **Chart selection guide**

| Business requirement               | Recommended chart  |
| ---------------------------------- | ------------------ |
| Compare product sales              | Bar chart          |
| Show monthly sales trends          | Line chart         |
| Show percentage contribution       | Pie or donut chart |
| Understand data distribution       | Histogram          |
| Identify potential outliers        | Box plot           |
| Examine two numerical variables    | Scatter plot       |
| Show correlation between variables | Heatmap            |
| Show cumulative trends over time   | Area chart         |

### **Example**

Imagine management asks:

1. Which product generates the highest revenue? → Bar chart.
2. How have sales changed over 12 months? → Line chart.
3. What percentage of revenue comes from each category? → Donut chart.
4. How are order values distributed? → Histogram.
5. Are there unusual transactions? → Box plot.
6. Is advertising spend associated with revenue? → Scatter plot.
7. Which numerical variables are correlated? → Heatmap.

**Best practice:** Always identify the question first, then choose the chart.

# **5. Bar Chart**

### **Definition**

A **Bar Chart** represents categorical data using rectangular bars. It helps compare values across different categories.

### **Business applications**

- Product-wise sales comparison.
- City-wise revenue comparison.
- Employee performance.
- Department-wise expenses.
- Customer segment comparison.

### **Matplotlib example**

```python
import matplotlib.pyplot as plt

products = ["Laptop", "Mobile", "Tablet", "Monitor"]
sales = [500000, 350000, 200000, 150000]

plt.bar(products, sales)

plt.title("Product-wise Sales")
plt.xlabel("Products")
plt.ylabel("Sales Revenue")

plt.show()
```

[Case Interview Graphs & Charts: How to Analyze (2026)](https://images.openai.com/static-rsc-4/UvGkPDPCpbW78B52_NrNUTCR0pV3ziEE30t2AR7ZVUq2XLvABgzh7_0g0dfdk9OUC0MjG-a8lwXtkgLxDFfv2kcKJL2-YmCQvDIKstp6cvaa2yVG3J6HKRR_qjxnRN0uT4yI2fQGNZFrC_uAso8bWuDNgoj7TjdnuCH_e4zFJJ4?purpose=inline)

[hackingthecaseinterview.com](https://www.hackingthecaseinterview.com/pages/case-interview-graphs-charts?utm_source=chatgpt.com)

### **Seaborn example**

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.barplot(
    x="Product",
    y="Revenue",
    data=df,
    errorbar=None
)

plt.title("Product-wise Revenue")
plt.xlabel("Product")
plt.ylabel("Revenue")

plt.show()
```

### **Horizontal bar chart**

Useful when category names are long.

```python
plt.barh(products, sales)

plt.title("Product-wise Sales")
plt.xlabel("Sales Revenue")
plt.ylabel("Products")

plt.show()
```

**Remember:** Use a bar chart when comparing values across categories.

# **6. Line Chart**

### **Definition**

A **Line Chart** represents data points connected by lines. It is mainly used to show trends and changes over time.

### **Business applications**

- Monthly sales trends.
- Daily website visitors.
- Quarterly profit.
- Customer growth.
- Monthly expenses.

### **Matplotlib example**

```python
months = [
    "Jan", "Feb", "Mar",
    "Apr", "May", "Jun"
]

sales = [100000, 120000, 150000,
         130000, 180000, 200000]

plt.plot(
    months,
    sales,
    marker="o",
    label="Monthly Sales"
)

plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Revenue")

plt.legend()
plt.grid(True)

plt.show()
```

[Mastering Data Visualization with Python: An End-to-End Guide | by Nayeem Islam | Medium](https://images.openai.com/static-rsc-4/022H8FvE4BSXgz9yBJIptgx1fGT9b21u84-UrPbFWO6ONUnhuNOZn8xz0F1j_YffOHPJFM3c_8fHl1kjUxLv3nF33PffOvwCMOEed-b4inh0xgV3HZGGLrDao6XfgkP8zs8J04pqvBIeBMdlauDPrYicu7_VjgJjpqKp62LQRYg?purpose=inline)

[medium.com](https://medium.com/%40nomannayeem/mastering-data-visualization-with-python-an-end-to-end-guide-84334b28087c?utm_source=chatgpt.com)

### **Seaborn example**

```python
sns.lineplot(
    data=df,
    x="Month",
    y="Revenue",
    marker="o"
)

plt.title("Monthly Revenue Trend")
plt.show()
```

**Remember:** Line charts are particularly useful for continuous time-based trends. Make sure the time values are correctly ordered.

# **7. Pie Chart and Donut Chart**

### **Definition**

A **Pie Chart** represents the proportion of each category as a part of a complete circle.

A **Donut Chart** is similar to a pie chart but contains a hollow center.

### **Business applications**

- Product-wise sales contribution.
- Revenue share by region.
- Customer segment distribution.
- Expense breakdown.
- Market share.

### **Matplotlib Pie Chart**

```python
products = ["Laptop", "Mobile", "Tablet", "Monitor"]
sales = [40, 30, 20, 10]

plt.pie(
    sales,
    labels=products,
    autopct="%1.1f%%",
    startangle=90
)

plt.title("Product Sales Contribution")

plt.show()
```

[Buy Sell Unlisted Shares, Pre IPO Share Price List, No.1 Dealer in India](https://images.openai.com/static-rsc-4/Jj5x7z4YXDCqtT8D80Vi5rs99zm4-RbS1RC1p3-qXd8IZfcK4O6y4PsCB0ka4nwWlE5N0q123HZxSYm5h5kMeOLnf7kjuP6pAAI2wXcB-VSptANpTuRQnPZY9jnqd10d8QWvEmvmEURjYXMiKrWsCIbyzoGM1o_5uAcPwfBk4vE?purpose=inline)

[unlistedzone.com](https://unlistedzone.com/reliance-retail?utm_source=chatgpt.com)

### **Donut Chart**

```python
plt.pie(
    sales,
    labels=products,
    autopct="%1.1f%%",
    startangle=90,
    wedgeprops={"width": 0.4}
)

plt.title("Product Sales Distribution")

plt.show()
```

[3  Basic Data Visualizations – Introduction to Statistics](https://images.openai.com/static-rsc-4/duDbnFU46jRo5Mdld3oHMFal86rCX7ID90YPV8XwCi8PYb6wk6VgOIu5oY-afXEL742Hy1iMXmzzMTujAZmwF80TNngZyWaQ7dB66qxyOMvreROJ7LHFeKGatY-58g5asqXYhk_5uwrrRqfhlsc-XRPYAenvgjNss0IXN6DhXWo?purpose=inline)

[bookdown.org](https://bookdown.org/dsciencelabs/intro_statistics/03-Basic_Visualizations.html?utm_source=chatgpt.com)

### **Best practices**

- Use pie and donut charts for a small number of categories.
- Ensure categories represent parts of the same total.
- Avoid too many slices.
- Use a bar chart when exact comparisons matter.
- Avoid 3D pie charts because they can distort perception.

**Remember:** Pie and donut charts are used to show part-to-whole relationships.

# **8. Histogram**

### **Definition**

A **Histogram** displays the frequency distribution of numerical data by grouping values into intervals called bins.

It helps understand how data is distributed.

### **Business applications**

- Customer order value distribution.
- Employee salary distribution.
- Product price distribution.
- Delivery time distribution.
- Customer age distribution.

### **Matplotlib example**

```python
revenue = [
    1000, 1200, 1500, 1800,
    2000, 2200, 2500, 2800,
    3000, 3500, 4000, 4500
]

plt.hist(revenue, bins=5)

plt.title("Revenue Distribution")
plt.xlabel("Revenue")
plt.ylabel("Frequency")

plt.show()
```

[SQL vs Python for Data Analysis: When to Use What | by Aniket Pingle | Medium](https://images.openai.com/static-rsc-4/fvek_ppZ7vXSRg78NZ8kGu2umhYCgUCoRvf7q9DOsA-g3jcowqyXdjWmNbl70IVTyrjxwTw-zOA-dEEz3XlD7Tumz6UtVUqXGy2bblNjC8KBmBk0Fii-1HfZorAH4y1v7clnrHRu4LJ0FNc1oh2WjuycS2R0n7k6Iaid00ehvyQ?purpose=inline)

[medium.com](https://medium.com/%40aniket01104/sql-vs-python-for-data-analysis-when-to-use-what-00543825a6b3?utm_source=chatgpt.com)

### **Seaborn example**

```python
sns.histplot(
    data=df,
    x="Revenue",
    bins=10,
    kde=True
)

plt.title("Revenue Distribution")
plt.show()
```

### **What are bins?**

Bins are intervals into which numerical observations are grouped.

For example:

| Revenue Range | Frequency |
| ------------- | --------- |
| 0–1000        | 5         |
| 1001–2000     | 10        |
| 2001–3000     | 15        |
| 3001–4000     | 8         |

**Remember:** Histograms help identify distribution shape, concentration, spread and possible skewness.

# **9. Box Plot**

### **Definition**

A **Box Plot** is a statistical visualization that displays the distribution of numerical data through quartiles, median, whiskers and potential outliers.

### **Important components**

- Minimum non-outlier value.
- First quartile (Q1).
- Median (Q2).
- Third quartile (Q3).
- Maximum non-outlier value.
- Potential outliers.

[Chapter 2: The Middle and the Mess — A Little Bit of Everything in Biostatistics for Health Science Students](https://images.openai.com/static-rsc-4/OUce9PnoLYaB4sJ8wuK0QkiKKkxwq41Hu_rmehZdZoEMsiwz4XmlTrRBSQ_8_8EZZkNLY2RKXF2JZAY_7aSvVtTt0RGgXbDCo3f4XNzVGlu6pc-ARWZr6zdQOnshg5obqFP3aTQ8aaG2h8XPeQ_K1L-c7Avhrmwxy8Mk09lkbNU?purpose=inline)

[paytonyau.github.io](https://paytonyau.github.io/biostats-book/chapters/02_middle.html?utm_source=chatgpt.com)

### **Business applications**

- Detect unusual transactions.
- Compare salary distributions.
- Analyze product pricing.
- Compare delivery times.
- Identify unusual customer spending.

### **Matplotlib example**

```python
revenue = [
    1000, 1200, 1500, 1800,
    2000, 2200, 2500, 3000,
    3500, 15000
]

plt.boxplot(revenue)

plt.title("Revenue Outlier Analysis")
plt.ylabel("Revenue")

plt.show()
```

### **Seaborn example**

```python
sns.boxplot(
    data=df,
    x="Product",
    y="Revenue"
)

plt.title("Revenue Distribution by Product")
plt.show()
```

**Remember:** A box plot is useful for comparing distributions and identifying potential outliers. An outlier is not automatically a data error.

# **10. Scatter Plot**

### **Definition**

A **Scatter Plot** displays individual data points using two numerical variables on the X and Y axes.

It helps identify relationships, clusters, trends and unusual observations.

### **Business applications**

- Advertising spend vs revenue.
- Product price vs quantity sold.
- Customer age vs spending.
- Discount vs profit.
- Delivery distance vs delivery time.

### **Matplotlib example**

```python
advertising = [1000, 2000, 3000, 4000, 5000]
revenue = [5000, 9000, 13000, 17000, 21000]

plt.scatter(advertising, revenue)

plt.title("Advertising vs Revenue")
plt.xlabel("Advertising Spend")
plt.ylabel("Revenue")

plt.show()
```

[20+ Types of Charts & Graphs for Data Visualization (2026 Guide) | Zoho Analytics](https://images.openai.com/static-rsc-4/piFnyes4XzqEPCVXL5ng4-MyWbOiomsvExTrhj7iAGsfgdbmJl64doHCCxzOIBVeIDnOzIqiPw68NmanTr-EtKtN4FRdxc55tuwwSpESeKaxBOnn7-ChNR70AccMDDk86zULSbmDZKBDpEyvRd8az1ZYrD7qKjR9gqjbXchuIOw?purpose=inline)

[zoho.com](https://www.zoho.com/analytics/insightshq/types-of-charts.html?utm_source=chatgpt.com)

### **Seaborn example**

```python
sns.scatterplot(
    data=df,
    x="Advertising_Spend",
    y="Revenue",
    hue="Product"
)

plt.title("Advertising Spend vs Revenue")
plt.show()
```

**Remember:** Scatter plots help identify relationships between two numerical variables. They do not, by themselves, prove causation.

# **11. Heatmap**

### **Definition**

A **Heatmap** is a data visualization that represents values using different colors.

It is commonly used to display correlation matrices and identify relationships among numerical variables.

### **Business applications**

- Correlation between business metrics.
- Sales performance by city and month.
- Customer activity analysis.
- Product performance comparisons.
- Identifying relationships between variables.

### **Python example**

```python
import seaborn as sns
import matplotlib.pyplot as plt

correlation = df[
    ["Revenue", "Profit", "Quantity", "Discount"]
].corr()

sns.heatmap(
    correlation,
    annot=True,
    cmap="coolwarm",
    fmt=".2f"
)

plt.title("Business Metrics Correlation Heatmap")

plt.show()
```

[Retail Insights: A Comprehensive Sales Dataset | Kaggle](https://images.openai.com/static-rsc-4/k46L4PmZGR5UmteEVmrbNf6P6CH3xaTCRW5x-Jo5o17xnPmImSMq5m_UlnPQP3uX7YDb_sL1tD976cBmAMxt0IdPX7SSGctjKBwsO8EANi3Y-Ter_xNACUtaxUVO9jBSYVYeQM-xtH_aPE9i56d6EYjQsBH8AoR3ZHtxNT5gmB4?purpose=inline)

[kaggle.com](https://www.kaggle.com/datasets/rajneesh231/retail-insights-a-comprehensive-sales-dataset?utm_source=chatgpt.com)

### **Understanding correlation values**

| Value | Interpretation                      |
| ----- | ----------------------------------- |
| +1.0  | Perfect positive linear correlation |
| +0.7  | Strong positive association         |
| 0.0   | No linear correlation               |
| -0.7  | Strong negative association         |
| -1.0  | Perfect negative linear correlation |

**Remember:** A heatmap makes large numerical matrices easier to interpret visually.

# **12. Area Chart**

### **Definition**

An **Area Chart** is similar to a line chart but fills the area below the line.

It helps visualize changes in values over time and can show cumulative contributions.

### **Business applications**

- Monthly revenue growth.
- Website traffic trends.
- Customer growth over time.
- Revenue contribution by product category.
- Expense trends.

### **Matplotlib example**

```python
months = ["Jan", "Feb", "Mar", "Apr", "May"]

sales = [100000, 120000, 150000, 130000, 180000]

plt.fill_between(months, sales, alpha=0.4)
plt.plot(months, sales, marker="o")

plt.title("Monthly Sales Area Chart")
plt.xlabel("Month")
plt.ylabel("Revenue")

plt.show()
```

[Area Graph | Create Area Charts with Python - Plotivy](https://images.openai.com/static-rsc-4/2eKMR96AMQBkovVAMRiBB7VVPpZJpOLllDnaRYERicLdmhFIjNYbv6WewpeDjHCuV-qAg9KXlEeMpJkPuKDP17dWtAoUmrIJCmywyHz_6pH0ic_LCNVpEYFdXhbqe-InpkTwQebf9tsc4HTzkUBhbYY-SziD8EjJdTywgUBxF8M?purpose=inline)

[plotivy.app](https://plotivy.app/charts/area-graph?utm_source=chatgpt.com)

### **Seaborn note**

Seaborn does not have a dedicated basic `area chart` function. Use Matplotlib's `fill_between()` for ordinary area charts. Seaborn can still be used to style the chart.

**Remember:** Area charts emphasize magnitude over time. Stacked area charts can compare category contributions, but too many categories can make them difficult to interpret.

## **13. Figure Customization**

Figure customization means improving the appearance, readability and presentation of charts.

A professional visualization should be understandable without requiring someone to guess what the chart represents.

### **Important customization functions**

| Function             | Purpose                |
| -------------------- | ---------------------- |
| `plt.figure()`       | Set figure size        |
| `plt.title()`        | Add title              |
| `plt.xlabel()`       | Add X-axis label       |
| `plt.ylabel()`       | Add Y-axis label       |
| `plt.legend()`       | Add legend             |
| `plt.grid()`         | Add grid lines         |
| `plt.xticks()`       | Customize X-axis ticks |
| `plt.yticks()`       | Customize Y-axis ticks |
| `plt.xlim()`         | Set X-axis limits      |
| `plt.ylim()`         | Set Y-axis limits      |
| `plt.tight_layout()` | Adjust spacing         |
| `plt.savefig()`      | Save figure            |

### **Example**

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr"]
sales = [100000, 120000, 150000, 180000]

plt.figure(figsize=(10, 5))

plt.plot(
    months,
    sales,
    marker="o",
    linewidth=2,
    label="Sales"
)

plt.title("Monthly Sales Performance", fontsize=16)
plt.xlabel("Month")
plt.ylabel("Revenue (₹)")

plt.legend()
plt.grid(True, alpha=0.3)

plt.tight_layout()

plt.show()
```

### **Important customization concepts**

**1. Figure size**

```python
plt.figure(figsize=(10, 6))
```

Controls chart width and height in inches.

**2. Chart title**

```python
plt.title("Monthly Revenue Analysis")
```

Explains what the chart represents.

**3. Axis labels**

```python
plt.xlabel("Month")
plt.ylabel("Revenue")
```

Explains the meaning of both axes.

**4. Legend**

```python
plt.legend()
```

Identifies the different data series.

**5. Grid**

```python
plt.grid(True)
```

Helps readers compare values against axis positions.

**6. Save chart**

```python
plt.savefig(
    "sales_chart.png",
    dpi=300,
    bbox_inches="tight"
)
```

Saves the chart as an image.

## **14. Labels, Titles and Legends**

These three elements are essential for professional charts.

### **A. Labels**

Labels describe what the chart axes represent.

```python
plt.xlabel("Month")
plt.ylabel("Sales Revenue")
```

### **B. Titles**

Titles explain the main purpose of the chart.

```python
plt.title("Monthly Sales Performance")
```

A good title should communicate the subject clearly.

Weak title: `Sales`

Better title: `Monthly Sales Performance — January to June`

### **C. Legends**

A legend identifies the data series displayed in a chart.

```python
plt.plot(
    months,
    sales,
    label="Sales"
)

plt.plot(
    months,
    profit,
    label="Profit"
)

plt.legend()
```

[How to Make a Line Chart in Google Sheets: Step-by-Step Guide | Datapad](https://images.openai.com/static-rsc-4/NHx9FGK-YWaykOGFDOabu1c7MTM00mkFNsYG_wWJwmvWZwM4CVtBtdorUcUZXZEYUnL0epnQvMxOS1vY8R8Qke8Lt9whxDQwWir5M52uh4GwKZp-1_d1ZTBhFpdhBneSduyxrEiNuZYDGnFG1qKwgyfc8PL1FvvytmntCENESTE?purpose=inline)

[datapad.io](https://www.datapad.io/blog/how-to-make-a-line-chart-in-google-sheets?utm_source=chatgpt.com)

**Remember:**

- Title = What does the chart show?
- X-axis label = What does the horizontal axis represent?
- Y-axis label = What does the vertical axis represent?
- Legend = Which line or series represents which data?

# **15. Matplotlib Object-Oriented Approach**

Matplotlib supports two common approaches:

1. Pyplot approach.
2. Object-oriented approach.

For professional analytical reports, the object-oriented approach is especially useful.

### **Example**

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr"]
sales = [100000, 120000, 150000, 180000]

fig, ax = plt.subplots(figsize=(10, 5))

ax.plot(
    months,
    sales,
    marker="o",
    label="Revenue"
)

ax.set_title("Monthly Revenue")
ax.set_xlabel("Month")
ax.set_ylabel("Revenue")

ax.legend()
ax.grid(True)

plt.tight_layout()
plt.show()
```

### **Understanding the components**

| Component         | Meaning                  |
| ----------------- | ------------------------ |
| `fig`             | Entire figure or canvas  |
| `ax`              | Individual plotting area |
| `plt.subplots()`  | Creates figure and axes  |
| `ax.plot()`       | Creates a line chart     |
| `ax.set_title()`  | Sets chart title         |
| `ax.set_xlabel()` | Sets X-axis label        |
| `ax.set_ylabel()` | Sets Y-axis label        |

**Remember:** The object-oriented approach is helpful when creating multiple charts and customizing each chart independently.

# **16. Multiple Charts Using Subplots**

### **Definition**

Subplots allow multiple charts to be displayed within one figure.

This is useful when a business report needs to compare different metrics together.

### **Example**

```python
import matplotlib.pyplot as plt

products = ["Laptop", "Mobile", "Tablet"]
sales = [500000, 350000, 200000]

months = ["Jan", "Feb", "Mar", "Apr"]
revenue = [100000, 120000, 150000, 180000]

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# First chart
axes[0].bar(products, sales)
axes[0].set_title("Product-wise Sales")
axes[0].set_xlabel("Product")
axes[0].set_ylabel("Revenue")

# Second chart
axes[1].plot(months, revenue, marker="o")
axes[1].set_title("Monthly Revenue")
axes[1].set_xlabel("Month")
axes[1].set_ylabel("Revenue")

plt.tight_layout()
plt.show()
```

[How to Customize Matplotlib Colors for Better Plots? - StrataScratch](https://images.openai.com/static-rsc-4/gEhl2j7R4IP-DKIl66lZMuszM1NY5S5NiS6iriB0LRJ3YlPSBTle8mAIBgm86lMkWn-Yg14OmmRf5APjuSmvU8hkKjbU3muNzKRYel5JtrBUCb6SYimx6rHKjKPkiGb6mxLCmpmaIy2K00kV8bcklkjpjAXJW7nuBhzVsjgH1gw?purpose=inline)

[stratascratch.com](https://www.stratascratch.com/blog/how-to-customize-matplotlib-colors-for-better-plots/?utm_source=chatgpt.com)

### **Subplot syntax**

```python
fig, axes = plt.subplots(rows, columns)
```

Examples:

- `plt.subplots(1, 2)` → One row, two charts.
- `plt.subplots(2, 2)` → Two rows, two columns.
- `plt.subplots(3, 1)` → Three charts vertically.

# **17. Complete Practical Project — E-commerce Sales Visualization**

Let's create visualizations for a fictional electronics company.

### **Step 1: Import libraries**

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### **Step 2: Create sample dataset**

```python
data = {
    "Month": [
        "Jan", "Feb", "Mar", "Apr",
        "May", "Jun"
    ],

    "Revenue": [
        100000, 120000, 150000,
        130000, 180000, 200000
    ],

    "Profit": [
        20000, 25000, 30000,
        22000, 40000, 45000
    ],

    "Orders": [
        100, 120, 140, 125, 160, 180
    ]
}

df = pd.DataFrame(data)

print(df)
```

### **Step 3: Monthly revenue line chart**

```python
plt.figure(figsize=(9, 5))

plt.plot(
    df["Month"],
    df["Revenue"],
    marker="o",
    label="Revenue"
)

plt.title("Monthly Revenue Trend")
plt.xlabel("Month")
plt.ylabel("Revenue")

plt.legend()
plt.grid(True)

plt.show()
```

### **Step 4: Profit bar chart**

```python
plt.figure(figsize=(9, 5))

plt.bar(
    df["Month"],
    df["Profit"]
)

plt.title("Monthly Profit")
plt.xlabel("Month")
plt.ylabel("Profit")

plt.show()
```

### **Step 5: Revenue distribution histogram**

```python
sns.histplot(
    data=df,
    x="Revenue",
    bins=5,
    kde=True
)

plt.title("Revenue Distribution")
plt.show()
```

### **Step 6: Revenue box plot**

```python
sns.boxplot(
    data=df,
    y="Revenue"
)

plt.title("Revenue Outlier Analysis")
plt.show()
```

### **Step 7: Orders vs revenue scatter plot**

```python
sns.scatterplot(
    data=df,
    x="Orders",
    y="Revenue"
)

plt.title("Orders vs Revenue")
plt.show()
```

### **Step 8: Correlation heatmap**

```python
corr = df[
    ["Revenue", "Profit", "Orders"]
].corr()

sns.heatmap(
    corr,
    annot=True,
    cmap="coolwarm",
    fmt=".2f"
)

plt.title("Sales Performance Correlation")
plt.show()
```

### **Step 9: Save a visualization**

```python
plt.figure(figsize=(9, 5))

plt.plot(
    df["Month"],
    df["Revenue"],
    marker="o"
)

plt.title("Monthly Revenue")

plt.savefig(
    "monthly_revenue.png",
    dpi=300,
    bbox_inches="tight"
)

plt.show()
```

## **18. Matplotlib + Seaborn Quick Revision**

| Chart     | Matplotlib function  | Seaborn function                    |
| --------- | -------------------- | ----------------------------------- |
| Bar       | `plt.bar()`          | `sns.barplot()`                     |
| Line      | `plt.plot()`         | `sns.lineplot()`                    |
| Pie       | `plt.pie()`          | No standard dedicated pie function  |
| Histogram | `plt.hist()`         | `sns.histplot()`                    |
| Box       | `plt.boxplot()`      | `sns.boxplot()`                     |
| Scatter   | `plt.scatter()`      | `sns.scatterplot()`                 |
| Heatmap   | `plt.imshow()`       | `sns.heatmap()`                     |
| Area      | `plt.fill_between()` | No standard dedicated area function |

## **19. Best Practices for Data Visualization**

1. Choose a chart based on the business question.
2. Always provide a meaningful chart title.
3. Label both axes clearly.
4. Use legends when multiple data series are present.
5. Avoid unnecessary colors and decorative effects.
6. Avoid overcrowded charts.
7. Use consistent units and number formats.
8. Sort categories when it improves comparisons.
9. Avoid misleading axis scales.
10. Include context, such as time periods and targets.
11. Use pie charts only for a small number of categories.
12. Make sure visualizations support the correct business interpretation.

## **20. Practice Tasks**

Use an e-commerce sales dataset containing:

`Order_ID`, `Date`, `Product`, `Category`, `City`, `Quantity`, `Revenue`, `Profit`, `Discount`.

**Day 29 practical checklist**

0/13 completed

Create a bar chart showing product-wise revenue.

Create a horizontal bar chart showing city-wise sales.

Create a line chart showing monthly revenue.

Create a pie chart showing category contribution.

Create a donut chart showing product contribution.

Create a histogram of order revenue.

Create a box plot to identify potential outliers.

Create a scatter plot for discount vs profit.

Create a heatmap using numerical columns.

Create an area chart for monthly sales.

Customize charts with titles, labels and legends.

Create a figure containing four different charts.

Save your final charts as PNG files.

Reset checklist

## **21. Interview Questions and Answers**

**Q1. What is Matplotlib?**

Matplotlib is a Python library used to create charts, graphs and other visualizations.

**Q2. What is Seaborn?**

Seaborn is a statistical data visualization library built on Matplotlib.

**Q3. What is the difference between Matplotlib and Seaborn?**

Matplotlib provides extensive chart customization, while Seaborn provides a convenient high-level interface for statistical visualization.

**Q4. Which chart is best for comparing product sales?**

A bar chart.

**Q5. Which chart is used to show monthly sales trends?**

A line chart.

**Q6. What is a histogram?**

A histogram shows the frequency distribution of numerical data using intervals called bins.

**Q7. What is a box plot?**

A box plot summarizes numerical data using quartiles, median, whiskers and potential outliers.

**Q8. What is a scatter plot?**

A scatter plot shows the relationship between two numerical variables using individual points.

**Q9. What is a heatmap?**

A heatmap represents numerical values through colors, commonly used for correlation matrices.

**Q10. What is the difference between a pie chart and a donut chart?**

A donut chart is a pie chart with a hollow center.

**Q11. What is&#x20;**`plt.figure()`**&#x20;used for?**

It creates a new figure and allows customization of its size and other properties.

**Q12. What is&#x20;**`plt.subplots()`**&#x20;used for?**

It creates a figure and one or more plotting areas for displaying multiple charts.

**Q13. Why are labels and titles important?**

They explain what the visualization represents and make it easier to understand.

**Q14. What is a legend?**

A legend identifies the different data series represented in a chart.

**Q15. How do you save a Matplotlib chart?**

Using `plt.savefig("filename.png")`.

## **22. Key Takeaways**

- Matplotlib and Seaborn are essential Python visualization libraries.
- Bar charts compare categories.
- Line charts display trends over time.
- Pie and donut charts show part-to-whole contribution.
- Histograms display numerical distributions.
- Box plots help identify potential outliers.
- Scatter plots show relationships between numerical variables.
- Heatmaps display numerical patterns using colors.
- Area charts emphasize changes in magnitude over time.
- Figure customization makes charts professional and understandable.
- Titles, labels and legends communicate the meaning of visualizations.

## **Day 29 — Learning Outcome**

Completed

You should now be able to select appropriate charts, create visualizations using Matplotlib and Seaborn, customize figures, and communicate analytical results visually.

**Next: Day 30 — Data Storytelling & Dashboard Presentation**

- Turning charts into a business story.
- Presenting findings to management.
- Dashboard design and layout.
- KPI selection and presentation.
- Communicating recommendations.
- Building a final analytical presentation.
