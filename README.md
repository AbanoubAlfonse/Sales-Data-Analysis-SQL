# Regional Sales Analysis (SQL)
 
A set of SQL queries that analyze a sales dataset stored in a `region` table inside a `regions` database. The queries turn raw transactions into the KPIs a business owner actually uses: sales by region, channel and category, pricing, discounts, product mix, and sales trends over time.
 
## Dataset
 
Database: `regions` &nbsp;|&nbsp; Table: `region`
 
Columns used in the analysis:
 
| Column | Description |
|--------|-------------|
| `Region` | Sales region |
| `Channel` | Sales channel |
| `Category` | Product category |
| `Product` | Product name |
| `Segment` | Customer segment |
| `Sales` | Sales amount |
| `Price` | Unit price |
| `Quantity` | Units sold |
| `Discount` | Discount applied |
| `Year`, `Quarter` | Time period of the sale |
 
## Business questions answered
 
| # | Analysis | Grouped by | Key SQL |
|---|----------|-----------|---------|
| 1 | Total sales | Region | `SUM(sales)` |
| 2 | Number of transactions | Channel | `COUNT(*)` |
| 3 | Average price | Category | `AVG(price)` |
| 4 | Total quantity sold | Segment | `SUM(quantity)` |
| 5 | Maximum single sale | Region | `MAX(sales)` |
| 6 | Sales by channel and category | Channel, Category | `SUM(sales)` |
| 7 | Number of distinct products | Category | `COUNT(DISTINCT product)` |
| 8 | Average discount | Region | `AVG(discount)` |
| 9 | Sales trend | Year, Quarter | `SUM(sales)` |
| 10 | Quantity sold per product (Accessories only) | Product | `SUM(quantity)` + `WHERE` |
| 11 | Sales by category and region, ranked high to low | Category, Region | `SUM(sales)` + `ORDER BY` |
 
## SQL concepts used
- Aggregate functions: `SUM`, `AVG`, `COUNT`, `MAX`, `ROUND`
- `GROUP BY` on one or multiple columns
- `COUNT(DISTINCT ...)`
- Filtering with `WHERE`
- Sorting with `ORDER BY`
 
## The queries
 
```sql
create database regions
use regions
 
-- 1- Total Sales
select region, round(sum(sales),2) Total_Sales
from region
group by region
 
-- 2- Number of Transactions
select channel, count(*) num_of_transactions
from region
group by channel
 
-- 3- Average Price
select category, round(avg(price),2) Average_Price
from region
group by category
 
-- 4- Total Quantity
select segment, sum(quantity) total_quantity
from region
group by segment
 
-- 5- Maximum Sales
select region, round(max(sales),2) max_sales
from region
group by region
 
-- 6- Sales by channel and category
select channel, category, round(sum(sales),2) total_sales
from region
group by channel, category
 
-- 7- Number of products by category
select count(distinct product) num_of_products, category
from region
group by category
 
-- 8- Average Discount
select region, round(avg(discount),2) Average_Discount
from region
group by region
 
-- 9- Sales per year and quarter
select year, quarter, round(sum(sales),2) sales_year
from region
group by year, quarter
 
-- 10- Product quantity in accessories
select product, sum(quantity) total_quantity
from region
where category = 'accessories'
group by product
 
-- 11- Sales by region and category (highest first)
select category, region, round(sum(sales),2) total_sales
from region
group by region, category
order by 3 desc
```
 
## How to run
1. Import your sales data into a table named `region` in a database called `regions`.
2. Run the script above in your SQL client, one query at a time.
 
## Author
**Abanoub Alfonse** – Data Analyst
- LinkedIn: https://www.linkedin.com/in/abanoub-alfonse-765a451b7/
- GitHub: https://github.com/AbanoubAlfonse
- Email: abanoubalfonse@gmail.com
 
