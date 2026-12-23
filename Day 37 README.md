# **PHASE 10 — API + DATA EXTRACTION**

## **Day 37 — Working with APIs and Extracting Data Using Python**

### **1. Learning Objectives**

By the end of Day 37, you should be able to:

- Understand what an API is and why businesses use APIs.
- Understand HTTP and common HTTP methods.
- Differentiate between GET and POST requests.
- Understand JSON data and API request/response structures.
- Extract data from REST APIs using Python's `requests` library.
- Understand API authentication.
- Convert JSON responses into Pandas DataFrames.
- Clean, analyze, and save extracted API data.
- Build a basic end-to-end API data extraction workflow.

# **2. What is an API?**

**API stands for Application Programming Interface.**

An API allows two software applications to communicate and exchange data with each other.

In simple terms, an API acts as a bridge between two applications.

**Example:**

Imagine Lotus Electronics wants to display the latest order information from its e-commerce platform in a Data Analytics dashboard.

Instead of manually downloading order data, Python can communicate with the e-commerce platform through its API and retrieve the required information.

[What's an API? - by Ashish Pratap Singh](https://images.openai.com/static-rsc-4/vBoqszUn68JM9oRbIh58QZLjaW092mVrjOKbaZnUVCFSiu7ZF2MJ0-jeu9ZHEyqKWnCHI6Ehr3arDcitQXh6FIjU5cI6AbVQ4bL6Q0SF3r6LjwY-WYwQD9ZazxkOf27z-zrJwyMVuCBJI7xNd5LU1wIgp86zoO64XDe0ThxrSgI?purpose=inline)

[blog.algomaster.io](https://blog.algomaster.io/p/whats-an-api?utm_source=chatgpt.com)

### **Real-world examples of APIs**

| Application         | API usage                                     |
| ------------------- | --------------------------------------------- |
| Weather application | Retrieves current weather information         |
| Google Maps         | Retrieves location and route information      |
| Payment gateway     | Processes payment requests                    |
| E-commerce platform | Retrieves customers, products, and orders     |
| Banking application | Retrieves account and transaction information |
| Social media        | Retrieves permitted posts and engagement data |

### **Why do Data Analysts use APIs?**

APIs allow analysts to collect data directly from different systems.

For example:

- Retrieve daily sales data from an e-commerce platform.
- Fetch customer information from a CRM.
- Collect website traffic information.
- Retrieve financial or exchange-rate data.
- Extract product and inventory information.

**Remember:** An API is a data access interface. It does not automatically provide access to every piece of information in a system. Access depends on the API's permissions and available endpoints.

# **3. What is HTTP?**

**HTTP stands for Hypertext Transfer Protocol.**

It is a communication protocol used by clients and servers to exchange information over the web.

When Python sends a request to an API, HTTP defines how the request is sent and how the server responds.

### **How HTTP communication works**

[Understanding HTTP: A Complete Guide to How the Web Communicates | by Akash Vijay | Dec, 2025 | Medium](https://images.openai.com/static-rsc-4/XltWEMChljo22TyENhgmdomXiLutqD1WzDEJccU3N-3swoEXnQJzOvZkS-xElroGhMQqvo2W3fnCBoDtTIx0W62W7ZlNmRTsrV_ZrCpdRYGXcY1b-7Y9C_iUDx5GDtj7XCiLk8wsN70ICQ76w_eawMTNrpPhp912_ZFTb8dxYxI?purpose=inline)

[medium.com](https://medium.com/%40akashvijay789/understanding-http-a-complete-guide-to-how-the-web-communicates-7e4e432f99b0?utm_source=chatgpt.com)

1. Python sends an HTTP request to the API server.
2. The server receives and processes the request.
3. The server returns an HTTP response.
4. Python reads the response and extracts the data.

### **Important HTTP methods**

| Method | Purpose                      | Example                           |
| ------ | ---------------------------- | --------------------------------- |
| GET    | Retrieve data                | Fetch customer records            |
| POST   | Submit or create data        | Create a new order                |
| PUT    | Replace an existing resource | Update a complete customer record |
| PATCH  | Partially update a resource  | Update a customer's email         |
| DELETE | Delete a resource            | Delete a permitted record         |

**For Data Analytics:** GET is especially important because analysts frequently use it to retrieve data.

POST is also useful to understand because some APIs require POST requests even for data retrieval, such as when sending complex filters in a request body.

# **4. GET Request**

A GET request is used to retrieve information from an API.

### **Example**

Suppose Lotus Electronics wants to retrieve a list of products.

An API endpoint might look like this:

```plaintext
https://api.example.com/products
```

Python GET request:

```python
import requests

url = "https://api.example.com/products"

response = requests.get(url)

print(response.status_code)
print(response.text)
```

**Explanation:**

- `import requests` imports the Python requests library.
- `url` stores the API endpoint.
- `requests.get()` sends a GET request.
- `response` stores the server's response.
- `response.status_code` displays the HTTP status code.
- `response.text` displays the response body as text.

The example endpoint is illustrative, not a real Lotus Electronics API.

### **Common HTTP status codes**

| Status code | Meaning                                               |
| ----------- | ----------------------------------------------------- |
| 200         | OK — request successful                               |
| 201         | Created — resource created                            |
| 204         | No Content — successful request without response body |
| 400         | Bad Request                                           |
| 401         | Unauthorized — authentication missing or invalid      |
| 403         | Forbidden — access not permitted                      |
| 404         | Not Found                                             |
| 429         | Too Many Requests                                     |
| 500         | Internal Server Error                                 |
| 503         | Service Unavailable                                   |

**Remember:** A successful HTTP response does not always mean the returned data is complete or correct. Analysts must still validate the data.

# **5. POST Request Concept**

A POST request sends data to an API server.

It is commonly used to create a resource or submit information.

### **Example: Creating an order**

```python
import requests

url = "https://api.example.com/orders"

order_data = {
    "customer_id": 101,
    "product": "Laptop",
    "quantity": 2,
    "amount": 85000
}

response = requests.post(url, json=order_data)

print(response.status_code)
print(response.text)
```

### **GET vs POST**

| GET                               | POST                                     |
| --------------------------------- | ---------------------------------------- |
| Retrieves data                    | Sends data to the server                 |
| Parameters commonly appear in URL | Data commonly appears in request body    |
| Generally used for reading        | Commonly used for creating or submitting |
| Should not modify server data     | May create or modify server data         |

**Business application:** A Data Analyst may use GET to retrieve sales records and POST to submit a report-generation request to an analytics service.

# **6. What is JSON?**

**JSON stands for JavaScript Object Notation.**

JSON is a lightweight data format used to exchange information between applications.

Most REST APIs return data in JSON format.

### **Example JSON response**

```json
{
    "order_id": 101,
    "customer": "Rahul",
    "product": "Laptop",
    "quantity": 2,
    "sales": 85000,
    "city": "Indore"
}
```

### **JSON data types**

| JSON type | Example                |
| --------- | ---------------------- |
| String    | `"Rahul"`              |
| Number    | `85000`                |
| Boolean   | `true`                 |
| Null      | `null`                 |
| Object    | `{ "city": "Indore" }` |
| Array     | `[101, 102, 103]`      |

### **JSON Array Example**

An API often returns multiple records in an array:

```json
{
    "orders": [
        {
            "order_id": 101,
            "customer": "Rahul",
            "sales": 85000
        },
        {
            "order_id": 102,
            "customer": "Priya",
            "sales": 45000
        },
        {
            "order_id": 103,
            "customer": "Amit",
            "sales": 62000
        }
    ]
}
```

Here:

- `orders` is the key.
- The value of `orders` is an array.
- Each object inside the array represents one order.

**Remember:** JSON is a data exchange format. Python can convert JSON into dictionaries, lists, and other Python objects.

# **7. API Request and Response**

An API request contains information sent by the client to the server.

An API response contains information returned by the server.

### **Request components**

| Component  | Description                                 |
| ---------- | ------------------------------------------- |
| URL        | API endpoint                                |
| Method     | GET, POST, PUT, etc.                        |
| Headers    | Additional request information              |
| Parameters | Filters or query values                     |
| Body       | Data sent to the server, commonly with POST |

### **Example request**

```python
import requests

url = "https://api.example.com/orders"

params = {
    "city": "Indore",
    "limit": 10
}

response = requests.get(url, params=params)
```

Here, the parameters ask the API to return up to 10 records for Indore, assuming the API supports these filters.

### **Response components**

| Component   | Description                                |
| ----------- | ------------------------------------------ |
| Status code | Indicates request result                   |
| Headers     | Information about the response             |
| Body        | Returned data                              |
| JSON        | Structured response data when JSON is used |

# **8. Python Requests Library**

The `requests` library is used to send HTTP requests from Python.

### **Installation**

Run this command in Jupyter Notebook:

```python
!pip install requests
```

Import the library:

```python
import requests
```

### **Important requests methods and properties**

| Method / Property             | Purpose                                   |
| ----------------------------- | ----------------------------------------- |
| `requests.get()`              | Send GET request                          |
| `requests.post()`             | Send POST request                         |
| `response.status_code`        | Get status code                           |
| `response.text`               | Get response as text                      |
| `response.json()`             | Convert JSON response into Python objects |
| `response.headers`            | Get response headers                      |
| `response.url`                | Get final request URL                     |
| `response.raise_for_status()` | Raise an exception for HTTP errors        |

### **Practical example using a public test API**

We will use JSONPlaceholder, a public testing API.

Endpoint:

`https://jsonplaceholder.typicode.com/posts`

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

response = requests.get(url, timeout=30)

response.raise_for_status()

data = response.json()

print(data[:3])
```

**Explanation:**

1. Send a GET request.
2. Wait for the response, with a timeout.
3. Check for HTTP errors.
4. Convert JSON into Python data.
5. Display the first three records.

# **9. API Authentication Concept**

Some APIs are public, while others require authentication.

**API authentication verifies the identity or permissions of the application or user requesting data.**

### **Common authentication methods**

| Method               | Explanation                                                |
| -------------------- | ---------------------------------------------------------- |
| API Key              | A unique key provided by the API service                   |
| Bearer Token         | A token sent in the request header                         |
| Basic Authentication | Uses a username and password                               |
| OAuth 2.0            | Authorization framework commonly used for delegated access |

### **Example: API Key**

```python
import requests

url = "https://api.example.com/orders"

headers = {
    "X-API-Key": "YOUR_API_KEY"
}

response = requests.get(
    url,
    headers=headers,
    timeout=30
)
```

The header name and authentication format depend on the API provider.

### **Example: Bearer Token**

```python
headers = {
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
}

response = requests.get(
    url,
    headers=headers,
    timeout=30
)
```

### **Best practices**

- Never share API keys publicly.
- Do not hardcode real secrets in notebooks or GitHub repositories.
- Store credentials in environment variables or a secure secret manager.
- Use HTTPS.
- Follow the API provider's rate limits and terms of use.
- Request only the permissions and data you need.

# **10. Extracting API Data**

Now let's perform a practical Data Analytics exercise.

**Business scenario:**

Lotus Electronics wants to retrieve order data from an API and analyze sales performance using Python.

For practice, we will use the public JSONPlaceholder test API. Its sample posts are not actual sales records, so we will treat them as order-like demonstration records.

### **Step 1 — Import libraries**

```python
import requests
import pandas as pd
```

### **Step 2 — Define API URL**

```python
url = "https://jsonplaceholder.typicode.com/posts"
```

### **Step 3 — Send GET request**

```python
response = requests.get(url, timeout=30)

response.raise_for_status()
```

### **Step 4 — Extract JSON data**

```python
json_data = response.json()

print(type(json_data))
print(json_data[:2])
```

The returned data is a Python list containing dictionaries.

### **Step 5 — Convert JSON into DataFrame**

```python
df = pd.DataFrame(json_data)

print(df.head())
```

[Making a Simple API call to the YouTube Data API, retrieve JSON responses and store the data in a Pandas DataFrame.](https://images.openai.com/static-rsc-4/kn7wufq4_00kxQ6lcK7K9IXSK2LfW_9_nyZCC5SHU0EE2Xaq4xE2zsTPxwBFHh9J5t_2YdbwoupeTigjDF_dE0SHhuVTOSbwVvLoQzb6qlDreec7lLWaiJthqQ2Dan8XN0RvCYNOYktw28eNkbeceLQBLTaj6rZNP3zGTcg18dg?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/making-simple-api-call-youtube-data-retrieve-json-responses-nwoye?utm_source=chatgpt.com)

The DataFrame will contain columns such as:

- `userId`
- `id`
- `title`
- `body`

### **What happened?**

**REST API**

Endpoint containing data

**JSON Response**

List of dictionaries

**Python Requests**

Sends request and receives response

**Pandas DataFrame**

Tabular data

**Cleaning → Analysis**

Ready for analytics

# **11. Loading API Data into Pandas**

Pandas provides several ways to convert API data into DataFrames.

### **Method 1 — Direct conversion**

```python
df = pd.DataFrame(json_data)
```

Use this when JSON contains a list of records.

### **Method 2 — JSON with nested records**

Consider this JSON structure:

```python
data = {
    "orders": [
        {"order_id": 1, "sales": 5000},
        {"order_id": 2, "sales": 7000},
        {"order_id": 3, "sales": 6000}
    ]
}
```

Extract the nested records:

```python
df = pd.DataFrame(data["orders"])

print(df)
```

### **Method 3 — Using json_normalize()**

When JSON contains nested objects, use `pd.json_normalize()`.

```python
data = [
    {
        "order_id": 101,
        "customer": {
            "name": "Rahul",
            "city": "Indore"
        },
        "sales": 85000
    },
    {
        "order_id": 102,
        "customer": {
            "name": "Priya",
            "city": "Bhopal"
        },
        "sales": 45000
    }
]

df = pd.json_normalize(data)

print(df)
```

The resulting columns include:

- `order_id`
- `customer.name`
- `customer.city`
- `sales`

**Remember:** Use `pd.DataFrame()` for straightforward tabular JSON and `pd.json_normalize()` for nested JSON objects.

# **12. Cleaning Extracted API Data**

API data may contain missing values, duplicate records, inconsistent data types, or unnecessary columns.

Before analysis, perform data validation and cleaning.

### **Check the data**

```python
df.head()
```

```python
df.info()
```

```python
df.isnull().sum()
```

```python
df.duplicated().sum()
```

### **Remove duplicate records**

```python
df = df.drop_duplicates()
```

### **Handle missing values**

```python
df = df.dropna()
```

Use `dropna()` only when removing those rows is appropriate. For some datasets, filling missing values is better.

Example:

```python
df["sales"] = df["sales"].fillna(0)
```

### **Convert data types**

```python
df["sales"] = pd.to_numeric(
    df["sales"],
    errors="coerce"
)
```

### **Select required columns**

```python
df = df[["id", "userId", "title", "body"]]
```

**Important:** Our JSONPlaceholder sample does not contain real sales values. The sales cleaning example applies to an actual sales API dataset with a `sales` field.

# **13. Analyzing Extracted Data**

Once data is clean, we can perform basic analysis.

Using the JSONPlaceholder dataset:

### **Total records**

```python
print("Total Records:", len(df))
```

### **Check unique users**

```python
print("Unique Users:", df["userId"].nunique())
```

### **Count records by user**

```python
user_summary = df.groupby("userId").size()

print(user_summary)
```

### **Find records with the longest titles**

```python
df["title_length"] = df["title"].str.len()

top_records = df.sort_values(
    "title_length",
    ascending=False
)

print(top_records.head())
```

### **Why is this useful?**

A Data Analyst can use the same approach on real API data to calculate:

- Total sales.
- Total orders.
- Average order value.
- Unique customers.
- Sales by product.
- Monthly revenue.
- Regional performance.

# **14. Saving Extracted API Data**

After extraction and cleaning, data can be saved for future use.

### **Save as CSV**

```python
df.to_csv("api_data.csv", index=False)
```

### **Save as Excel**

```python
df.to_excel("api_data.xlsx", index=False)
```

### **Save as JSON**

```python
df.to_json("api_data.json", orient="records", indent=4)
```

### **Read saved files**

```python
csv_df = pd.read_csv("api_data.csv")

excel_df = pd.read_excel("api_data.xlsx")

json_df = pd.read_json("api_data.json")
```

### **Common file formats**

| Format  | Usage                                            |
| ------- | ------------------------------------------------ |
| CSV     | Simple tabular data exchange                     |
| Excel   | Business reporting and analysis                  |
| JSON    | Structured data exchange                         |
| Parquet | Efficient analytical storage for larger datasets |

**Best practice:** Include a date or extraction timestamp in production filenames when you need to maintain historical API extracts.

# **15. Complete Practical Project — API to Pandas**

Let's combine the complete process into one Python script.

Practical exercise

```python
import requests
import pandas as pd

# STEP 1: API URL
url = "https://jsonplaceholder.typicode.com/posts"

# STEP 2: Send GET request
response = requests.get(url, timeout=30)

# STEP 3: Check response
response.raise_for_status()

# STEP 4: Extract JSON
data = response.json()

# STEP 5: Convert JSON to DataFrame
df = pd.DataFrame(data)

# STEP 6: Inspect data
print("First 5 Records:")
print(df.head())

print("\nDataset Information:")
df.info()

# STEP 7: Check missing values
print("\nMissing Values:")
print(df.isnull().sum())

# STEP 8: Remove duplicates
df = df.drop_duplicates()

# STEP 9: Add a calculated column
df["title_length"] = df["title"].str.len()

# STEP 10: Perform analysis
print("\nTotal Records:", len(df))

print(
    "\nUnique Users:",
    df["userId"].nunique()
)

# STEP 11: Save extracted data
df.to_csv("api_extracted_data.csv", index=False)

print("\nAPI data extracted and saved successfully!")
```

This script demonstrates the complete workflow using a public test API. In a real business project, replace the endpoint with an authorized business API and use its actual data fields.

# **16. Important API Concepts for Data Analysts**

| Concept          | Meaning                                       |
| ---------------- | --------------------------------------------- |
| Endpoint         | Specific API URL used to access a resource    |
| Query Parameters | Values used to filter or customize a request  |
| Headers          | Additional request metadata                   |
| Authentication   | Verifies identity or permissions              |
| Pagination       | Retrieves large datasets in multiple pages    |
| Rate Limit       | Restricts how frequently an API can be called |
| Timeout          | Maximum time Python waits for a response      |
| Status Code      | Indicates the outcome of a request            |
| Response Body    | Data returned by the server                   |

### **What is pagination?**

Some APIs do not return all records in one request. Instead, they divide records into pages.

For example:

- Page 1: Orders 1–100
- Page 2: Orders 101–200
- Page 3: Orders 201–300

An analyst must retrieve every required page to build a complete dataset.

Common pagination approaches include:

- Page number and page size.
- Offset and limit.
- Cursor-based pagination.

### **What is a rate limit?**

An API may restrict the number of requests allowed within a specific period.

For example, an API might permit 100 requests per minute.

If the limit is exceeded, the API may return status code `429`.

**Best practice:** Use pagination carefully, respect rate limits, handle temporary errors, and avoid repeatedly downloading unchanged data.

# **17. Business Use Case — Lotus Electronics**

Suppose Lotus Electronics has an order-management API.

The API provides the following information:

| Order ID | Customer | Product | City   | Quantity | Sales   |
| -------- | -------- | ------- | ------ | -------- | ------- |
| 1001     | Rahul    | Laptop  | Indore | 1        | ₹65,000 |
| 1002     | Priya    | Mobile  | Bhopal | 2        | ₹40,000 |
| 1003     | Amit     | Tablet  | Indore | 1        | ₹25,000 |
| 1004     | Neha     | Laptop  | Ujjain | 1        | ₹65,000 |

A Data Analyst can extract this information using an API and answer business questions:

1. What is the total sales revenue?
2. Which city generates the highest sales?
3. Which product category performs best?
4. How many unique customers placed orders?
5. What is the average order value?
6. Which products have the highest demand?

Example Pandas analysis, assuming the extracted data contains the columns shown:

```python
total_sales = df["sales"].sum()

total_orders = df["order_id"].nunique()

average_order_value = (
    total_sales / total_orders
)

city_sales = (
    df.groupby("city")["sales"]
    .sum()
    .sort_values(ascending=False)
)

print("Total Sales:", total_sales)
print("Total Orders:", total_orders)
print("Average Order Value:", average_order_value)
print(city_sales)
```

This is how API extraction becomes part of a real business analytics workflow.

# **18. Best Practices and Common Mistakes**

| Best Practice              | Why it matters                             |
| -------------------------- | ------------------------------------------ |
| Check status codes         | Detect failed requests                     |
| Use timeouts               | Prevent requests from hanging indefinitely |
| Validate JSON structure    | Avoid unexpected data errors               |
| Handle pagination          | Avoid incomplete datasets                  |
| Protect API credentials    | Prevent unauthorized access                |
| Respect rate limits        | Avoid blocked requests                     |
| Check duplicates and nulls | Improve data quality                       |
| Save raw API responses     | Preserve the original extracted data       |
| Log extraction time        | Support traceability and auditing          |

### **Common mistakes**

- Treating JSON as a DataFrame without checking its structure.
- Forgetting authentication headers.
- Ignoring HTTP errors.
- Extracting only the first page of data.
- Assuming all APIs return JSON.
- Overlooking nested JSON structures.
- Sharing API keys in public notebooks.
- Assuming an empty response means the extraction was successful.

# **19. Quick Revision**

| Topic              | Key takeaway                             |
| ------------------ | ---------------------------------------- |
| API                | Allows applications to communicate       |
| HTTP               | Protocol for client-server communication |
| GET                | Retrieves data                           |
| POST               | Sends data to the server                 |
| JSON               | Common API data format                   |
| Request            | Information sent to an API               |
| Response           | Information returned by an API           |
| Requests           | Python library for HTTP communication    |
| Authentication     | Controls access to APIs                  |
| DataFrame          | Tabular structure in Pandas              |
| `json_normalize()` | Converts nested JSON into tabular data   |
| `to_csv()`         | Saves DataFrame as CSV                   |
| Pagination         | Retrieves data across multiple pages     |
| Rate limit         | Controls request frequency               |

## **20. Knowledge Check**

**Day 37 quiz**

0 / 6 answered

**1. What does API stand for?**

Application Programming Interface

Advanced Python Integration

Application Processing Information



**2. Which HTTP method is commonly used to retrieve API data?**

POST

GET

DELETE



**3. Which method converts a JSON response into Python objects?**

response.text()

response.json()

response.data()



**4. Which Pandas function converts nested JSON records into a DataFrame?**

pd.json_normalize()

pd.read_csv()

pd.merge()



**5. What does HTTP status code 401 usually indicate?**

Request successful

Unauthorized

Resource not found



**6. Why is pagination important?**

To format charts

To retrieve large datasets in multiple pages

To remove duplicate rows



Submit answers

## **21. Practical Assignment**

**Task: Extract API data and create a Pandas dataset.**

Use the public test API:

`https://jsonplaceholder.typicode.com/posts`

Complete these tasks:

1. Import `requests` and `pandas`.
2. Send a GET request.
3. Check the HTTP status code.
4. Extract the JSON response.
5. Convert JSON into a Pandas DataFrame.
6. Display the first 10 records.
7. Check columns, data types, missing values, and duplicates.
8. Count unique users.
9. Calculate title length for each record.
10. Save the cleaned dataset as CSV and Excel.

**Expected deliverables:**

- Python notebook (`.ipynb`).
- Extracted CSV file.
- Extracted Excel file.
- Short explanation of the extraction and cleaning process.

## **Day 37 — Final Workflow**

## **API Data Extraction Pipeline**

**01**

**REST API**

Identify the API endpoint

**02**

**JSON Response**

Receive structured data

**03**

**Python Requests**

Send HTTP requests and handle responses

**04**

**Pandas**

Convert JSON into DataFrame

**05**

**Cleaning**

Validate, clean and transform data

**06**

**Analysis**

Generate business insights

Complete

**Key takeaway:** A Data Analyst should know how to collect data not only from Excel and databases, but also directly from APIs. API extraction makes it possible to build automated, repeatable data pipelines and analyze information from live business systems.

**Next topic:** Day 38 — Web Scraping with Python, including HTML basics, BeautifulSoup, extracting tables and text, handling pagination, and saving scraped data into Pandas.
