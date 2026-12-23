# **PHASE 9 — POWER BI + DATA MODELING + DAX**

## **Day 31 — Power BI Fundamentals**

**Objective:** Understand the Power BI ecosystem, learn how to import data from different sources, explore Power BI Desktop, and perform basic data transformations using Power Query.

By the end of this session, interns should be able to import raw business data, clean it, transform it, and prepare it for reporting and visualization.

## **1. What is Power BI?**

**Power BI** is a Business Intelligence (BI) and data visualization tool developed by Microsoft. It helps organizations connect to different data sources, transform data, analyze information, and create interactive dashboards and reports.

It converts raw data into meaningful business insights that help organizations make better decisions.

**Example:**

An e-commerce company has sales data stored in Excel files and databases.

Using Power BI, a Data Analyst can:

- Import sales data.
- Clean and transform data.
- Analyze revenue and profit.
- Create interactive dashboards.
- Track monthly sales performance.
- Share reports with management.

[Power BI Dashboard Tutorial: Build Your First Dashboard in 60 Minutes](https://images.openai.com/static-rsc-4/F0k5LoAHLDHmyoIQ_lm6xclTO_LuY3s5L-wuQjlPhk9BB1t71TRh7kAc2LfvZIg8VboyHu6d98MXZH-iwDHzsFUrKdjRy187ysy3I0cAV-PWLpAC8NtAn15PED21dP28HmdWINdVTtZzaJTKeommAIgfBrWGTfO_ISSaY8LJFYM?purpose=inline)

[skillsyard.com](https://skillsyard.com/articles/power-bi-dashboard-tutorial-build-first-dashboard-60-minutes?utm_source=chatgpt.com)

**Remember:** Power BI helps transform raw data into meaningful business intelligence.

## **2. Power BI Ecosystem**

The Power BI ecosystem consists of different components that work together to connect, prepare, analyze, visualize, and share business data.

**Main components:**

**Power BI Desktop**

Create reports, connect data, model data, and write DAX

**Power BI Service**

Publish, share, collaborate, and manage reports online

**Power BI Mobile**

Access dashboards and reports on mobile devices

**Other important components:**

| Component              | Purpose                                                      |
| ---------------------- | ------------------------------------------------------------ |
| Power BI Desktop       | Build reports and data models                                |
| Power BI Service       | Publish and share reports                                    |
| Power BI Mobile        | View reports on mobile                                       |
| Power BI Gateway       | Connect cloud services to supported on-premises data sources |
| Power BI Report Server | Host Power BI reports on-premises                            |
| Power BI Embedded      | Embed reports and analytics into applications                |

**Example:** A Data Analyst creates a sales report in Power BI Desktop, publishes it to Power BI Service, and management accesses it through a browser or mobile device.

**Remember:** Desktop is primarily for development, while Service is used for online publishing, sharing, and collaboration.

## **3. Power BI Desktop**

**Power BI Desktop** is a free Windows application used to create interactive reports, connect to data sources, transform data, and build data models.

It is one of the primary tools used by Power BI developers and Data Analysts.

[Bắt đầu xây dựng báo cáo với Power BI](https://images.openai.com/static-rsc-4/c8kLT337DKbmJ0hH6K9PTS1j33WjGvP9s0qmRVOsSiWmRZ0W9XRsLu47gdElf9LkCwfpnzWWpUbt8ezxD4GnRffY9Dj-8Z7bzCQPiihd_03sDyixyWZDfVC00YwR9lTP2VYXlmObj4-CWNtRltPxqw0Dpxm2K4gMBVY91OMQq4U?purpose=inline)

[tanducits.com](https://tanducits.com/thu-thuat/bat-dau-xay-dung-bao-cao-voi-power-bi?utm_source=chatgpt.com)

### **Main areas of Power BI Desktop**

| Area                | Purpose                                        |
| ------------------- | ---------------------------------------------- |
| Ribbon              | Access commands and features                   |
| Report View         | Create visual reports and dashboards pages     |
| Table/Data View     | Inspect loaded data                            |
| Model View          | Manage table relationships                     |
| Visualizations Pane | Add and configure charts                       |
| Data/Fields Pane    | View tables and columns                        |
| Filters Pane        | Apply report, page, and visual filters         |
| Formula Bar         | Write and edit DAX expressions when applicable |

### **Three important views**

[Tutoriel : Explorer un exemple de Power BI - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/Vw3XlkdZgclfAx1Vx7zytdSWZcIsA8viouYSDn2I_hUp7o5aZweSvMGPsgHJw7ez6lUnA3JJXdC32CaI5Q9Bk7cY2PuyD8KInNalVJh_JWHEEBcZwRszawS-FdJobDveDe0zEhntUdzb2pozDbN4y2zkBHCBzSvtVHUgT2QDmok?purpose=inline)

**1. Report View**

Used to create visualizations such as bar charts, line charts, KPI cards, tables, and slicers.

[Building your First Power BI Report from Scratch - Analytics Vidhya](https://images.openai.com/static-rsc-4/hGOPAPnJs_WDiUQ1Lyyyq5t3-MLshYyjFim1ISydqMBsa-NqUP7T9AAamxQhfx5XdKnNzgpqe5LKsDtuhWL08t_ht4Err0RbrOz7Q0diQ-htEEg0vJ96Cx_unvUUdyRxFEgyp5mC52IXjLHhQ_GtDHDQIDxsDK1o2TOcmzUIG20?purpose=inline)

**2. Data View**

Used to inspect rows, columns, and values in imported tables.

[Представление модели в Power BI Desktop - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/ip1Zu5PSbOrV1ug5C88K7vCtKPIZp6KaKE2k6sL5kL_oaAeIwdX4GbyASOHPx7SgWphi52pQVjMAnDmXlYpAwMf6uTp3hToKGgHmPted5jjIuBGK34zd1X5ovq_v8QFAKBNE2ynT3xXpTR_QNZnUggMSfmAbRR_w4RQt3AdrIAo?purpose=inline)

**3. Model View**

Used to create and manage relationships between tables.

**Remember:**

- Report View = Visualization
- Data View = Data inspection
- Model View = Relationships

## **4. Importing Data into Power BI**

Data Importing is the process of connecting Power BI to external data sources and loading information for analysis.

Power BI supports different methods of connecting to data.

### **Steps to import an Excel file**

1. Open Power BI Desktop.
2. Select **Home → Get Data**.
3. Choose Excel Workbook.
4. Browse and select your Excel file.
5. Select the required sheets or tables.
6. Click Transform Data to clean the data, or Load to import it directly.

[Início Rápido: Conectar-se a dados no Power BI Desktop - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/B-AaldkiNfDWdIogmfuR88P2Zs5zfuyx-G88AMsbO6S3ylfkxtI9uWSvfXpxoY91NymSGK17tqZJjMYpcrc61A5JE61vKBI3PSbypFzlYXaWwFvJwlrDDEOyWTkngnKhN1_rrCJMDsicDqznB-ocyD55vJGmN0GZ9e8xJK0Yk14?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-br/power-bi/connect-data/desktop-quickstart-connect-to-data?utm_source=chatgpt.com)

### **Example Dataset: E-commerce Sales**

Suppose we have the following Excel data:

| Order ID | Product    | Category    | Quantity | Sales  |
| -------- | ---------- | ----------- | -------- | ------ |
| 101      | Laptop     | Electronics | 2        | 100000 |
| 102      | Mouse      | Accessories | 5        | 5000   |
| 103      | Keyboard   | Accessories | 3        | 4500   |
| 104      | Monitor    | Electronics | 2        | 30000  |
| 105      | Headphones | Electronics | 4        | 12000  |

After importing, Power BI creates a table containing the selected data.

**Example business analysis:**

- Total Sales = ₹1,51,500
- Total Orders = 5
- Total Quantity Sold = 16

These values can later be used to create reports and DAX measures.

## **5. Data Sources in Power BI**

Power BI can connect to different types of data sources.

### **Common data sources**

[Überschriften in Excel auf jeder Seite anzeigen oder drucken](https://images.openai.com/static-rsc-4/1Yo_K7VNctBsFePdiKxNKnd7_3peKWyWd-w2JpoDoSfx9flu9xvqJDJx7H43cs4daJfZymIpKWklCIthiFLqR251VYLeFnabuGpvQejeTiAW5lABOAqfLkn43h1D0OoJLvv3QHrRVLp7mnaQVrLDsbv-FOl1JOg_m8g8UL8xvu8?purpose=inline)

**Microsoft Excel**

Import spreadsheets, sales reports, and business records.

[MS SQL Server Integration - HubSpot 커넥터 및 ETL 앱 | Datawarehouse.io](https://images.openai.com/static-rsc-4/3S-UawyujieriSTwULWdYy3usnZ_D30DQjWYX5k1YLCbOZ1Sdb8vRmjIMNnv2jURZKwSvdr7SRLzYUf1hiSQICGQ1gHcMq92ZWUPXDhvrFPsiWdpsJi8J867NEpf0c-7gC50Lizg0kF5RNKjdK0wdZsUfjAq6_U-JAB_wmd8wUs?purpose=inline)

**SQL Server / MySQL**

Connect to relational databases and business transactions.

[Csv file - Free interface icons](https://images.openai.com/static-rsc-4/x6cn4IY8YfSEoacAsOhw32uLCnUIHecsEPqVvFRaI5nK6pjLEA1Lmub8KmYxUfPKIu5HmhhXszl1eU0dp5Dmdo47F1QlwsZILGtWBYCMjeqpLEV4Fo6qtK64_X3uw23swjd3r_2oK3ChvHuD8OyB6N9fLG_J1wcozTrDhGmrmtQ?purpose=inline)

**CSV / Text Files**

Import structured data in comma-separated format.

[Free Microsoft SharePoint Logo Vector Download | Logowik](https://images.openai.com/static-rsc-4/MsoOoxphcj6nC4zPAygQxG-KCivczoABk9YqxXzgmFB1kvUzy4OTyA6PwK3FtqQ402U8sJnnkvAcMy_8sUbuldrnwiGtkpLglh5CAStvJXesko7g6TBbOXEcoR0pgwPpqBW5hJ6gzxn32iRJOOsRpvosrusqdvCrhJpESTyFSdA?purpose=inline)

**SharePoint / OneDrive**

Connect to online business files and organizational data.

[Top Website & Digital Marketing Company in Vadodara | Jashmainfo Soft](https://images.openai.com/static-rsc-4/xloFXOgc8mHRPPiwAGEUbUiYk311wDXYq2x-5vuzuU7yJ7LUbSuAtdX-UdYMLY3Cn4m_oHpGg-wdxPJPE-dtAgHDaUnyKCMB13k4_EbXMaO0O3L1iZOyRJthwwnokhoWxE2bw0U0VowOe1qAXKs3bvBIiKP7xiQPOytGoBME3c4?purpose=inline)

**Azure Data Services**

Connect to supported cloud databases and data platforms.

[Testing and Debugging REST APIs: Tips and Techniques | by Data World | Medium](https://images.openai.com/static-rsc-4/y9dIiZpY-4CE0cQTqTwG2Q6NC38Bg79CDJNV_PDy5vgUKaC_A4qqjC3z0w1TVRQqO97ZJ5Q5iPR8UBP9A9uB73F764RzeZqlr3ZRVYnK3Bt-bLuQwGxBJIAzbKyBTLDvqmKovXylS-OQNbdcAD3ApKkrt6NW8pIZkH6GPsneQZ8?purpose=inline)

**Web / REST APIs**

Retrieve data from supported web endpoints and services.

### **Data source categories**

| Category        | Examples                      |
| --------------- | ----------------------------- |
| Files           | Excel, CSV, XML, JSON, PDF    |
| Databases       | MySQL, SQL Server, PostgreSQL |
| Online Services | SharePoint, Salesforce        |
| Cloud Platforms | Azure, Google BigQuery        |
| Web Sources     | Websites, REST APIs           |

**Remember:** Power BI supports multiple data sources, allowing analysts to combine information from different business systems.

## **6. Power Query Introduction**

**Power Query** is a data connection and transformation tool available in Power BI and Excel.

It helps analysts extract, clean, reshape, and prepare raw data before loading it into the Power BI data model.

Power Query follows the ETL process:

- E – Extract data from different sources.
- T – Transform and clean the data.
- L – Load the prepared data into Power BI.

[Power BI Tutorial for Beginners: Step-by-Step Guide (2026) | DataCamp](https://images.openai.com/static-rsc-4/wtWWfqoo1W42LvuG2C5wLqdMbLdDtstUDPQkTFI4tWyBRtfZbFnXP3R7rlKy52i5-M7XtrCg6eAmFCs1Bc-TQ_GwU2jym97YJ1_aVw-iKejiDpllcDXIUKjXxcRY1YS43y6vSVY9SJxlkjGB3B-R_Mi6Zvz5jdWl0oX7n2nbSic?purpose=inline)

[datacamp.com](https://www.datacamp.com/tutorial/tutorial-power-bi-for-beginners?utm_source=chatgpt.com)

### **What is Power Query used for?**

- Removing duplicate records.
- Removing unnecessary columns.
- Renaming columns.
- Replacing incorrect values.
- Handling missing values.
- Changing data types.
- Splitting and merging columns.
- Filtering rows.
- Combining multiple datasets.

### **How to open Power Query**

1. Open Power BI Desktop.
2. Select Home.
3. Click Transform Data.
4. Power Query Editor will open.
5. Select the required table.
6. Apply transformations.
7. Select Close & Apply.

**Remember:** Power Query prepares and cleans data before it enters the data model.

## **7. Basic Data Transformations in Power Query**

Data transformation means converting raw or unorganized data into a clean and structured format suitable for analysis.

Let's understand the most important transformations.

### **A. Remove Duplicates**

Duplicates are repeated records in a dataset.

Example:

| Customer ID | Customer Name |
| ----------- | ------------- |
| 101         | Rahul         |
| 102         | Priya         |
| 101         | Rahul         |
| 103         | Amit          |

After removing duplicates:

| Customer ID | Customer Name |
| ----------- | ------------- |
| 101         | Rahul         |
| 102         | Priya         |
| 103         | Amit          |

**Steps:** Select the relevant columns → Home → Remove Rows → Remove Duplicates.

### **B. Remove Columns**

Sometimes datasets contain unnecessary columns that are not required for analysis.

Example:

Original columns:

- Order ID
- Customer Name
- Product
- Sales
- Internal Notes
- Temporary ID

After transformation:

- Order ID
- Customer Name
- Product
- Sales

**Steps:** Select unwanted columns → Right-click → Remove Columns.

### **C. Rename Columns**

Column names should be meaningful and understandable.

| Original Name | Updated Name |
| ------------- | ------------ |
| Cust_ID       | Customer ID  |
| Prod_Nm       | Product Name |
| Tot_Sales     | Total Sales  |
| Ord_Dt        | Order Date   |

**Steps:** Double-click the column name or right-click → Rename.

### **D. Change Data Types**

Data types determine how Power BI interprets values.

| Column       | Correct Data Type |
| ------------ | ----------------- |
| Customer ID  | Whole Number      |
| Product Name | Text              |
| Sales        | Decimal Number    |
| Order Date   | Date              |
| Quantity     | Whole Number      |
| Discount     | Percentage        |

**Steps:** Select the column → Click Data Type in the ribbon → Choose the appropriate type.

[Datentypen in Power BI Desktop - Power BI | Microsoft Learn](https://images.openai.com/static-rsc-4/gvXF6e4GjI4aGtjaM8vL_yHFFoQKgvBz9hpqBiS02uX1TrIaylJrDWWPR2Py30SL5voJgfYVTY1SGfiAjHuuNSgMd5MwV7bPD-bC3R4CfPOeh-eObAZyAYfHrkzqsqx7DDxxGQSDNsCqFX8_2htFZnUZYM6O21oQ3Hq3ITEXKGk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/de-de/power-bi/connect-data/desktop-data-types?utm_source=chatgpt.com)

**Important:** Incorrect data types can cause calculation errors and incorrect visualizations.

### **E. Replace Values**

Replace Values is used to correct inconsistent or unwanted values.

Example:

| Original City | Updated City |
| ------------- | ------------ |
| Indore        | Indore       |
| indore        | Indore       |
| INDORE        | Indore       |
| Mumbai        | Mumbai       |

**Steps:** Select the column → Transform → Replace Values → Enter the old and new values.

### **F. Remove Blank Rows**

Blank rows can affect data quality and reporting.

Example:

| Product  | Sales |
| -------- | ----- |
| Laptop   | 50000 |
| Mouse    | 1000  |
| null     | null  |
| Keyboard | 2000  |

After removing blank rows:

| Product  | Sales |
| -------- | ----- |
| Laptop   | 50000 |
| Mouse    | 1000  |
| Keyboard | 2000  |

**Steps:** Home → Remove Rows → Remove Blank Rows.

Note: Do not automatically remove all null values. First check whether missing values represent valid business information.

### **G. Split Columns**

Split Columns divides one column into multiple columns using a delimiter or character position.

Example:

Original data:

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

**Steps:** Select column → Transform → Split Column → By Delimiter → Select Space.

### **H. Filter Rows**

Filtering allows analysts to display only records matching specific conditions.

Example:

Original sales data:

| Product  | Sales |
| -------- | ----- |
| Laptop   | 50000 |
| Mouse    | 1000  |
| Monitor  | 15000 |
| Keyboard | 2000  |

Filter Sales greater than ₹10,000:

| Product | Sales |
| ------- | ----- |
| Laptop  | 50000 |
| Monitor | 15000 |

**Steps:** Click the column filter dropdown → Select Number Filters → Greater Than → Enter 10000.

## **8. Applied Steps in Power Query**

Power Query automatically records transformations as Applied Steps.

For example:

[Stop ignoring the Applied Steps pane: 5 Power Query tricks for faster data cleanup](https://images.openai.com/static-rsc-4/07xgtu2U5lQg0Ucc8dS0GuD3v9f-47sp1tBdV8saNw2zVhAJ6oFZewOrXG-L19whrBcGioSTCAfKu_153Tx5Fq-DJdKP3bKFkrlyPJJNB5ZhfuW6fBqcVHWna4xcYNa9x0liT_Drtfua_Y0yuuZr6hf5kT5ULrKSLxSD72vdW7A?purpose=inline)

[tech.yahoo.com](https://tech.yahoo.com/computing/articles/stop-ignoring-applied-steps-pane-133016609.html?utm_source=chatgpt.com)

Example sequence:

1. Source – Connect to Excel.
2. Navigation – Select the required sheet.
3. Changed Type – Set correct data types.
4. Removed Duplicates – Remove repeated records.
5. Renamed Columns – Improve column names.
6. Filtered Rows – Remove unwanted records.

**Why are Applied Steps important?**

- Track every transformation.
- Modify previous steps.
- Reproduce the cleaning process.
- Automatically apply transformations when refreshing data.

**Remember:** Power Query uses recorded steps to repeat data preparation without manually performing every operation again.

## **9. Power Query vs DAX**

Both are important in Power BI, but they serve different purposes.

| Power Query                        | DAX                                     |
| ---------------------------------- | --------------------------------------- |
| Cleans and transforms data         | Performs calculations and analysis      |
| Used before loading into the model | Used within the data model              |
| Uses M language                    | Uses DAX language                       |
| Removes duplicates                 | Calculates total sales                  |
| Changes data types                 | Calculates profit margin                |
| Filters and reshapes data          | Creates measures and calculated columns |

**Example:**

Power Query: Remove duplicate customer records.

DAX: Calculate total revenue.

```dax
Total Sales = SUM(Sales[Sales Amount])
```

**Remember:**

- Power Query = Data Preparation.
- DAX = Data Calculation and Analysis.

## **10. Practical Business Example**

**Scenario: Lotus Electronics – Sales Data Preparation**

You are working as a Data Analyst for Lotus Electronics.

The company maintains sales records in Excel, but the dataset contains:

- Duplicate orders.
- Incorrect column names.
- Missing values.
- Incorrect date formats.
- Unnecessary columns.
- Inconsistent product categories.

Your task is to prepare the dataset in Power BI using Power Query.

### **Before Cleaning**

| Order ID | Prod_Nm  | Sales | City   |
| -------- | -------- | ----- | ------ |
| 101      | Laptop   | 50000 | Indore |
| 102      | Mouse    | 1000  | indore |
| 101      | Laptop   | 50000 | Indore |
| 103      | Keyboard | 2000  | Mumbai |
| 104      | Monitor  | null  | Pune   |

### **After Cleaning**

| Order ID | Product Name | Sales | City   |
| -------- | ------------ | ----- | ------ |
| 101      | Laptop       | 50000 | Indore |
| 102      | Mouse        | 1000  | Indore |
| 103      | Keyboard     | 2000  | Mumbai |
| 104      | Monitor      | null  | Pune   |

Transformations performed:

1. Removed duplicate order records.
2. Renamed columns.
3. Standardized city names.
4. Checked missing sales values.
5. Verified column data types.
6. Removed unnecessary columns.

**Business Outcome:** The dataset is now more consistent and ready for data modeling and reporting.

## **11. Important Power BI Shortcuts and Terms**

| Term           | Meaning                                           |
| -------------- | ------------------------------------------------- |
| Get Data       | Connect to a data source                          |
| Transform Data | Open Power Query Editor                           |
| Close & Apply  | Apply transformations and load data               |
| Refresh        | Update data from the source                       |
| Load           | Import data into the model                        |
| Query          | A set of data connection and transformation steps |
| ETL            | Extract, Transform, Load                          |
| M Language     | Language used by Power Query                      |
| Data Model     | Structured tables and relationships               |
| Applied Steps  | Recorded transformation operations                |

## **12. Quick Revision**

| Topic            | What to Remember                             |
| ---------------- | -------------------------------------------- |
| Power BI         | Business Intelligence and visualization tool |
| Ecosystem        | Desktop, Service, Mobile, Gateway            |
| Power BI Desktop | Build reports and data models                |
| Importing Data   | Connect and load business information        |
| Data Sources     | Excel, CSV, SQL, APIs, cloud services        |
| Power Query      | Data cleaning and transformation             |
| ETL              | Extract → Transform → Load                   |
| Transformations  | Remove duplicates, filter, split, rename     |
| Applied Steps    | Record transformation history                |
| DAX              | Perform calculations and create measures     |

## **Day 31 — Key Takeaway**

Power BI is not just a chart-making tool. It provides an end-to-end environment for connecting data, cleaning information, building data models, performing calculations, and creating interactive business reports.

**Raw Data → Get Data → Power Query → Clean Data → Data Model → Reports**

## **13. Knowledge Check — Day 31**

Test your understanding of Power BI fundamentals.
