# Jcars Power BI Dashboard

## Project Objective

The objective of the **Jcars Project** was to analyze vehicle sales data and develop an interactive **Power BI dashboard** that enables management to monitor key business metrics, including **sales performance, revenue, profitability, customer behavior, and regional and branch performance**.

The dashboard transforms raw sales data into actionable insights that support **data-driven decision-making**, helping the business identify growth opportunities, improve profitability, optimize operations, and better understand customer and market trends.

---

## Data Architecture and Technology Stack

The project used a cloud-based PostgreSQL database hosted on **Aiven** as the data source for Power BI.

**Tools and technologies used:**

* **PostgreSQL** – Data storage and querying
* **Aiven** – Cloud database hosting
* **Power BI Desktop** – Data visualization and dashboard development
* **DAX** – Data modeling and KPI calculations
* **SQL** – Data loading, validation, and analysis

---

## Importing Data into Aiven PostgreSQL

The cleaned Jcars dataset was stored in a PostgreSQL database hosted on Aiven.

### Steps followed:

1. Created a **PostgreSQL database instance** on Aiven.
2. Retrieved the required database connection details, including:

   * Host
   * Port
   * Database name
   * Username
   * Password
3. Connected to the PostgreSQL database using the appropriate database client.
4. Created the required database table(s).
5. Imported the cleaned Jcars dataset into PostgreSQL using SQL import commands.
6. Performed validation checks to confirm that the records were successfully loaded and that the data was consistent with the original dataset.

---

## Connecting Power BI to Aiven PostgreSQL

After loading the dataset into PostgreSQL, I connected **Power BI Desktop** directly to the database.

### Steps followed:

1. Opened **Power BI Desktop**.
2. Selected **Get Data**.
3. Selected **PostgreSQL Database** from the available data sources.
4. Entered the **Aiven PostgreSQL server/host and database name**.
5. Provided the required database credentials.
6. Selected the relevant PostgreSQL table(s).
7. Loaded the data into Power BI.
8. Created the required data model, calculated measures, and interactive dashboard visuals using **DAX and Power BI**.

---

## Dashboard Development

The dashboard was designed to provide management with a centralized view of business performance.

Key areas analyzed include:

* **Sales Revenue**
* **Vehicles Sold**
* **Number of Orders**
* **Gross Profit**
* **Gross Profit Margin**
* **Customer Ratings**
* **Vehicle Type Performance**
* **Car Make and Model Performance**
* **Regional and Branch Performance**
* **Payment Method Performance**
* **Lead Source Performance**
* **Order Fulfillment**
* **Monthly Sales Trends**

Interactive slicers were also incorporated to allow users to filter the dashboard by dimensions such as **Month, Region, Car Make, Payment Status, and Vehicle Type**.

The resulting dashboard enables users to move from high-level KPIs to detailed business analysis and identify trends and opportunities more efficiently.


# **The Measures and Calculations I Created**

Some of the DAX Measures used include:
### 1. Total Sales Revenue

```DAX
Total Sales Revenue =
SUM ( 'power bi jcars'[Revenue Recorded.1] )
```

### 2. Total Cars Sold

```DAX
Total Cars Sold =
SUM ( 'power bi jcars'[Units Sold] )
```

### 3. Number of Orders

```DAX
Number of Orders =
DISTINCTCOUNT ( 'power bi jcars'[Order ID] )
```

### 4. Gross Profit

```DAX
Gross Profit =
SUMX (
    'power bi jcars',
    'power bi jcars'[Revenue Recorded.1]
        + 'power bi jcars'[Delivery Fee.1]
        - ( 'power bi jcars'[Units Sold] * 'power bi jcars'[Unit Costt] )
        - 'power bi jcars'[Logistics Cost.1]
)
```

### 5. Gross Profit Margin

```DAX
Gross Profit Margin =
DIVIDE (
    [Gross Profit],
    [Total Sales Revenue],
    0
)
```

### 6. Top Delivery Status

```DAX
Top Delivery Status =
VAR TopStatus =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Delivery Status] ),
        [Number of Orders],
        DESC
    )
VAR StatusName =
    MAXX (
        TopStatus,
        'power bi jcars'[Delivery Status]
    )
VAR OrderCount =
    MAXX (
        TopStatus,
        [Number of Orders]
    )
RETURN
    StatusName
        & " = "
        & FORMAT ( OrderCount, "#,##0" )
        & " Orders"
```

