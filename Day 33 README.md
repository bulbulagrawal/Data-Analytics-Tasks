# **PHASE 9 — POWER BI + DATA MODELING + DAX**

# **Day 33 — Data Modeling in Power BI**

**Objective:** Understand how to organize business data into fact tables and dimension tables, establish relationships between tables, understand cardinality, and design an efficient Star Schema in Power BI.

Data Modeling is one of the most important skills for a Power BI Developer or Data Analyst because a well-designed data model improves report accuracy, calculation performance, and dashboard usability.

**By the end of this session, interns should be able to:**

- Understand Fact Tables and Dimension Tables.
- Identify Primary Keys and Foreign Keys.
- Create relationships between tables.
- Understand relationship cardinality.
- Design a Star Schema.
- Build an efficient Power BI data model.

## **1. What is Data Modeling?**

**Data Modeling** is the process of organizing data into related tables so that information can be analyzed efficiently.

In Power BI, Data Modeling helps connect different datasets and establish relationships between them.

Instead of storing all business information in one large table, we divide it into multiple related tables.

### **Example: E-commerce Business**

An e-commerce company maintains separate information about:

- Customers
- Products
- Sales transactions
- Dates
- Regions

A Data Analyst creates relationships between these tables to analyze sales by customer, product, date, and region.

[Model View in Power BI. Model View is the backbone of any solid… | by Pooja Singh | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/HY3zvXlnszR1-xzFk1h7usq5nDCQiBSIGOGMQhcs42dXiiXtgKwfn3RvJ7bZvMD0a4DGKqjJD_XLdO8U7tQV4kbEBli2d3Gd6YU2PeHyDToGx8l7G27DIJ98QlWbNUAJ6oqK5tpLyBTntdN4ReD_Aesmaynnrd8lwKGvIyeytPk?purpose=inline)

