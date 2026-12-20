
# Aggregates and Operators – Retail Sales Analysis

## Project Overview

This project applies SQL to retail sales data to explore customer purchasing behaviour, transaction activity and revenue performance. Using a range of SQL functions and operators, the analysis examines how sales are distributed across product categories, how customer segments differ in their purchasing activity and how transaction values contribute to overall revenue.

The project demonstrates how SQL can be used to organise, summarise and analyse transactional data to uncover information that supports business decision-making.

## Project Objectives

- Analyse retail sales transactions across different product categories.
- Calculate revenue, transaction counts and average transaction values.
- Examine purchasing activity across customer demographics.
- Group and compare sales data to identify differences in performance.
- Apply advanced SQL techniques to evaluate transaction rankings and revenue contribution.

## SQL Concepts Covered

| SQL Concept | Application |
|---|---|
| Aggregate Functions | Calculate total revenue, transaction counts, average values and minimum and maximum transaction amounts. |
| SQL Operators | Filter records using comparison, logical and range conditions. |
| GROUP BY | Summarise sales data across product categories and customer segments. |
| HAVING | Filter grouped results based on aggregate conditions. |
| ORDER BY | Rank and organise results according to sales performance. |
| CASE Statements | Categorise customers and transactions into meaningful groups. |
| Date Functions | Analyse transaction activity across different time periods. |
| Window Functions | Calculate rankings, running totals and revenue contributions without losing individual transaction detail. |

## Analysis Areas

### 1. Sales and Revenue Analysis
Examines total revenue, transaction volumes and average spending to understand overall sales performance.

### 2. Product Category Performance
Compares revenue generated across product categories to examine how different categories contribute to retail sales.

### 3. Customer Segmentation
Uses customer demographics, including gender and age groups, to explore differences in purchasing activity.

### 4. Transaction Analysis
Examines transaction values, spending categories and high-value purchases to understand customer spending patterns.

### 5. Time-Based Analysis
Uses date functions to organise transaction activity by month and quarter, supporting comparisons across reporting periods.

### 6. Advanced SQL Analysis
Applies window functions to rank transactions, calculate running revenue totals and evaluate the percentage contribution of different product categories.

## Methodology: How the Project Was Completed

The project was completed using a structured approach consisting of five main stages.

#### Stage 1 – Data Retrieval and Filtering

I started by retrieving records from the sales dataset using SELECT and FROM. I applied WHERE conditions to filter transactions by product category, gender, quantity and price. DISTINCT was used to identify unique product categories, while ORDER BY and LIMIT helped retrieve and sort selected transactions.

#### Stage 2 – Aggregate Functions

I applied COUNT, SUM, AVG, MIN and MAX to calculate transaction volumes, total revenue, average customer age, average transaction spending and transaction value ranges.

#### Stage 3 – Grouping and Aggregation

I used GROUP BY to summarise transaction information across product categories and gender. HAVING was applied to identify product categories with revenue exceeding a specified threshold. Date functions were also used to examine transaction counts by calendar month.

#### Stage 4 – Conditional Logic and Date Analysis

CASE statements were introduced to classify customers into age groups and transactions into spending categories. I also used date functions to examine quarterly revenue and compare average transaction spending between different customer age segments.

#### Stage 5 – Window Functions and Advanced Analysis

I applied RANK and ROW_NUMBER to identify high-value transactions within product categories and across genders. Windowed AVG was used to compare individual transactions against category averages, while SUM with an OVER clause calculated running revenue totals. Finally, I calculated the percentage contribution of each product category to total revenue.

## Tools and Technologies

- Databricks SQL: Used as the working environment to access the retail sales table, write SQL queries and perform data analysis.
- SQL: Used to retrieve, filter, group, aggregate, classify and analyse transaction-level information.
- GitHub: Used to store, organise and present the SQL project


## Project Summary and Conclusion

This project involved completing 25 SQL exercises using a retail sales dataset in Databricks. The exercises progressed from basic data retrieval and filtering to aggregate calculations, grouped analysis, conditional logic, date-based analysis and advanced window functions.

Through the project, I practised using SQL to examine revenue performance, customer segments, transaction values, product categories and sales activity over time.

The work strengthened my understanding of how aggregate functions and SQL operators can be combined to answer analytical questions and summarise business data.

Overall, the project demonstrates practical SQL querying and analytical skills, with an emphasis on transforming transaction-level data into structured information that can support retail business analysis.
This project demonstrates how SQL can be applied to retail sales data to examine revenue performance, customer purchasing behaviour and transaction patterns. By combining aggregate functions, operators, conditional statements and window functions, the analysis develops a broader understanding of how transactional data can be transformed into meaningful business information.

The exercises also strengthen practical SQL skills, particularly in summarising data, comparing results across categories and applying analytical techniques to business-related questions.