### 7. Top Lead Source by Revenue

```DAX
Top Lead Source by Revenue =
VAR TopLeadSource =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Lead Source] ),
        [Total Sales Revenue],
        DESC
    )
VAR LeadSourceName =
    MAXX (
        TopLeadSource,
        'power bi jcars'[Lead Source]
    )
VAR Revenue =
    MAXX (
        TopLeadSource,
        [Total Sales Revenue]
    )
RETURN
    LeadSourceName
        & " = "
        & FORMAT ( Revenue, "#,##0" )
```

### 8. Top Payment Method by Revenue

```DAX
Top Payment Method by Revenue =
VAR TopPaymentMethod =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Payment Method] ),
        [Total Sales Revenue],
        DESC
    )
VAR PaymentMethodName =
    MAXX (
        TopPaymentMethod,
        'power bi jcars'[Payment Method]
    )
VAR Revenue =
    MAXX (
        TopPaymentMethod,
        [Total Sales Revenue]
    )
RETURN
    PaymentMethodName
        & " = "
        & FORMAT ( Revenue, "#,##0" )
```

### 9. Top Customer Type by Revenue

```DAX
Top Customer Type by Revenue =
VAR TopCustomerType =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Customer Type] ),
        [Total Sales Revenue],
        DESC
    )
VAR CustomerTypeName =
    MAXX (
        TopCustomerType,
        'power bi jcars'[Customer Type]
    )
VAR Revenue =
    MAXX (
        TopCustomerType,
        [Total Sales Revenue]
    )
RETURN
    CustomerTypeName
        & " = "
        & FORMAT ( Revenue, "#,##0" )
```

### 10. Top-Selling Car Model

```DAX
Top-Selling Car Model =
VAR TopModel =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Car Model] ),
        [Total Cars Sold],
        DESC
    )
RETURN
    MAXX (
        TopModel,
        'power bi jcars'[Car Model]
    )
```

### 11. Average Delivery Time (Days)

```DAX
Average Delivery Time (Days) =
AVERAGEX (
    'power bi jcars',
    DATEDIFF (
        'power bi jcars'[Order Date.1],
        'power bi jcars'[Delivery Date.1],
        DAY
    )
)
```

### 12. Average Customer Rating

```DAX
Average Customer Rating =
AVERAGE ( 'power bi jcars'[Customer Rating] )
```

### 13. Best Car Make and Model by Profit Margin

```DAX
Best Car Make and Model by Profit Margin =
VAR TopCar =
    TOPN (
        1,
        SUMMARIZE (
            'power bi jcars',
            'power bi jcars'[Car Make],
            'power bi jcars'[Car Model],
            "Profit Margin", [Gross Profit Margin]
        ),
        [Profit Margin],
        DESC
    )
VAR CarMake =
    MAXX (
        TopCar,
        'power bi jcars'[Car Make]
    )
VAR CarModel =
    MAXX (
        TopCar,
        'power bi jcars'[Car Model]
    )
VAR ProfitMargin =
    MAXX (
        TopCar,
        [Profit Margin]
    )
RETURN
    CarMake
        & " - "
        & CarModel
        & " ("
        & FORMAT ( ProfitMargin, "0.00%" )
        & ")"
```

### 14. Best-Performing Vehicle Type

```DAX
Best-Performing Vehicle Type =
VAR TopRevenueVehicle =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Vehicle Type] ),
        [Total Sales Revenue],
        DESC
    )
VAR TopUnitsVehicle =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Vehicle Type] ),
        [Total Cars Sold],
        DESC
    )
VAR TopRevenueType =
    MAXX (
        TopRevenueVehicle,
        'power bi jcars'[Vehicle Type]
    )
VAR TopUnitsType =
    MAXX (
        TopUnitsVehicle,
        'power bi jcars'[Vehicle Type]
    )
RETURN
    "Revenue: "
        & TopRevenueType
        & " | Units Sold: "
        & TopUnitsType
```

### 15. Most Returned or Cancelled Car