[medium.com](https://medium.com/%40ps24012000/model-view-in-power-bi-2e9a7be014b9?utm_source=chatgpt.com)

**Without Data Modeling:**

- Repeated customer information.
- Repeated product information.
- Larger datasets.
- More difficult data maintenance.
- Complicated analysis.

**With Data Modeling:**

- Organized tables.
- Less unnecessary duplication.
- Clear relationships.
- Easier calculations.
- Better reporting performance.

**Remember:** Data Modeling organizes data so that different business datasets can work together.

## **2. Fact Tables**

A **Fact Table** is the central table in a data model that stores measurable business events and numerical information.

It generally contains transaction records and foreign keys that connect to dimension tables.

### **Example: FACT_SALES**

| Sales ID | Customer ID | Product ID | Date ID  | Region ID | Quantity | Sales Amount |
| -------- | ----------- | ---------- | -------- | --------- | -------- | ------------ |
| 1001     | C101        | P01        | 20260101 | R01       | 2        | 100000       |
| 1002     | C102        | P02        | 20260102 | R02       | 5        | 5000         |
| 1003     | C103        | P03        | 20260103 | R03       | 3        | 9000         |
| 1004     | C101        | P02        | 20260104 | R01       | 1        | 1000         |
| 1005     | C104        | P04        | 20260105 | R04       | 2        | 30000        |

### **Characteristics of Fact Tables**

1. Store measurable business information.
2. Contain many transaction records.
3. Include foreign keys.
4. Store numerical values.
5. Connect to dimension tables.

### **Common Fact Table Columns**

| Column       | Purpose                 |
| ------------ | ----------------------- |
| Sales ID     | Transaction identifier  |
| Customer ID  | Customer reference      |
| Product ID   | Product reference       |
| Date ID      | Date reference          |
| Region ID    | Region reference        |
| Quantity     | Number of products sold |
| Sales Amount | Total sales value       |
| Discount     | Discount amount         |
| Profit       | Business profit         |

### **Types of Facts**

- Additive Facts: Can be summed across all dimensions, such as sales amount.
- Semi-additive Facts: Can be summed across some dimensions but not others, such as account balance over time.
- Non-additive Facts: Cannot meaningfully be summed, such as percentages and ratios.

**Remember:** Fact Tables answer questions such as:

- How much revenue was generated?
- How many products were sold?
- How much profit was earned?
- How many orders were received?

## **3. Dimension Tables**

A **Dimension Table** stores descriptive information that provides context to the numerical values in a fact table.

Dimension tables help analysts filter, group, and categorize business data.

### **Example: DIM_CUSTOMER**

| Customer ID | Customer Name | Gender | City   |
| ----------- | ------------- | ------ | ------ |
| C101        | Rahul Sharma  | Male   | Indore |
| C102        | Priya Verma   | Female | Mumbai |
| C103        | Amit Patel    | Male   | Pune   |
| C104        | Neha Singh    | Female | Delhi  |

### **Example: DIM_PRODUCT**

| Product ID | Product Name | Category    | Brand    |
| ---------- | ------------ | ----------- | -------- |
| P01        | Laptop       | Electronics | Dell     |
| P02        | Mouse        | Accessories | HP       |
| P03        | Keyboard     | Accessories | Logitech |
| P04        | Monitor      | Electronics | Samsung  |

### **Example: DIM_DATE**

| Date ID  | Date        | Month   | Quarter | Year |
| -------- | ----------- | ------- | ------- | ---- |
| 20260101 | 01-Jan-2026 | January | Q1      | 2026 |
| 20260102 | 02-Jan-2026 | January | Q1      | 2026 |
| 20260103 | 03-Jan-2026 | January | Q1      | 2026 |
| 20260104 | 04-Jan-2026 | January | Q1      | 2026 |

### **Example: DIM_REGION**

| Region ID | City   | State       | Region  |
| --------- | ------ | ----------- | ------- |
| R01       | Indore | MP          | Central |
| R02       | Mumbai | Maharashtra | West    |
| R03       | Pune   | Maharashtra | West    |
| R04       | Delhi  | Delhi       | North   |

### **Characteristics of Dimension Tables**

- Store descriptive information.
- Contain unique identifiers.
- Usually have fewer rows than large transaction fact tables.
- Help filter and group business information.
- Connect to fact tables through keys.

**Remember:** Dimension Tables answer questions such as:

- Which customer purchased the product?
- Which product generated the highest sales?
- Which region performed best?
- Which month had the highest revenue?

## **4. Fact Table vs Dimension Table**

This is one of the most important concepts in Data Modeling.

| Fact Table                      | Dimension Table                        |
| ------------------------------- | -------------------------------------- |
| Stores business transactions    | Stores descriptive information         |
| Contains numerical measurements | Contains names, categories, attributes |
| Contains foreign keys           | Contains primary keys                  |
| Usually has many rows           | Usually has fewer rows                 |
| Used for calculations           | Used for filtering and grouping        |
| Example: FACT_SALES             | Example: DIM_CUSTOMER                  |

### **Simple Example**

Suppose a customer purchases a laptop.

- DIM_CUSTOMER tells us who purchased it.
- DIM_PRODUCT tells us which product was purchased.
- DIM_DATE tells us when it was purchased.
- DIM_REGION tells us where the sale occurred.
- FACT_SALES tells us how much was sold and how much revenue was generated.

**Business Application:** Management can analyze total sales by customer, product, date, and region using the same fact table.

## **5. Primary Keys and Foreign Keys**

Keys are used to identify records and establish relationships between tables.

### **A. Primary Key (PK)**

A **Primary Key** is a column that uniquely identifies each record in a table.

Example: DIM_CUSTOMER

| Customer ID (PK) | Customer Name |
| ---------------- | ------------- |
| C101             | Rahul         |
| C102             | Priya         |
| C103             | Amit          |
| C104             | Neha          |

Here, Customer ID is the Primary Key because each customer has a unique ID.

**Rules:**

- Must contain unique values.
- Should not contain NULL values.
- Each table should have a defined row identifier.

### **B. Foreign Key (FK)**

A **Foreign Key** is a column in one table that references a key in another table.

Example: FACT_SALES

| Sales ID | Customer ID (FK) | Sales Amount |
| -------- | ---------------- | ------------ |
| 1001     | C101             | 50000        |
| 1002     | C102             | 30000        |
| 1003     | C101             | 15000        |
| 1004     | C103             | 20000        |

Here, Customer ID is a Foreign Key because it references Customer ID in DIM_CUSTOMER.

### **Primary Key vs Foreign Key**

| Primary Key                      | Foreign Key                         |
| -------------------------------- | ----------------------------------- |
| Uniquely identifies a record     | References another table            |
| Unique within its table          | Can contain repeated values         |
| Identifies dimension records     | Connects fact records to dimensions |
| Example: DIM_PRODUCT[Product ID] | Example: FACT_SALES[Product ID]     |

**Remember:** Primary Key identifies a record; Foreign Key connects related records.

## **6. Relationships in Power BI**

A **Relationship** connects two tables using a common column or key.

Relationships allow Power BI to retrieve information from multiple tables during analysis.

### **Example**

Suppose we have:

**DIM_CUSTOMER**

| Customer ID | Customer Name |
| ----------- | ------------- |
| C101        | Rahul         |
| C102        | Priya         |
| C103        | Amit          |

**FACT_SALES**

| Sales ID | Customer ID | Sales |
| -------- | ----------- | ----- |
| 1001     | C101        | 50000 |
| 1002     | C102        | 30000 |
| 1003     | C101        | 15000 |
| 1004     | C103        | 20000 |

The relationship is:

**DIM_CUSTOMER**

Customer ID (Primary Key)

1

\*

**FACT_SALES**

Customer ID (Foreign Key)

One customer can have multiple sales transactions.

### **How to Create a Relationship**

1. Open Power BI Desktop.
2. Navigate to Model View.
3. Locate the two tables.
4. Drag Customer ID from DIM_CUSTOMER.
5. Drop it onto Customer ID in FACT_SALES.
6. Review relationship settings.
7. Select OK.

[Creating your first Power BI semantic model in 2026](https://images.openai.com/static-rsc-4/f_p7xQzdC1c3Ks9egh5EaZGip0KkDT1_rFiUkgJB4gtjwGdybzmQuSWmWXMI9hnfU2_sRWeXqkTBfvGamvaFVfwvhZIwwlHLI3H3II75TxM-MQbguIJq9JgFNXkY06E_EEcZJpgmQmUd0t4tF8L3C1-VoXPbhIDbGnQphvWseno?purpose=inline)

[tabulareditor.com](https://tabulareditor.com/blog/creating-your-first-power-bi-semantic-model-in-2026?utm_source=chatgpt.com)

### **Relationship Properties**

When creating a relationship, Power BI provides important settings:

- Cardinality: Defines how records relate between tables.
- Cross-filter direction: Controls how filters travel between tables.
- Active relationship: Determines whether the relationship is used by default.
- Referential integrity: Helps maintain valid key relationships.

**Remember:** Relationships allow multiple tables to work together without manually combining every column.

## **7. Cardinality in Power BI**

**Cardinality** defines how many records in one table can be associated with records in another table.

Power BI supports four main relationship cardinalities.

### **A. One-to-Many (1:\*)**

One record in the first table can be associated with multiple records in the second table.

Example: One customer can place multiple orders.

**DIM_CUSTOMER**

1

**FACT_SALES**

\*

Most common relationship in a Star Schema.

### **B. One-to-One (1:1)**

Each record in the first table corresponds to only one record in the second table, and vice versa.

Example:

- EMPLOYEE table.
- EMPLOYEE_PROFILE table.

Each employee has one profile, and each profile belongs to one employee.

**EMPLOYEE**

1

1

**EMPLOYEE_PROFILE**

### **C. Many-to-Many (*:*)**

Multiple records in one table can relate to multiple records in another table.

Example:

- Students can enroll in multiple courses.
- Each course can have multiple students.

**STUDENTS**

\*

\*

**COURSES**

In practical data models, a bridge or enrollment table is often used to manage this relationship.

### **D. Many-to-One (\*:1)**

Multiple records in the first table relate to one record in the second table.

Example:

\- Multiple sales transactions belong to one customer.

**FACT_SALES**

\*

1

**DIM_CUSTOMER**

This is the reverse perspective of a One-to-Many relationship.

### **Cardinality Summary**

| Cardinality | Meaning      | Example              |
| ----------- | ------------ | -------------------- |
| 1:1         | One-to-One   | Employee and profile |
| 1:\*        | One-to-Many  | Customer and sales   |
| \*:1        | Many-to-One  | Sales and customer   |
| *:*         | Many-to-Many | Students and courses |

**Important:** In a typical Star Schema, dimension tables are on the `1` side and fact tables are on the `*` side.

## **8. Cross-Filter Direction**

Cross-filter direction determines how filters travel between related tables.

Power BI primarily supports two filter-direction options.

### **A. Single Direction**

Filters travel in one direction, generally from the dimension table to the fact table.

Example:

DIM_CUSTOMER → FACT_SALES

If a user selects Rahul from a customer slicer, the sales table is filtered to Rahul's transactions.

### **B. Both Directions**

Filters can travel in both directions between related tables.

Example:

DIM_CUSTOMER ↔ FACT_SALES

A filter can propagate from either table to the other.

[Créer et gérer des relations dans Power BI Desktop - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/C0ADjeKKgQu498oMRwnvhoPQI5hreoYM8xnAYqGlllN-wMffCLjPRqWNY4rZliubuGkg7ejLjjXikFUSOl2KNAkorgmc39WH3AJbfFkqB7wQkr270C1eD-CvzH3f9WvIEh8SuhrwAmyhULVjkOr0P-WjmvizMvRYZXOWtmEmTKc?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/fr-fr/power-bi/transform-model/desktop-create-and-manage-relationships?utm_source=chatgpt.com)

### **Difference**

| Single Direction                  | Both Directions                           |
| --------------------------------- | ----------------------------------------- |
| Filters travel one way            | Filters travel both ways                  |
| Easier to understand              | More complex filter behavior              |
| Recommended for most Star Schemas | Used when justified by model requirements |
| Reduces ambiguity                 | Can create ambiguous filter paths         |

**Best Practice:** Prefer Single Direction for standard Star Schema relationships. Use Both Directions only when the model requires it and filter behavior is understood.

## **9. Star Schema**

A **Star Schema** is a data-model design in which one central Fact Table connects directly to multiple Dimension Tables.

It is one of the most commonly recommended approaches for Power BI data modeling.

The model looks like a star because the dimension tables surround the central fact table.

### **Your Day 33 Data Model**

## **Lotus Electronics — Star Schema**

Fact table

Dimension tables

### **Tables in the Star Schema**

| Table        | Contains                                |
| ------------ | --------------------------------------- |
| FACT_SALES   | Quantity, Revenue, Profit, foreign keys |
| DIM_CUSTOMER | Customer ID, Name, City                 |
| DIM_PRODUCT  | Product ID, Name, Category, Brand       |
| DIM_DATE     | Date, Month, Quarter, Year              |
| DIM_REGION   | Region ID, City, State, Region          |

### **Why is Star Schema Important?**

1. Easy to understand and maintain.
2. Improves reporting organization.
3. Supports efficient filtering.
4. Makes DAX calculations easier.
5. Reduces unnecessary data duplication.
6. Provides a clear structure for business reporting.

**Remember:** Fact Table in the center, Dimension Tables around it.

## **10. Snowflake Schema vs Star Schema**

Another important data-model design is the Snowflake Schema.

### **Star Schema**

Dimension tables connect directly to the central fact table.

Example:

FACT_SALES → DIM_PRODUCT

DIM_PRODUCT contains Product Name, Brand, and Category together.

### **Snowflake Schema**

Dimension tables are further divided into related tables to reduce repeated descriptive information.

Example:

FACT_SALES → DIM_PRODUCT → DIM_CATEGORY

[Star Schema Data Modeling: Why It Still Matters (and How It Compares to Snowflake) | by Gema Correa | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/Zg0Jm9xad7QajlGuox7auOKu4pi1-76V4JlfLyXlB3uKHrWVj-CgPq8MtmUX5_KvH0P6hYO8UolAJLW7kbYcRmxGHyClMYbpn3CDYpJflVCg_qIZGj9vYPZQckBUP1_WCdXZtLf3N3AT91sXc3VtyQyNgmkZ9ZBJf7Adjy28dsc?purpose=inline)

[medium.com](https://medium.com/%40gema.correa/star-schema-data-modeling-why-it-still-matters-and-how-it-compares-to-snowflake-81790c420f73?utm_source=chatgpt.com)

### **Comparison**

| Star Schema                            | Snowflake Schema                         |
| -------------------------------------- | ---------------------------------------- |
| Simpler structure                      | More normalized structure                |
| Fewer joins                            | More joins                               |
| Easier to understand                   | More complex                             |
| Often preferred for Power BI reporting | Useful for certain complex models        |
| Dimensions are generally denormalized  | Dimensions are split into related tables |

**Example:**

In Star Schema:

DIM_PRODUCT contains Product ID, Product Name, Category, and Brand.

In Snowflake Schema:

- DIM_PRODUCT contains Product ID, Product Name, Category ID, and Brand.
- DIM_CATEGORY contains Category ID and Category Name.

**Best Practice:** For most Power BI reporting projects, a well-designed Star Schema is a strong starting point.

## **11. Data Granularity (Grain)**

**Granularity** refers to the level of detail stored in a Fact Table.

It defines what one row in the Fact Table represents.

Before designing a data model, a Data Analyst should clearly define the grain of the fact table.

### **Example: Sales Data**

**Transaction-level granularity**

Each row represents one product within one sales transaction.

| Order ID | Product | Quantity | Sales |
| -------- | ------- | -------- | ----- |
| 101      | Laptop  | 1        | 50000 |
| 101      | Mouse   | 2        | 2000  |
| 102      | Monitor | 1        | 15000 |

Here, Order 101 has two rows because two different products were purchased.

**Daily-level granularity**

Each row represents total sales for one day.

| Date        | Total Orders | Total Sales |
| ----------- | ------------ | ----------- |
| 01-Jan-2026 | 20           | 100000      |
| 02-Jan-2026 | 25           | 125000      |
| 03-Jan-2026 | 18           | 90000       |

### **Why is Granularity Important?**

- Determines the level of analysis.
- Prevents incorrect aggregation.
- Helps design appropriate Fact Tables.
- Improves reporting accuracy.
- Helps select the correct keys.

**Remember:** Always define what one row represents before building a Fact Table.

## **12. Data-Model Design Best Practices**

A good Power BI data model should be simple, accurate, and efficient.

### **Important Best Practices**

| Practice                | Explanation                                           |
| ----------------------- | ----------------------------------------------------- |
| Use Star Schema         | Keep Fact and Dimension tables clearly separated      |
| Define Table Grain      | Understand what each fact row represents              |
| Use Unique Primary Keys | Avoid duplicate dimension identifiers                 |
| Use Correct Data Types  | Match data types across relationship columns          |
| Prefer One-to-Many      | Use dimensions on the 1 side and facts on the \* side |
| Use Single Direction    | Avoid unnecessary bidirectional filtering             |
| Hide Technical Columns  | Hide unnecessary keys from report users               |
| Create Measures         | Use DAX measures for reusable calculations            |
| Remove Unused Columns   | Reduce unnecessary model size                         |
| Create a Date Table     | Support time-based analysis                           |
| Validate Relationships  | Check unmatched keys and missing records              |

### **Common Data Modeling Mistakes**

1. Creating relationships using incorrect columns.
2. Connecting tables with duplicate keys on the One side.
3. Using Many-to-Many relationships unnecessarily.
4. Creating multiple ambiguous filter paths.
5. Mixing transaction data and descriptive data unnecessarily.
6. Using incorrect data types for relationship keys.
7. Ignoring the granularity of Fact Tables.
8. Using calculated columns when a measure is more appropriate.

**Remember:** A good data model should make reporting simple, not complicated.

## **13. How to Build a Star Schema in Power BI**

Let's build the Lotus Electronics data model using the five tables.

### **Step 1 — Prepare the Tables**

Import these tables into Power BI:

- FACT_SALES
- DIM_CUSTOMER
- DIM_PRODUCT
- DIM_DATE
- DIM_REGION

### **Step 2 — Open Model View**

Navigate to the Model View icon on the left side of Power BI Desktop.

### **Step 3 — Create Relationships**

Connect the following columns:

| Dimension Table          | Fact Table             | Relationship |
| ------------------------ | ---------------------- | ------------ |
| DIM_CUSTOMER[CustomerID] | FACT_SALES[CustomerID] | 1:\*         |
| DIM_PRODUCT[ProductID]   | FACT_SALES[ProductID]  | 1:\*         |
| DIM_DATE[DateKey]        | FACT_SALES[DateKey]    | 1:\*         |
| DIM_REGION[RegionID]     | FACT_SALES[RegionID]   | 1:\*         |

### **Step 4 — Configure Relationship Properties**

For each relationship:

- Cardinality: One-to-Many.
- Cross-filter direction: Single.
- Make this relationship active: Yes, where appropriate.

### **Step 5 — Validate the Model**

Check:

- Are dimension keys unique?
- Does every fact foreign key have a matching dimension key?
- Are relationship columns using compatible data types?
- Are relationships active?
- Is the model filtering correctly?

[Data Modeling in Power BI. Not knowing this could lead to mistaken… | by Marvin Rubia | Data Science Collective | Medium](https://images.openai.com/static-rsc-4/sM1c_gmowuTypjudn2nVwAN0rDu8qVTygjhcB0IP2b33AjV82KuUJHHOakN6we-AmuOhs3-hK8JHoG13EnzIBUgR2wwx4eiP8UN5AgYtnlPj__GtkKbNpcSlqPBeq4mMY1YpibsQU8ARbJQ6oPlyA8Gelq31tGWF8n7HhsfzAq4?purpose=inline)

[medium.com](https://medium.com/data-science-collective/data-modeling-in-power-bi-5c910581b3ac?utm_source=chatgpt.com)

### **Step 6 — Test the Model with a Report**

Create a simple report using:

- Total Sales by Product Category.
- Total Sales by Customer City.
- Monthly Revenue.
- Profit by Region.

If selecting a customer, product, date, or region filters the sales correctly, your model is working as expected.

## **14. Business Application — Lotus Electronics**

**Scenario:** Lotus Electronics operates in multiple cities and sells different electronic products.

Management wants to analyze:

1. Which customers generate the highest revenue?
2. Which product category performs best?
3. Which region generates maximum profit?
4. Which month has the highest sales?
5. How many products are sold in each region?

### **Required Data Model**

| Table        | Business Information   |
| ------------ | ---------------------- |
| FACT_SALES   | Sales transactions     |
| DIM_CUSTOMER | Customer details       |
| DIM_PRODUCT  | Product details        |
| DIM_DATE     | Date information       |
| DIM_REGION   | Geographic information |

### **Example DAX Measures**

Once the data model is created, we can write DAX measures.

**Total Sales**

**Total Quantity**

**Total Profit**

**Total Customers**

**Average Sales**

These measures can be used in Power BI visualizations.

[Analyzing Maven Global Electronics Sales Performance with Power BI | Afolabi Malick posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/7BZ2s_2O1Ag8LZ03SoQVjazF3UX1Ihv1ubB2mNXzrpAqLDoYWnG0alOv8dtzRxzHkvElPwTM0WhcBtgRki47OEHND7U-ifJ673Bq0JVyjb5cd_8yIuw_StG7QbS3Q2UeAF0dD0vPnHI8tTZFNNmuR-6XLBI9B9cAEkyOVFyxoMA?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/afolabi-malick-8853b3267_dataanalytics-powerbi-dashboarddesign-activity-7433863427397349376-z1qT?utm_source=chatgpt.com)

**Business Outcome:** Management can analyze sales performance from different perspectives using one properly designed data model.

## **15. Quick Revision**

| Topic            | Key Takeaway                                           |
| ---------------- | ------------------------------------------------------ |
| Data Modeling    | Organizing related tables                              |
| Fact Table       | Stores business transactions and measurements          |
| Dimension Table  | Stores descriptive information                         |
| Primary Key      | Uniquely identifies records                            |
| Foreign Key      | Connects related tables                                |
| Relationships    | Connect tables using common keys                       |
| Cardinality      | Defines how records relate                             |
| One-to-Many      | One dimension record connects to multiple fact records |
| Cross-filter     | Controls filter propagation                            |
| Star Schema      | Central fact table surrounded by dimensions            |
| Snowflake Schema | Dimensions divided into related tables                 |
| Granularity      | Defines the detail represented by each row             |
| Model Design     | Organizes data for accurate and efficient reporting    |

## **Day 33 — Key Takeaway**

A strong Power BI report starts with a strong data model.

**Dimension Tables → Relationships → Fact Table → DAX Measures → Business Reports**

Remember the four most important concepts:

1. Fact Tables store measurable business events.
2. Dimension Tables provide descriptive context.
3. Relationships connect the tables.
4. Star Schema provides a clear and efficient model structure.

## **16. Knowledge Check — Day 33**

Test your understanding of Data Modeling.
