# **Day 28 — Business Insight Generation**



Phase 7 — Data Visualization

Day 28



## **1. What is Business Insight Generation?**

**Business Insight Generation** is the process of converting raw data, analytical findings and observations into meaningful business conclusions and actionable recommendations.

In simple words:

**A Data Analyst should not just explain what happened. They should explain why it happened, what impact it has on the business, and what the business should do next.**

For example:

A sales dashboard shows that monthly sales increased.

A basic analyst reports:

"Sales increased this month."

A business-focused analyst explains:

"Sales increased by 18% compared with the previous month, primarily driven by higher laptop sales in the enterprise customer segment. This indicates growing business demand and creates an opportunity to introduce targeted enterprise offers and cross-selling strategies."

The second statement is more valuable because it explains the finding and suggests an action.

## **2. Business Insight Generation Framework**

Your learning framework:

01

**OBSERVATION**

What happened?

Sales increased by 18%.

02

**ANALYSIS**

Why did it happen?

Laptop sales from enterprise customers increased.

03

**BUSINESS IMPACT**

Why does it matter?

Enterprise customers are becoming a larger revenue contributor.

04

**RECOMMENDATION**

What should the business do?

Develop enterprise-focused offers and cross-selling campaigns.

Let's understand each step.

## **3. Step 1 — Observation**

### **Definition**

Observation means identifying what is happening in the dataset using numbers, metrics, charts, dashboards and reports.

It is the first step in generating a business insight.

### **Examples**

| Observation                       | What it tells us                   |
| --------------------------------- | ---------------------------------- |
| Sales increased by 15%            | Sales are growing                  |
| Profit decreased by 8%            | Profitability is declining         |
| Customer retention dropped by 10% | More customers are leaving         |
| Website traffic increased by 25%  | More visitors are coming           |
| Product returns increased by 12%  | Returns are becoming more frequent |

### **Python example**

Suppose we have monthly sales data:

```
import pandas as pddata = {    "Month": ["January", "February", "March"],    "Sales": [100000, 120000, 150000]}df = pd.DataFrame(data)print(df)
```

Calculate sales growth:

```
df["Growth_%"] = df["Sales"].pct_change() * 100print(df)
```

Output:

| Month    | Sales   | Growth % |
| -------- | ------- | -------- |
| January  | 100,000 | —        |
| February | 120,000 | 20%      |
| March    | 150,000 | 25%      |

**Observation:** Sales increased by 25% in March compared with February.

### **Remember**

Observation answers:

- What happened?
- How much did it change?
- When did it happen?
- Where did it happen?

## **4. Step 2 — Analysis**

### **Definition**

Analysis means investigating the data to understand the reasons, contributing factors and relationships behind an observation.

Observation tells us what happened.

Analysis helps us understand why it happened.

### **Example**

Observation:

"Sales increased by 25% in March."

Now investigate:

- Which product generated the most sales?
- Which city contributed the highest revenue?
- Which customer segment purchased more?
- Did a promotional campaign increase orders?
- Did the number of customers increase?

### **Python example**

```
# Sales by productproduct_sales = df.groupby(    "Product")["Revenue"].sum().sort_values(ascending=False)print(product_sales)
```

Analyze sales by customer segment:

```
segment_sales = df.groupby(    "Customer_Segment")["Revenue"].sum()print(segment_sales)
```

Analyze sales by city:

```
city_sales = df.groupby(    "City")["Revenue"].sum().sort_values(ascending=False)print(city_sales)
```

### **Example analytical finding**

| Customer Segment | Previous Sales | Current Sales |
| ---------------- | -------------- | ------------- |
| Retail           | ₹4,00,000      | ₹4,50,000     |
| Corporate        | ₹3,00,000      | ₹4,50,000     |
| Wholesale        | ₹2,00,000      | ₹2,50,000     |

The corporate segment has increased its sales from ₹3 lakh to ₹4.5 lakh, a 50% increase.

**Analysis:** Corporate customers contributed significantly to the overall sales growth.

### **Remember**

Analysis answers:

- Why did it happen?
- Which factors contributed?
- Which segment performed best?
- What changed compared with the previous period?
- Is there a pattern or relationship?

## **5. Step 3 — Business Impact**

### **Definition**

Business impact explains why an analytical finding matters to the organization.

It connects data results with business outcomes such as:

- Revenue growth
- Profitability
- Customer retention
- Operational efficiency
- Cost reduction
- Customer satisfaction
- Market opportunities
- Business risks

### **Example**

Observation:

"Corporate sales increased by 50%."

Analysis:

"Corporate sales increased from ₹3 lakh to ₹4.5 lakh."

Business impact:

"The corporate segment is becoming a stronger revenue contributor, creating an opportunity to grow high-value business accounts."

### **Business impact examples**

| Finding                     | Possible business impact             |
| --------------------------- | ------------------------------------ |
| Revenue increased           | Potential business growth            |
| Profit margin declined      | Reduced profitability                |
| Customer churn increased    | Risk of recurring revenue loss       |
| Inventory increased         | Higher storage costs or excess stock |
| Delivery time increased     | Lower customer satisfaction          |
| Website conversion improved | More visitors becoming customers     |

**Important:** Business impact should be supported by evidence. Do not assume that higher revenue automatically means higher profit.

### **Remember**

Business impact answers:

- Why should management care?
- How does this affect revenue or profit?
- What opportunity has been identified?
- What risk should the business address?

## **6. Step 4 — Recommendation**

### **Definition**

A recommendation is a practical action suggested by an analyst based on the findings and business impact.

It tells the business what it should consider doing next.

### **Example**

Observation:

"Corporate sales increased by 50%."

Analysis:

"Corporate customers purchased more laptops and accessories."

Business impact:

"The corporate segment is becoming an important revenue contributor."

Recommendation:

"Introduce corporate product bundles, dedicated account-management support and targeted cross-selling campaigns to increase repeat purchases."

### **Examples of recommendations**

| Business problem     | Recommendation                                   |
| -------------------- | ------------------------------------------------ |
| Sales declining      | Review pricing, demand and marketing performance |
| High customer churn  | Introduce retention campaigns                    |
| Low profit margin    | Review discounts and operating costs             |
| High product returns | Investigate product quality and descriptions     |
| Slow deliveries      | Optimize logistics and inventory placement       |
| Low conversion rate  | Improve website checkout and product pages       |

### **Remember**

Recommendations should be:

- Specific
- Actionable
- Supported by data
- Relevant to business objectives
- Measurable where possible

## **7. Weak Observation vs Analyst-Level Insight**

This is one of the most important skills for a Data Analyst.

| Weak statement             | Analyst-level statement                                                                                                                |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Sales increased.           | Sales increased by 18% compared with the previous month, primarily driven by corporate laptop purchases.                               |
| Profit decreased.          | Profit declined by 12% despite revenue growth, indicating that rising discounts or costs may be affecting margins.                     |
| Customers are leaving.     | Customer churn increased from 5% to 9%, highlighting a potential retention issue that requires investigation.                          |
| Website traffic increased. | Website traffic increased by 30%, but conversions remained flat, suggesting that additional traffic is not translating into purchases. |
| Product sales are low.     | Tablet sales declined by 20% across major cities, suggesting a need to investigate pricing, competition and customer demand.           |

Notice the difference: an analyst-level statement includes a measurable result, context, interpretation and often a business action.

## **8. Important Business Metrics for Insight Generation**

A good analyst should understand the metrics behind business performance.

### **Sales and revenue metrics**

| Metric                    | Formula                                                 |
| ------------------------- | ------------------------------------------------------- |
| Total Revenue             | Sum of sales revenue                                    |
| Average Order Value (AOV) | Total Revenue ÷ Number of Orders                        |
| Sales Growth %            | (Current Sales − Previous Sales) ÷ Previous Sales × 100 |
| Units Sold                | Sum of Quantity                                         |

### **Profitability metrics**

| Metric          | Formula                         |
| --------------- | ------------------------------- |
| Gross Profit    | Revenue − Cost of Goods Sold    |
| Profit Margin % | Profit ÷ Revenue × 100          |
| Discount Rate % | Discount ÷ Original Price × 100 |
| Cost Ratio %    | Total Cost ÷ Revenue × 100      |

### **Customer metrics**

| Metric                          | Formula                                       |
| ------------------------------- | --------------------------------------------- |
| Customer Retention Rate         | Retained Customers ÷ Starting Customers × 100 |
| Churn Rate                      | Lost Customers ÷ Starting Customers × 100     |
| Customer Acquisition Cost (CAC) | Acquisition Spend ÷ New Customers             |
| Repeat Purchase Rate            | Repeat Customers ÷ Total Customers × 100      |

