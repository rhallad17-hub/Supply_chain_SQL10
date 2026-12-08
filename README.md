# Supply_chain_SQL10
### Business Problem
Supply-chain data contains important information about revenue, orders, product quantities, defects, and operational costs. Without summarizing this data, it can be difficult to understand how much revenue the business generates, where revenue comes from, and how shipping and manufacturing costs contribute to operations.

### Project Goal
I used SQL to analyze supply-chain data and answer key business questions about revenue, orders, sales quantities, product defects, and costs. I also wanted to compare revenue across product types and locations to understand how performance differs across these categories.

### How I Used SQL
I created and selected a database, loaded the CSV data into a table, and checked the imported records. I then used SQL queries to calculate key business measures and summarize the data.

- `SUM()` to calculate total revenue, quantity sold, shipping cost, and manufacturing cost.
- `COUNT()` to calculate the total number of orders.
- `AVG()` to calculate the average defect rate.
- `GROUP BY` to summarize revenue by product type and location.
- `ORDER BY` to rank product types and locations by revenue.

### Key Analysis
I calculated total revenue, total orders, total quantity sold, average defect rate, total shipping cost, and total manufacturing cost. I also compared revenue by product type and location, sorting the results to identify which categories and locations generated the highest revenue.

### Business Impact
This analysis provides a concise view of supply-chain performance, including sales activity, product quality, and major costs. The revenue breakdowns help identify stronger-performing product types and locations, while the cost and defect measures provide useful information for further operational review and decision-making.