```DAX
Most Returned or Cancelled Car =
VAR TopCar =
    TOPN (
        1,
        SUMMARIZE (
            'power bi jcars',
            'power bi jcars'[Car Model],
            "ReturnCancelCount",
                CALCULATE (
                    COUNTROWS ( 'power bi jcars' ),
                    'power bi jcars'[Delivery Status]
                        IN { "Returned", "Cancelled" }
                )
        ),
        [ReturnCancelCount],
        DESC
    )
VAR CarModel =
    MAXX (
        TopCar,
        'power bi jcars'[Car Model]
    )
VAR ReturnCancelCount =
    MAXX (
        TopCar,
        [ReturnCancelCount]
    )
RETURN
    CarModel
        & " = "
        & FORMAT ( ReturnCancelCount, "#,##0" )
        & " Returns/Cancellations"
```

### 16. Top Branch by Revenue

```DAX
Top Branch by Revenue =
VAR TopBranch =
    TOPN (
        1,
        VALUES ( 'power bi jcars'[Branch] ),
        [Total Sales Revenue],
        DESC
    )
RETURN
    MAXX (
        TopBranch,
        'power bi jcars'[Branch]
    )
```

# The Visuals Included in My Dashboard

The dashboard was designed to provide a clear and interactive overview of vehicle sales performance, profitability, customer satisfaction, and operational trends. The visuals allow users to quickly identify key performance indicators, analyze trends over time, and compare performance across different business dimensions.

## 1. KPI Cards

The KPI cards provide a high-level summary of the company's overall performance, allowing management and other stakeholders to quickly assess key business metrics.

### Total Sales Revenue

Displays the total revenue generated from vehicle sales. This provides an overall measure of the company's sales performance and revenue generation.

### Total Cars Sold

Shows the total number of vehicles sold during the selected period. This metric provides insight into sales volume and overall demand.

### Number of Orders

Indicates the total number of customer orders processed. Comparing the number of orders with vehicles sold helps provide additional insight into order and sales activity.

### Gross Profit

Displays the total profit generated after accounting for the relevant costs associated with vehicle sales, including vehicle costs and logistics expenses. This helps management evaluate overall profitability.

### Average Customer Rating

Shows the average rating provided by customers, providing an indication of customer satisfaction and the quality of the overall customer experience.

---

## 2. Line Chart – Monthly Sales Performance

The line chart tracks **Total Sales Revenue, Total Cars Sold, and Gross Profit by month**.

This visualization enables users to:

* Identify monthly sales and revenue trends.
* Compare changes in revenue, sales volume, and profitability over time.
* Identify periods of high and low business performance.
* Detect potential seasonal patterns.
* Determine whether increases in vehicle sales are translating into higher revenue and profitability.
* Identify periods that may require further investigation.

The line chart provides management with a clear view of business performance over time and helps identify growth opportunities and potential performance issues.

---

## 3. Bar Chart – Total Sales Revenue by Car Make

The bar chart compares the total sales revenue generated by different vehicle manufacturers.

This visualization enables users to:

* Identify the highest and lowest revenue-generating car manufacturers.
* Compare the sales performance of different vehicle brands.
* Identify brands contributing the most to overall revenue.
* Support inventory planning and procurement decisions.
* Inform marketing strategies by identifying high-performing vehicle manufacturers.

Based on the dashboard analysis, **Toyota generated the highest total sales revenue**, making it the leading vehicle manufacturer in terms of revenue contribution.

---

## 4. Slicers – Interactive Filters

The dashboard includes interactive slicers that allow users to dynamically filter the data and analyze specific segments of the business.

### Month

Allows users to analyze performance for a specific month or selected period.

### Region

Enables users to compare sales and profitability across different geographical regions.

### Car Make

Allows users to focus on a specific vehicle manufacturer, such as Toyota or Nissan.

### Payment Status

Enables analysis of sales based on payment completion status, helping users evaluate payment performance.

### Vehicle Type

Allows users to filter performance by vehicle categories such as:

* SUV
* Sedan
* Pickup
* Hatchback

These slicers make the dashboard interactive and support **self-service data analysis**, allowing users to explore different business segments without modifying the underlying dataset.

---

# Why These Visuals Were Selected

The visuals were selected based on their ability to communicate important business information clearly and efficiently.