### **Website metrics**

| Metric             | Formula                                 |
| ------------------ | --------------------------------------- |
| Conversion Rate    | Conversions ÷ Visitors × 100            |
| Bounce Rate        | Bounced Sessions ÷ Total Sessions × 100 |
| Click-Through Rate | Clicks ÷ Impressions × 100              |

## **9. Practical Business Case Study — Electronics E-commerce**

Let's use a fictional company called TechWorld Electronics.

[Tempat Konsultasi Gadget Terbaik Di Bekasi | GADGETSAN](https://images.openai.com/static-rsc-4/VMO_iiZ2XwhAK54oevogG2jR8jLKMg8QtCOlWltu60qjc2L3wWtKkGF-0I3VscEDzzX2BkUi5kP-w2ibf-_BBX8ErWlaqZPo3iRa-L1UddW3p1915ZHBeLgBFv1blcpO1IEz4Wlrlt8CBR2-P1wYG94nnRKiMFZ_4ZVD9WvHkTM?purpose=inline)

[gadgetsan.id](https://gadgetsan.id/?utm_source=chatgpt.com)

### **Business situation**

Management wants to understand why revenue increased in March and whether the growth can be sustained.

### **Dataset**

| Month    | Segment   | Product | Revenue   |
| -------- | --------- | ------- | --------- |
| February | Retail    | Mobile  | ₹2,00,000 |
| February | Corporate | Laptop  | ₹3,00,000 |
| February | Wholesale | Tablet  | ₹1,00,000 |
| March    | Retail    | Mobile  | ₹2,20,000 |
| March    | Corporate | Laptop  | ₹4,50,000 |
| March    | Wholesale | Tablet  | ₹1,30,000 |

### **Step 1: Observation**

February revenue:

₹6,00,000

March revenue:

₹8,00,000

Growth:

\\[ \frac{8,00,000-6,00,000}{6,00,000}\times100 =33.33\\% \\]

33.33% growth

**Observation:** Revenue increased by 33.33% in March.

### **Step 2: Analysis**

Corporate laptop revenue increased from ₹3,00,000 to ₹4,50,000.

\\[ \frac{4,50,000-3,00,000}{3,00,000}\times100=50\\% \\]

**Analysis:** Corporate laptop sales grew by 50%, making this segment the largest contributor to the revenue increase.

### **Step 3: Business Impact**

Corporate customers are contributing a larger share of company revenue.

This indicates an opportunity to strengthen corporate relationships and potentially increase repeat purchases.

### **Step 4: Recommendation**

- Introduce corporate laptop and accessory bundles.
- Offer dedicated support to high-value business accounts.
- Create targeted cross-selling campaigns.
- Monitor corporate customer repeat purchases and profit margins.

### **Final analyst-level business insight**

"TechWorld Electronics revenue increased by 33.33% in March compared with February, primarily driven by a 50% increase in corporate laptop sales. The corporate segment contributed the largest share of incremental revenue, indicating an opportunity to strengthen business accounts through targeted product bundles, account management and cross-selling initiatives."

This is the kind of insight management can use to make decisions.

## **10. Python Practical — Automating Business Insight Calculations**

Let's create a simple monthly sales analysis.

```
import pandas as pddata = {    "Month": ["January", "February", "March"],    "Revenue": [500000, 600000, 800000],    "Profit": [80000, 90000, 100000],    "Orders": [100, 120, 150]}df = pd.DataFrame(data)# Revenue growthdf["Revenue_Growth_%"] = (    df["Revenue"].pct_change() * 100)# Profit margindf["Profit_Margin_%"] = (    df["Profit"] / df["Revenue"] * 100)# Average order valuedf["AOV"] = df["Revenue"] / df["Orders"]print(df.round(2))
```

### **Example output**

| Month    | Revenue | Growth % | Profit Margin % | AOV      |
| -------- | ------- | -------- | --------------- | -------- |
| January  | 500,000 | —        | 16.00           | 5,000    |
| February | 600,000 | 20.00    | 15.00           | 5,000    |
| March    | 800,000 | 33.33    | 12.50           | 5,333.33 |

### **What insights can we generate?**

1. Revenue is growing month after month.
2. March has the highest monthly revenue.
3. Profit margin is declining despite revenue growth.
4. Average order value increased in March.
5. Management should investigate whether discounts or costs are reducing profitability.

**Important:** The table identifies a margin decline, but additional cost and discount data is required to establish its cause.

## **11. How to Write a Professional Business Insight**

Use this template:

**Business Insight Writing Template**

## **[Metric] increased/decreased by [X%] during [period], primarily driven by [factor/segment]. This indicates [business impact]. Therefore, the business should [specific recommendation] to achieve [expected outcome].**

&#x20;Copy template

### **Example**

"Customer retention decreased by 8% during Q2, primarily among first-time customers. This indicates a potential weakness in the post-purchase customer experience. Therefore, the business should introduce onboarding emails, personalized offers and follow-up campaigns to improve repeat purchases."

### **Five questions to ask before presenting an insight**

1. What exactly happened?
2. How much did it change?
3. What factors contributed to the change?
4. Why does this matter to the business?
5. What action should management take?

## **12. Best Practices for Business Insight Generation**

1. Start with a clear business question.
2. Use verified and accurate data.
3. Compare results with a meaningful baseline or target.
4. Use percentages and absolute numbers where useful.
5. Identify the segment or factor driving the result.
6. Separate facts from assumptions.
7. Never claim causation from correlation alone.
8. Explain the business impact.
9. Make practical recommendations.
10. Suggest how success should be measured.

## **13. Practice Tasks**

Use an e-commerce dataset with sales, customer, product, city, discount, profit and order information.

**Business insight practice checklist**

0/10

Identify five important observations from a sales dataset.

Calculate monthly revenue growth.

Identify the product contributing the most revenue.

Find the customer segment with the highest sales growth.

Identify a business problem from declining profit margins.

Explain the business impact of increasing customer churn.

Write three actionable business recommendations.

Convert five weak observations into analyst-level insights.

Create a one-page management insight report.

Present your findings using observation → analysis → impact → recommendation.

Reset checklist

## **14. Interview Questions and Answers**

**Q1. What is business insight generation?**

It is the process of converting analytical findings into meaningful business conclusions and actionable recommendations.

**Q2. What is the difference between observation and insight?**

Observation describes what happened. An insight explains the meaning of the finding and its business relevance.

**Q3. What are the four stages of business insight generation?**

Observation, Analysis, Business Impact and Recommendation.

**Q4. Why are recommendations important?**

They help management convert analytical findings into practical business actions.

**Q5. What makes a good business insight?**

It is accurate, measurable, relevant, understandable and actionable.

**Q6. What is the difference between revenue and profit?**

Revenue is the income generated from sales, while profit is what remains after subtracting relevant costs.

**Q7. How do you identify the reason behind declining sales?**

Compare sales across products, regions, customer segments, prices, discounts and time periods to identify contributing factors. Validate possible explanations before drawing conclusions.

**Q8. How do you present insights to management?**

Use a clear summary, important KPIs, relevant charts, key findings, business impact and specific recommendations.

**Q9. What is the difference between data analysis and business analysis?**

Data analysis focuses on examining data and identifying patterns. Business analysis connects those findings to business needs, decisions and improvements.

**Q10. Can a Data Analyst make business recommendations?**

Yes. Recommendations are an important part of the analyst's role, provided they are supported by evidence and business context.

## **15. Key Takeaways**

- Observation tells us what happened.
- Analysis explains why it happened.
- Business impact explains why the finding matters.
- Recommendation identifies what action should be taken.
- Good analysts communicate findings in business language, not just technical language.
- The purpose of data analytics is not only to create charts and reports, but to support better business decisions.

## **Day 28 completed**

Phase 7 completed

**Your complete business insight framework:**

# **Observation → Analysis → Business Impact → Recommendation**

Learning outcome: You can now move from analyzing data to communicating meaningful findings and recommending business actions.

## **Phase 7 — Overall Learning Outcome**

| Day    | Topic                       | Main skill                               |
| ------ | --------------------------- | ---------------------------------------- |
| Day 26 | Matplotlib                  | Creating charts                          |
| Day 27 | Exploratory Data Analysis   | Exploring patterns and relationships     |
| Day 28 | Business Insight Generation | Turning findings into business decisions |

**Next recommended phase:** Business Analytics Projects — apply Excel, SQL, Python, Pandas, EDA and visualization to complete real-world business case studies.
