# **Day 27 — Exploratory Data Analysis (EDA)**



Phase 7 — Data Visualization

Day 27



## **1. What is Exploratory Data Analysis (EDA)?**

**Exploratory Data Analysis (EDA)** is the process of examining, summarizing, cleaning, and visualizing a dataset to understand its structure, identify patterns, detect anomalies, and discover useful business insights before performing further analysis or building machine learning models.

In simple words:

**EDA means understanding your data before making decisions from it.**

### **Why is EDA important?**

- Understand the dataset and its structure.
- Identify missing values and duplicate records.
- Detect unusual values and outliers.
- Understand data distribution.
- Find relationships between variables.
- Discover business trends and patterns.
- Prepare reliable data for further analysis.

### **Real-world business example**

Imagine an electronics e-commerce company wants to understand its sales performance.

Its dataset contains:

| Order_ID | Product | City   | Quantity | Revenue |
| -------- | ------- | ------ | -------- | ------- |
| 101      | Laptop  | Indore | 2        | 100000  |
| 102      | Mobile  | Mumbai | 3        | 60000   |
| 103      | Laptop  | Delhi  | 1        | 50000   |
| 104      | Tablet  | Indore | 4        | 80000   |
| 105      | Mobile  | Pune   | 2        | 40000   |

Using EDA, an analyst can investigate:

- Which product generates the highest revenue?
- Which city has the most sales?
- What is the average order value?
- Are there unusually large orders?
- Is quantity related to revenue?

## **2. EDA Workflow**

Your learning workflow is:

**01**

**DATASET**

Load and understand the data

**02**

**UNIVARIATE ANALYSIS**

Study one variable at a time

**03**

**BIVARIATE ANALYSIS**

Study relationships between two variables

**04**

**MULTIVARIATE ANALYSIS**

Study three or more variables together

**05**

**CORRELATION**

Measure relationships between numerical variables

**06**

**PATTERNS**

Identify trends, distributions and unusual behavior

**07**

**INSIGHTS**

Convert findings into business recommendations

## **3. Univariate Analysis**

### **Definition**

**Univariate analysis** means analyzing one variable or column at a time to understand its characteristics, distribution, and behavior.

"Uni" means one, and "Variate" means variable.

### **Example**

Suppose we have the following sales values:

`10000, 15000, 12000, 18000, 25000, 15000`

We want to analyze only the Revenue column.

Questions:

- What is the average revenue?
- What is the highest revenue?
- What is the lowest revenue?
- Which revenue value occurs most frequently?
- How are the revenue values distributed?

### **Common statistical measurements**

| Measurement        | Meaning                         |
| ------------------ | ------------------------------- |
| Mean               | Average value                   |
| Median             | Middle value                    |
| Mode               | Most frequent value             |
| Minimum            | Smallest value                  |
| Maximum            | Largest value                   |
| Range              | Maximum − Minimum               |
| Standard deviation | Measures spread around the mean |
| Variance           | Squared measure of spread       |

### **Python example using Pandas**

```
import pandas as pddf = pd.read_csv("sales.csv")# Analyze one columnprint(df["Revenue"].describe())# Individual calculationsprint("Mean:", df["Revenue"].mean())print("Median:", df["Revenue"].median())print("Mode:", df["Revenue"].mode()[0])print("Minimum:", df["Revenue"].min())print("Maximum:", df["Revenue"].max())print("Standard Deviation:", df["Revenue"].std())
```

### **Visualizations used**