| Visual         | Purpose                                                                        |
| -------------- | ------------------------------------------------------------------------------ |
| **KPI Cards**  | Provide an immediate overview of key business performance indicators.          |
| **Line Chart** | Show trends and changes in revenue, sales volume, and profitability over time. |
| **Bar Chart**  | Enable easy comparison of revenue across vehicle manufacturers.                |
| **Slicers**    | Provide interactive filtering and support self-service analysis.               |

Together, these visuals create an interactive dashboard that enables stakeholders to **monitor business performance, identify trends, compare vehicle categories and manufacturers, evaluate profitability, and make data-driven decisions.**

# Key Business Insights

The dashboard analysis revealed several key insights into the company's sales performance, profitability, customer behavior, and marketing effectiveness:

* **Sales Volume:** The company sold a total of **258 vehicles**, indicating the overall sales volume captured in the dataset.

* **Revenue Performance:** Total sales revenue was approximately **KSh 1 billion**, highlighting the scale of revenue generated during the analyzed period.

* **Profitability:** The company generated approximately **KSh 334.93 million in gross profit**, resulting in a **24.83% gross profit margin**.

* **Vehicle Type Performance:** **SUVs** generated the highest sales revenue, making them the top-performing vehicle category by revenue.

* **Brand Performance:** **Toyota** was the highest revenue-generating car make, indicating strong sales performance and revenue contribution from the brand.

* **Payment Preferences:** **M-PESA** generated the highest revenue among the available payment methods, highlighting its importance within the company's payment ecosystem.

* **Customer Base:** The dataset contains **255 customers**, providing a basis for analyzing customer behavior and purchasing patterns.

* **Geographical Performance:** **Rift Valley** was the top-performing region, while **Kiambu County** recorded the highest sales revenue among counties.

* **Lead Source Performance:** **Instagram** generated the highest revenue among the available lead sources, suggesting that social media was an important contributor to customer acquisition and sales.

* **Order Fulfillment:** The majority of orders had a **Delivered** status, indicating that most recorded orders successfully progressed through the fulfillment process.

## Overall Business Takeaway

The analysis shows strong revenue generation and profitability, with **SUVs and Toyota vehicles** being major contributors to sales performance. **M-PESA** and **Instagram** emerged as important payment and customer acquisition channels, while **Rift Valley and Kiambu County** demonstrated strong geographical performance.

These insights can help management make more informed decisions around **inventory planning, marketing investment, payment channels, regional expansion, and sales strategy**.


# Recommendations

Based on the findings from the dashboard analysis, the following recommendations are proposed:

1. **Prioritize SUV Inventory and Marketing**
   Increase inventory and marketing efforts for SUVs, particularly high-performing Toyota models such as the **Harrier**, which recorded strong revenue performance. This can help the company better align inventory with customer demand.

2. **Strengthen Instagram Marketing**
   Consider increasing investment in **Instagram as a customer acquisition channel**, given that it generated the highest revenue among the identified lead sources. Performance should be monitored using metrics such as conversion rate, customer acquisition cost, and return on marketing investment.

3. **Expand High-Performing Regional Markets**
   Strengthen sales and marketing activities in **Rift Valley and Kiambu County**, which demonstrated strong sales performance. At the same time, investigate the factors contributing to weaker performance in other regions and develop targeted strategies to improve them.

4. **Strengthen Dealer Relationships**
   Develop stronger relationships with **dealers**, particularly given their significant contribution to revenue. Loyalty programs, volume-based incentives, exclusive offers, and targeted dealer support could help increase repeat business and long-term revenue.

5. **Maintain Strong Delivery Performance**
   Continue monitoring logistics and fulfillment performance to maintain the high proportion of successfully delivered orders. Regular monitoring of delivery times, cancellations, returns, and delayed orders can help identify operational issues early.

6. **Continue Supporting M-PESA Payments**
   Maintain **M-PESA** as a key payment option given its strong contribution to revenue, while ensuring that alternative payment methods remain reliable and accessible. Providing multiple dependable payment options can improve customer convenience and reduce potential payment-related barriers to completing purchases.

## Strategic Focus

Overall, the company should prioritize **high-performing vehicle categories, effective customer acquisition channels, strong regional markets, dealer relationships, reliable logistics, and convenient payment options**. Combining these strategies with continuous performance monitoring can support sustainable sales growth and improved profitability.


