# E-Commerce Performance Analysis

An end-to-end data analytics project involving data cleaning, transformation, and interactive dashboard development using Power Query and Power BI.

---

## Project Overview

This project analyses 7,000 rows of e-commerce transactions data from a retail company operating across three markets — GB, NG, and US. The raw dataset contained significant quality issues that required extensive cleaning before analysis could begin.

The goal was to clean and preprocess the data, combine two separate datasets into one unified table, and build an interactive two-page dashboard that tells a clear story about sales performance and operational efficiency.

---
## Dashboard Preview

### Page 1 — Sales Performance
![Sales Performance Dashboard](dashboard-page1.png)

### Page 2 — Operations and Customer Experience
![Operations Dashboard](dashboard-page2.png)
## Tools Used

- **Power Query** — data cleaning and transformation
- **Power BI** — data modelling, DAX measures, and dashboard development
- **Microsoft Excel** — source data format

---

## Data Quality Issues Addressed

The raw dataset contained the following issues across both Part 1 and Part 2:

- Duplicate and blank rows
- Inconsistent date formats including Excel serial numbers (e.g. `44619`, `11 Aug 2023`, `14/02/2024`, `2023-01-20`)
- Mixed currency formats in a single column (₦, $, £) requiring conversion to USD
- Spelling errors and abbreviations in categorical columns (e.g. `cahs`, `crdit`, `completted`, `R`)
- Text values inside numeric columns (e.g. `two`, `quantity` inside the Quantity column)
- Non-printable characters, emojis, and junk text in the Notes column
- Inconsistent capitalisation across text columns
- Repeated header rows embedded in the data
- Null and error values across multiple columns

---

## Data Cleaning Steps (Power Query)

**Text Columns**
- Trimmed leading, trailing, and double spaces
- Removed non-printable characters and emojis using `Text.Select`
- Applied Proper Case to CustomerName, Product, City, State, Country
- Replaced spelling errors and abbreviations in PaymentType and OrderStatus

**Currency Standardisation**
- Created a `Currency` column to tag each row with its original currency before removing symbols
- Verified currency assignment against the Country column (NG = ₦, GB = £, US = $)
- Converted all values to USD using rates of ₦1,500 = $1 and £1 = $1.27
- Documented conversion rates for transparency

**Date Standardisation**
- Detected Excel serial numbers using character length and numeric check
- Converted serial numbers to dates using `Date.AddDays(#date(1899, 12, 30), Number.From(val))`
- Converted all other date formats automatically using `Date.From()`

**Quantity Column**
- Stripped text values from numeric column using `Text.From` conversion
- Mapped written numbers to integers (e.g. `two` → `2`)
- Replaced unresolvable text with null

**Numeric Columns**
- Set correct data types for UnitPrice, Discount, Total, FeedbackScore, Latitude, Longitude
- Replaced errors and nulls with appropriate values (0 or null depending on context)
- Rounded calculated columns to 2 decimal places

**Calculated Columns**
- `TotalSales` = Quantity × UnitPrice (or existing Total where valid)
- `Profit` = TotalSales × 0.25 (25% margin)

**Data Combination**
- Appended Part 1 and Part 2 into a single unified table named `AllTransactions`

---

## Data Modelling

- Created a `DateTable` using `CALENDAR()` based on the min and max OrderDate
- Added Year, MonthNumber, MonthName, and Quarter columns to the DateTable
- Sorted MonthName by MonthNumber to ensure correct chronological ordering
- Created a one-to-many relationship between `DateTable[Date]` and `AllTransactions[OrderDate]`

---

## DAX Measures

```dax
Total Sales Revenue = SUM(AllTransactions[TotalSales])

Total Profit = SUM(AllTransactions[Profit])

Total Orders = COUNT(AllTransactions[OrderID])

Total Unique Customers = DISTINCTCOUNT(AllTransactions[CustomerName])

Avg Order Value = DIVIDE(SUM(AllTransactions[TotalSales]), DISTINCTCOUNT(AllTransactions[OrderID]))

Avg Feedback Score = AVERAGEX(
    FILTER(AllTransactions, AllTransactions[FeedbackScore] <> BLANK()),
    AllTransactions[FeedbackScore]
)

Total Returns = CALCULATE(
    COUNT(AllTransactions[OrderID]),
    AllTransactions[OrderStatus] = "Returned"
)

Completion Rate = 
VAR completed = CALCULATE(
    COUNT(AllTransactions[OrderID]),
    AllTransactions[OrderStatus] IN {"Delivered", "Shipped"}
)
VAR total = COUNT(AllTransactions[OrderID])
RETURN FORMAT(DIVIDE(completed, total) * 100, "0.00") & "%"

Avg Delivery Days = AVERAGEX(
    FILTER(AllTransactions, AllTransactions[DeliveryDate] <> BLANK()),
    DATEDIFF(AllTransactions[OrderDate], AllTransactions[DeliveryDate], DAY)
)

Total Quantity Sold = SUM(AllTransactions[Quantity])
```

---

## Dashboard

The dashboard is split across two pages with a navigation panel for easy movement between pages.

**Page 1 — Sales Performance**

KPI Cards: Total Sales Revenue, Total Profit, Total Orders, Unique Customers, Avg Order Value, Avg Feedback Score

Visuals:
- Sales by Payment Type (horizontal bar chart)
- Monthly Sales Trend (line chart)
- Sales by Country (horizontal bar chart)

Slicers: Date Range, Country

**Page 2 — Operations and Customer Experience**

KPI Cards: Total Returns, Completion Rate, Avg Delivery Days, Total Quantity Sold

Visuals:
- Sales vs Profit by Product (clustered bar chart)
- Sales and Profit by Order Status (matrix table with conditional formatting)
- Order Status Breakdown (horizontal bar chart)

Slicers: Date Range, Country

---

## Key Insights

- The business generated **$16M in total sales** and **$4M in profit** across 979 orders from 309 unique customers
- **GB leads all three markets** at $6.2M, followed by NG at $5.1M and US at $4.7M
- **Sales peaked in July and August** before declining sharply through the rest of the year — a pattern worth investigating for seasonality or operational causes
- **Credit Card is the dominant payment method** at $3.8M, followed by Mobile Money at $2.2M
- **Average delivery time is 18.28 days** — significantly above the industry standard of 3 to 7 days
- **2,163 orders were returned**, with returned orders accounting for $5.4M in sales value — the highest of any order status
- Only **29.73% of orders are Delivered or Shipped**, indicating a significant fulfilment gap
- **Fashion and Sports** are the top performing product categories by both sales and profit
- Average feedback score of **3 out of 5** suggests room for improvement in customer satisfaction

---

## Notes

Currency conversion rates used: ₦1,500 = $1 and £1 = $1.27. These were applied at the time of analysis. The original currency for each transaction is preserved in the `Currency` column for reference.

---

*Project completed as part of a public Power BI walkthrough exercise.*