[3.8. Histograms — Introduction to College Engineering](https://images.openai.com/static-rsc-4/5RPfyL8AaslvMV_IznuvtQnrKWfX5-bKwLB8o_rnsskK6ZBLWQ4CCZN8xWyf3rF4YIs85pGFgR04gVIPCFtAZWMn-4-ebEifvlvDjCCZh8BPJwrnN8H1IXvi0Gz-HhdRkunDxcd4YF5mrWIqZrZNg7jBsm_IJOqYPaeLZtN5N9Q?purpose=inline)

**Histogram**

Shows the frequency distribution of numerical data.

[Communicating data effectively with data visualization - Part 13 (Box and Whisker Diagrams) — Mark Bounthavong](https://images.openai.com/static-rsc-4/4PkbnK4YRnsMU5yxmElI9sA-5E4FLmBVv2R77bneh6y8ZFkHdF5bOjVjf93FvS3ZCBS0z7vBWTz1GidyLEHXwEkzgp_s4Yi5MT6gvWSQjSAirRYpxhqCaSwgF6Dy_cNPVxxF2NRYxacgZOQdTxkiN3DsTCf5WopqH1aP8IQC8j0?purpose=inline)

**Box Plot**

Shows median, quartiles, spread and potential outliers.

[Maße der zentralen Tendenz: Definition & Beispiele • Statologie](https://images.openai.com/static-rsc-4/KZT_kIhL9tpW5SWZs_BPBxpNyPEksPeC8m9M2oZLLvnB6HGMMbVkpLSMsD1MrbxTuhTceZKrKSh7ErX-QD0KJOOVGFOnJupH8syncylxBO17O0DGRMP26i_qR361NUFBIQhNECAt8IBkrMerLFyu3-nX7lVAdddOGa3iHL9qABI?purpose=inline)

**Bar Chart**

Compares categories, such as product counts.

[Show Normal Distribution in Statistics using Python](https://images.openai.com/static-rsc-4/9ooxxt1S1BcNvD5mL1R2WEEA9onSW4JC9XPV2z_llF81NnaTGkHsWAzxF-DmUK_iP3El7fUERGvtO-b0rZqFosL-wF-qPlGp1IpYiNf0dGyX_wKCj8VCgOO__zX6qoglw9VrBdyLllzN_FIvLC87Dhbt77OyQrp1HzRvy4FaVKQ?purpose=inline)

**Density Plot**

Shows the estimated shape of a numerical distribution.

**Business application:** A sales analyst analyzes the Revenue column to understand average sales, highest sales and sales variability.

**Remember:** Univariate analysis examines only one variable at a time.

## **4. Bivariate Analysis**

### **Definition**

**Bivariate analysis** is the process of analyzing two variables together to understand whether a relationship or association exists between them.

"Bi" means two.

### **Example**

An e-commerce company wants to understand the relationship between:

- Advertising expenditure
- Sales revenue

| Advertising Spend | Sales Revenue |
| ----------------- | ------------- |
| 1000              | 5000          |
| 2000              | 9000          |
| 3000              | 13000         |
| 4000              | 17000         |
| 5000              | 21000         |

Questions:

- Does revenue increase when advertising expenditure increases?
- Is there a relationship between price and quantity sold?
- Do customers who spend more place larger orders?

### **Python example**

```
# Relationship between two variablesprint(df[["Advertising_Spend", "Revenue"]].corr())# Group revenue by productprint(df.groupby("Product")["Revenue"].mean())
```

### **Visualizations used**

[Graph & Chart Types for Data Visualisation: How to Choose the Right One?](https://images.openai.com/static-rsc-4/qnefo5A29vMQfyPwXDsawC-1yGjdlJPQ0wvT2D02-1tJQugCQ6s7Vja4jQnj7SWarywFOPhgQaExfhlfXs5v09b5po25O6l39HzjY0Yyyod1t357D5pjQ4UBYnVBjwvjiHRFt6iW52i-VAt-Ff7ftHSuOHAry-aLj9ziZW2F1rE?purpose=inline)

**Scatter Plot**

Examines relationships between two numerical variables.

[Python:Matplotlib | pyplot | .boxplot() | Codecademy](https://images.openai.com/static-rsc-4/zgkIv4xpvhPS4iMsDzG7xYEp8Y2P2LHT8okJy0SYd5nyiWG_Ou7uqIJu9nll3Q-TjyJBLzuIhCQpnhV_ZGUFydW8Ed3YmhywlPLpjnXobci0dWC2UufVtS-MMxHT_yW00rrbwLHCW-L-lTtvDKLesRxCGg3pTlO6Egkf1eEVtDs?purpose=inline)

**Box Plot**

Compares numerical distributions across categories.

[Pandas 101: A Practical Guide for Absolute Beginners | Proclus Academy](https://images.openai.com/static-rsc-4/07fXLOG5Q1t5mZ5-jHwas8GV9hdaZFHxIGC45-LonqwDRkeNplFYNvG7AkoSvRuLw24pbQ3sCQXxAdBnQQKAo9Gg93Y8qeZw2yZv7lsfU2BVJ7O6RIGMHwHpzYvv6rZDbXJeL1PN_0Vzxp9oLl3qisOuZw3mm75cDkN9bWIf0OA?purpose=inline)

**Grouped Bar Chart**

Compares values across two categorical dimensions.

[How to Make a Line Chart in Google Sheets: Step-by-Step Guide | Datapad](https://images.openai.com/static-rsc-4/NHx9FGK-YWaykOGFDOabu1c7MTM00mkFNsYG_wWJwmvWZwM4CVtBtdorUcUZXZEYUnL0epnQvMxOS1vY8R8Qke8Lt9whxDQwWir5M52uh4GwKZp-1_d1ZTBhFpdhBneSduyxrEiNuZYDGnFG1qKwgyfc8PL1FvvytmntCENESTE?purpose=inline)

**Line Chart**

Compares how numerical values change over time.

**Business application:** A company investigates whether higher advertising expenditure is associated with higher sales revenue.

**Remember:** Bivariate analysis examines two variables together.

## **5. Multivariate Analysis**

### **Definition**

**Multivariate analysis** means analyzing three or more variables simultaneously to understand complex relationships and patterns.

### **Example**

An e-commerce company wants to understand how different factors affect sales.

Variables:

- Advertising Spend
- Product Price
- Discount
- Quantity Sold
- Customer Age
- Revenue

Instead of studying only advertising and revenue, the analyst studies all these factors together.

### **Business questions**

- How do advertising spend and discount affect revenue?
- Does product price influence quantity sold?
- Which customer age group generates the highest revenue?
- Which combination of city, product and discount produces the highest sales?

### **Python example**

```
# Select multiple numerical columnsdata = df[    ["Advertising_Spend",     "Product_Price",     "Discount",     "Quantity",     "Revenue"]]# Correlation between multiple variablesprint(data.corr())# Group analysis using multiple dimensionsresult = df.groupby(    ["City", "Product"])["Revenue"].sum()print(result)
```

### **Common visualizations**

[Customer Analysis: Customer Segmentation Using PCA-Kmeans Algorithm | by Gama Gilang Adiarte | Medium](https://images.openai.com/static-rsc-4/jNOxzva2sJwKy9OuDkRGES3NZ7Li-a337HXOCBGRkSQYK4Mjv90bOHtS7y3zA88v3YvF9VsbJ9iDbKZSex7aneqgEn7qwEZenEEa7uNQsi5I2GYmjMQ_tNhI6nOaTG8evcmYx1PWgO-GW9PlBGMZiiOATrMysnE-ZVOUsswijfU?purpose=inline)

**Heatmap**

Shows relationships between many numerical variables.

[散点图scatter — 新溪-gordon V2026.03 文档](https://images.openai.com/static-rsc-4/VMrtCcHNmcovjKIWlPDWlxZDPmy2_viRGWmW7qp2lPF-DpkIZlO2raQCqsrrxHgTlhsZBakS5AmIw9X_7gNbvrXQEWLwF85J1QpCn9tiZ7Plit_Njy7Vpg7d2TYK3YK9ya5blvEZfCVNZ2I_SPehkfNCkrNwgYmtki9XXcujMrY?purpose=inline)

**Pair Plot**

Displays pairwise relationships across several variables.

[Power BI Bubble Chart | How to Construct a Bubble chart in Power BI](https://images.openai.com/static-rsc-4/meAFDYIhUodZc007Eqxj0iJdPvbpT7b3vLcv4uSGot6n2ZjpYU2fLcQYEIs5MDJ8r6KP5GTB6e41MuwY04UZh4jx8yy2u8UcWfhlK86wB-gCE1pudQM3pzfkyzXwc9-13jjuUVt_oeezUTI4icYLOUd7TTA5zgTCWjb-cO746Wo?purpose=inline)

**Bubble Chart**

Uses position and bubble size to compare multiple dimensions.

[Chart visualization — pandas  documentation](https://images.openai.com/static-rsc-4/IMPsUch7HxsKtUvW-zxjIkYqY7ZGaVPbX62FNlzqsaDm06s-0H4hbBDzd5pM_LWQ_5Wtq2PxqYqce61j8jytOPuWuVI4BEsWYI6up2rnL58MlxHjUiv3WcOyyOpvkUK2N6rbMqIrwM4GXebL8ahIVQkFnQZWaiyliBpitkP--sw?purpose=inline)

**Parallel Coordinates**

Compares multiple variables across observations.

**Business application:** Identify which combination of product, city, customer segment and discount generates the highest profit.

**Remember:** Multivariate analysis examines three or more variables together.

## **6. Distribution Analysis**

### **Definition**

Distribution analysis helps us understand how values are spread across a dataset.

It answers questions such as:

- Are most sales values low or high?
- Are values concentrated around the average?
- Is the distribution symmetrical?
- Are there unusually high or low values?

### **Types of distributions**

**1. Normal Distribution**

A symmetrical, bell-shaped distribution where most observations are around the mean.

[What is Mode in Statistics? Definition, Formulas & Examples](https://images.openai.com/static-rsc-4/-P6HrUAQvP9QjBxiEgY4YfPL5H2HWMomfJia7x4hdjwdY9UWb79BvUCHIqOxBEpeTUJNtGOYrah5m8jaovfmT4-XSUa1rPSonZ6ozzdu9moWAMUEWtEoXgALjoi2sAmgIfgKeBptft_oyDujZXajIfSZyAgEktRopptjst2P2AI?purpose=inline)

[statisticsfundamentals.com](https://statisticsfundamentals.com/descriptive-statistics/mode/?utm_source=chatgpt.com)

Example: A measurement that is approximately normally distributed in a population.

**2. Right-Skewed Distribution (Positive Skewness)**

Most values are relatively low, but a few very high values create a long right tail.

[Introduction to Descriptive Statistics  - Research | theCompleteMedic](https://images.openai.com/static-rsc-4/OYfuOQWWcZTSLsIFuMn4PbVkgjrUMkWrmUOqL-3mYp8CFBLDH_ewK7EgquE1eHgqex1uGubZkZRtFg7zhz4VUYr0AbLCMATss0JSj6LH6aY-mx50jDKyJq2YCFjaDI-tlWvXpOnxVwA_R6tv0bOLNGGaiY1oSmrLgUUgt4-5FV4?purpose=inline)

[thecompletemedic.com](https://thecompletemedic.com/research/descriptive-statistics?utm_source=chatgpt.com)

Example: Customer spending, where a small number of customers spend much more than most.

**3. Left-Skewed Distribution (Negative Skewness)**

Most values are relatively high, but a few very low values create a long left tail.

[📈 Why Distribution Shape is the Personality Test of Your Data | by Gdatawell | Medium](https://images.openai.com/static-rsc-4/3B1vejVrMUwFvsejzsfrKXsK0V34lQLPqIpKGoHeNzWdgKJiKnqpFFdmVQp8qJVFSaR0Q5A6YbnbyQcN0eMis9bAcpW1OGNV0_Fgu2Yw5JUb6md2R3QSgQeLkACqGgvo994ClhNcLHMExKhZeA6O2e20TcxnudQJdcgLdj0tPB0?purpose=inline)

[medium.com](https://medium.com/%40Gayathri_krish/why-distribution-shape-is-the-personality-test-of-your-data-4f7800db953d?utm_source=chatgpt.com)

Example: An easy exam where most students score high and a few score very low.

### **Python example**

```
import matplotlib.pyplot as plt# Histogramplt.hist(df["Revenue"], bins=10)plt.title("Revenue Distribution")plt.xlabel("Revenue")plt.ylabel("Frequency")plt.show()# Skewnessprint("Skewness:", df["Revenue"].skew())# Kurtosisprint("Kurtosis:", df["Revenue"].kurt())
```

### **Important concepts**

| Concept       | Meaning                                                    |
| ------------- | ---------------------------------------------------------- |
| Symmetrical   | Both sides of distribution are similar                     |
| Skewness      | Measures distribution asymmetry                            |
| Positive skew | Longer right tail                                          |
| Negative skew | Longer left tail                                           |
| Kurtosis      | Describes tail heaviness relative to a normal distribution |

**Business application:** A retail company studies its order-value distribution to decide whether to use average order value or median order value when describing typical customer spending.

## **7. Outlier Analysis**

### **Definition**

An **outlier** is a data point that is unusually far away from most other observations.

Outliers can occur because of:

- Data entry errors.
- Measurement errors.
- Unusual business transactions.
- Fraudulent activities.
- Genuine exceptional events.

### **Example**

Monthly order values:

`1000, 1200, 1100, 1300, 1250, 15000`

Here, 15000 is much higher than the other values and may be an outlier.

However, it should not automatically be deleted. It could be a genuine bulk order.

### **Method 1: IQR Method**

IQR stands for Interquartile Range.

- Q1 = 25th percentile.
- Q3 = 75th percentile.
- IQR = Q3 − Q1.

Outlier boundaries:

\\[ Lower = Q1 - 1.5 \times IQR \\]

\\[ Upper = Q3 + 1.5 \times IQR \\]

Values outside these boundaries are potential outliers.

[What is an Outliers?? How To handle it??](https://images.openai.com/static-rsc-4/bKRJy6MX8F2t5mVs-3EtqBoFhlwVlt1DUHAR4ZGgIOokuyrPSYpEyPBs6_aT54MvbtvYWcKR1sv0c4mdbohA3QD20WgyNxfnAYVCg3crPKfDQradFqCd9O1bqywQtsOsa8Ndalv13Jl2W-uSLdYTmW0z7_sTsN1LoHqrPNOVdaA?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/what-outliers-how-handle-dishant-kharkar?utm_source=chatgpt.com)

### **Python example**

```
Q1 = df["Revenue"].quantile(0.25)Q3 = df["Revenue"].quantile(0.75)IQR = Q3 - Q1lower = Q1 - 1.5 * IQRupper = Q3 + 1.5 * IQRoutliers = df[    (df["Revenue"] < lower) |    (df["Revenue"] > upper)]print(outliers)
```

### **Method 2: Z-Score**

Z-score measures how many standard deviations a value is away from the mean.

\\[ Z = \frac{x-\mu}{\sigma} \\]

Where:

- \\(x\\) = Individual value
- \\(\mu\\) = Mean
- \\(\sigma\\) = Standard deviation

A common rule of thumb is that absolute Z-scores greater than 3 may indicate potential outliers, particularly when the distribution is approximately normal.

```
from scipy.stats import zscoredf["Z_Score"] = zscore(df["Revenue"])outliers = df[    df["Z_Score"].abs() > 3]print(outliers)
```

### **How should an analyst handle outliers?**

1. Check whether the value is a data entry error.
2. Verify the value against the original source.
3. Determine whether it is a genuine business event.
4. Correct invalid values where evidence supports correction.
5. Consider transformation or robust statistical methods.
6. Remove data only when there is a justified reason.

**Business application:** Detect unusually large transactions that might indicate bulk purchases, fraud or data-entry errors.

**Remember:** An outlier is not necessarily an error.

## **8. Correlation Analysis**

### **Definition**

**Correlation analysis** measures the strength and direction of the relationship between two numerical variables.

For example:

- Advertising spend and sales revenue.
- Product price and quantity sold.
- Study hours and examination scores.

### **Correlation coefficient**

Pearson correlation coefficient ranges from -1 to +1.

| Correlation | Interpretation                      |
| ----------- | ----------------------------------- |
| +1          | Perfect positive linear correlation |
| +0.7        | Strong positive linear relationship |
| +0.3        | Weak positive linear relationship   |
| 0           | No linear correlation               |
| -0.3        | Weak negative linear relationship   |
| -0.7        | Strong negative linear relationship |
| -1          | Perfect negative linear correlation |

These strength descriptions are general guidelines, not universal cutoffs.

### **Types of correlation**

**1. Positive Correlation**

When one variable increases, the other tends to increase.

Example: Advertising expenditure and sales revenue.

**2. Negative Correlation**

When one variable increases, the other tends to decrease.

Example: Product price and quantity demanded, in some markets.

**3. No Linear Correlation**

There is no clear linear relationship between the variables.

Drag points

2468102468\\(X\\)\\(Y\\)

Linear correlation is positive (r = 0.98).

NegativeNear zeroPositive

Give feedback

### **Python example**

```
# Pearson correlationcorrelation = df["Advertising_Spend"].corr(    df["Revenue"])print("Correlation:", correlation)
```

### **Correlation matrix**

```
corr_matrix = df[    ["Advertising_Spend",     "Product_Price",     "Quantity",     "Revenue",     "Profit"]].corr()print(corr_matrix)
```

### **Correlation heatmap**

```
import seaborn as snsimport matplotlib.pyplot as pltsns.heatmap(    corr_matrix,    annot=True,    cmap="coolwarm",    fmt=".2f")plt.title("Correlation Heatmap")plt.show()
```

[Correlation Heatmap Python | Seaborn Correlation Matrix Tutorial & Generator - Plotivy](https://images.openai.com/static-rsc-4/AA_y3rlHMpTXfOgpORixjPcnLuEp_gbrbrLTGTF83zHubFDE1Spjaj6s_P9rvzrZScR6GTxPG6iQlgzVVqUcQ4bkddxwH6jxQJ5iDbLbNBJcXLULWXcqLIzR2BzteygchxXOCVrXRuimS69E9FQ8B2LSTUv68LiDb-J-HVxTe30?purpose=inline)

[plotivy.app](https://plotivy.app/charts/heatmap?utm_source=chatgpt.com)

### **Important: Correlation does not mean causation**

If advertising expenditure and sales revenue increase together, it does not automatically prove that advertising caused the sales increase.

Other factors might influence both:

- Seasonal demand.
- Discounts.
- Market conditions.
- Product availability.

**Business application:** Identify which numerical variables are associated with revenue or profit and investigate those relationships further.

## **9. Univariate vs Bivariate vs Multivariate**

| Feature       | Univariate                    | Bivariate                      | Multivariate                        |
| ------------- | ----------------------------- | ------------------------------ | ----------------------------------- |
| Variables     | One                           | Two                            | Three or more                       |
| Purpose       | Understand one variable       | Find relationships             | Understand complex relationships    |
| Example       | Revenue                       | Price vs Revenue               | Price, Discount, Quantity, Revenue  |
| Common chart  | Histogram                     | Scatter plot                   | Heatmap, Pair plot                  |
| Main question | What does the data look like? | How are two variables related? | How do multiple variables interact? |

## **10. Complete EDA Practical Project Using Python**

Let's analyze an electronics e-commerce dataset.

### **Step 1: Import libraries and load data**

```
import pandas as pdimport numpy as npimport matplotlib.pyplot as pltimport seaborn as snsdf = pd.read_csv("sales.csv")print(df.head())
```

### **Step 2: Understand the dataset**

```
print(df.shape)print(df.columns)print(df.dtypes)print(df.info())print(df.describe())
```

### **Step 3: Check data quality**

```
# Missing valuesprint(df.isnull().sum())# Duplicate recordsprint(df.duplicated().sum())# Remove duplicates if appropriatedf = df.drop_duplicates()
```

### **Step 4: Univariate analysis**

```
print(df["Revenue"].describe())sns.histplot(df["Revenue"], kde=True)plt.title("Revenue Distribution")plt.show()
```

### **Step 5: Bivariate analysis**

```
sns.scatterplot(    data=df,    x="Advertising_Spend",    y="Revenue")plt.title("Advertising Spend vs Revenue")plt.show()
```

### **Step 6: Multivariate analysis**

```
selected = df[    ["Advertising_Spend",     "Product_Price",     "Quantity",     "Revenue",     "Profit"]]sns.pairplot(selected)plt.show()
```

### **Step 7: Distribution analysis**

```
print("Skewness:", df["Revenue"].skew())sns.histplot(df["Revenue"], kde=True)plt.show()
```

### **Step 8: Outlier analysis**

```
sns.boxplot(x=df["Revenue"])plt.title("Revenue Outlier Analysis")plt.show()
```

### **Step 9: Correlation analysis**

```
corr = selected.corr()sns.heatmap(    corr,    annot=True,    cmap="coolwarm")plt.title("Correlation Analysis")plt.show()
```

### **Step 10: Generate business insights**

After analyzing the data, an analyst might report findings such as:

| Analysis     | Example insight                                                  |
| ------------ | ---------------------------------------------------------------- |
| Univariate   | Most orders fall within a particular revenue range               |
| Bivariate    | Higher advertising spend is associated with higher revenue       |
| Multivariate | Discounts and product categories show different revenue patterns |
| Distribution | Revenue is right-skewed                                          |
| Outlier      | A few orders have unusually high values                          |
| Correlation  | Quantity and revenue have a positive relationship                |

These are examples of possible findings, not conclusions from an actual dataset. Your conclusions must come from the data you analyze.

## **11. Best Practices for EDA**

1. Always understand the business problem before exploring data.
2. Check column names and data types first.
3. Check missing values and duplicate records.
4. Analyze numerical and categorical variables separately.
5. Use suitable charts for each type of analysis.
6. Investigate outliers before removing them.
7. Check correlation, but do not assume causation.
8. Validate surprising findings against the original data.
9. Document important observations.
10. Convert findings into actionable business insights.

## **12. Quick Revision**

| Topic        | Remember                                        |
| ------------ | ----------------------------------------------- |
| EDA          | Understand data before making decisions         |
| Univariate   | One variable                                    |
| Bivariate    | Two variables                                   |
| Multivariate | Three or more variables                         |
| Distribution | How values are spread                           |
| Skewness     | Distribution asymmetry                          |
| Outlier      | Unusually distant observation                   |
| IQR          | Q3 − Q1                                         |
| Z-score      | Standard deviations from the mean               |
| Correlation  | Strength and direction of a linear relationship |
| Heatmap      | Visual representation of a matrix               |
| Pair plot    | Pairwise relationships between variables        |

## **13. Practice Tasks**

Use an e-commerce sales dataset containing columns such as `Order_ID`, `Product`, `City`, `Quantity`, `Product_Price`, `Advertising_Spend`, `Revenue`, and `Profit`.

**EDA practical checklist**

0/12 completed

Load the sales dataset using Pandas.

Check dataset shape, columns and data types.

Calculate mean, median and mode of Revenue.

Create a histogram of Revenue.

Create a box plot to identify potential outliers.

Analyze Product_Price vs Quantity using a scatter plot.

Perform multivariate analysis using a pair plot.

Calculate the skewness of Revenue.

Find outliers using the IQR method.

Calculate the correlation matrix.

Create a correlation heatmap.

Write five business insights based on your findings.

Reset checklist

## **14. Interview Questions and Answers**

**Q1. What is EDA?**

EDA is the process of exploring, summarizing and visualizing data to understand patterns, relationships, anomalies and data quality.

**Q2. What is the difference between univariate and bivariate analysis?**

Univariate analysis studies one variable, while bivariate analysis studies the relationship between two variables.

**Q3. What is multivariate analysis?**

It examines three or more variables simultaneously to understand complex relationships.

**Q4. What is a distribution?**

A distribution describes how frequently different values occur and how observations are spread.

**Q5. What is skewness?**

Skewness measures the asymmetry of a data distribution.

**Q6. What is an outlier?**

An observation that is unusually far from the majority of observations.

**Q7. What is IQR?**

Interquartile Range is the difference between the third quartile and the first quartile.

**Q8. What is a Z-score?**

It indicates how many standard deviations a value is away from the mean.

**Q9. What is correlation?**

Correlation measures the strength and direction of a linear relationship between two numerical variables.

**Q10. What is the difference between positive and negative correlation?**

Positive correlation means two variables tend to move in the same direction; negative correlation means they tend to move in opposite directions.

**Q11. Does correlation prove causation?**

No. Correlation indicates an association, not necessarily a cause-and-effect relationship.

**Q12. Which charts are commonly used in EDA?**

Histograms, box plots, scatter plots, bar charts, pair plots and correlation heatmaps.

## **15. Key Takeaways**

- EDA is one of the most important steps in Data Analytics.
- Univariate analysis helps understand individual variables.
- Bivariate analysis helps identify relationships between two variables.
- Multivariate analysis helps understand multiple factors together.
- Distribution analysis explains how data is spread.
- Outlier analysis identifies unusual observations.
- Correlation analysis measures relationships between numerical variables.
- The ultimate goal of EDA is to convert raw data into meaningful business insights.

## **Day 27 completed**

Your EDA learning outcome

**Dataset → Explore → Analyze → Detect Patterns → Generate Insights**\
You should now be able to perform basic exploratory data analysis using Pandas, Matplotlib and Seaborn.

**Next: Day 28 — Business Data Visualization**

- Choosing the right chart for business problems
- KPI visualization
- Dashboard design
- Data storytelling
- Business reporting and presenting insights
