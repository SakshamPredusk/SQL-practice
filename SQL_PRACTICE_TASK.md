# SQL Practice Task: Assignment

## Objective

Practice writing SQL queries in pgweb using a small company store database. By the end of this assignment, you should be comfortable with reading table data, filtering rows, sorting, using aggregate functions, and joining related tables.

Focus on writing clear queries first. Speed is not important.

## Setup


1. Start PostgreSQL and pgweb:

   ```powershell
   docker compose up -d
   ```

1. Open pgweb in your browser:

   ```text
   http://localhost:8081
   ```

3. pgweb should connect automatically. If it asks for details, use:

   ```text
   Host: postgres
   Port: 5432
   Database: sql_practice
   User: admin
   Password: admin123
   SSL Mode: disable
   ```

4. To stop the containers after practice:

   ```powershell
   docker compose down
   ```

5. To reset the database and reload the seed data from the beginning:

   ```powershell
   docker compose down -v
   docker compose up -d
   ```

## Database Story

The database represents a small office store. Customers place orders. Employees handle orders. Each order can contain one or more products.

## Tables

| Table | Purpose |
| --- | --- |
| `departments` | Company departments such as Sales and Support |
| `employees` | Employees who work in departments and handle orders |
| `customers` | Customers who buy products |
| `products` | Products available in the store |
| `orders` | Customer orders handled by employees |
| `order_items` | Products and quantities inside each order |

## Basic SQL Rules

- Write one query at a time.
- End every query with a semicolon.
- Use lowercase or uppercase SQL keywords as you prefer, but stay consistent.
- First understand the table columns, then write the query.
- Do not copy answers from the internet. Try, run, read the error, then fix.

## Warm-Up: Understand The Data

Run these first:

```sql
SELECT * FROM customers;
SELECT * FROM products;
SELECT * FROM orders;
```

Then inspect the table structure in pgweb from the left sidebar.

## Task 1: Simple SELECT Queries

Write SQL queries for the following:

1. Show all rows from the `customers` table.
2. Show only `product_name`, `category`, and `price` from the `products` table.
3. Show all employee names and job titles.
4. Show all order IDs with their order date and status.
5. Show all department names.

Expected learning: selecting all columns with `*` and selecting specific columns.

## Task 2: Filtering With WHERE

Write SQL queries for the following:

1. Find customers from `Delhi`.
2. Find products where the price is greater than `700`.
3. Find employees whose salary is greater than or equal to `60000`.
4. Find orders with status `Pending`.
5. Find products in the `Stationery` category.
6. Find inactive employees.

Expected learning: `WHERE`, comparison operators, text filters, and boolean filters.

## Task 3: Sorting Results

Write SQL queries for the following:

1. Show all products sorted by price from low to high.
2. Show all products sorted by price from high to low.
3. Show all employees sorted by joining date, newest first.
4. Show all customers sorted alphabetically by city, then by full name.
5. Show the five cheapest products.

Expected learning: `ORDER BY`, `ASC`, `DESC`, and `LIMIT`.

## Task 4: Counting And Basic Aggregates

Write SQL queries for the following:

1. Count the total number of customers.
2. Count the total number of products.
3. Find the highest product price.
4. Find the lowest product price.
5. Find the average employee salary.
6. Find the total stock quantity across all products.

Expected learning: `COUNT`, `MAX`, `MIN`, `AVG`, and `SUM`.

## Task 5: Grouping Data

Write SQL queries for the following:

1. Count how many customers are from each city.
2. Count how many products are in each category.
3. Find the average salary in each department ID.
4. Count how many orders exist for each status.
5. Find total stock quantity for each product category.

Expected learning: `GROUP BY` and aggregate functions.

## Task 6: First JOIN Practice

Write SQL queries for the following:

1. Show each employee name with their department name.
2. Show each order ID with the customer name who placed it.
3. Show each order ID with the employee name who handled it.
4. Show each order item with product name, quantity, and unit price.
5. Show customer name, order ID, order date, and order status.

Expected learning: joining related tables using foreign keys.

## Task 7: Useful Business Queries

Write SQL queries for the following:

1. Show each order item with calculated line total:

   ```text
   quantity * unit_price
   ```

2. Show total amount for each order.
3. Show total amount spent by each customer.
4. Show total sales handled by each employee.
5. Show the product names that have been ordered at least once.
6. Show the top three products by quantity sold.

Expected learning: joins, calculations, aliases, grouping, and sorting grouped results.

## Task 8: Date-Based Queries

Write SQL queries for the following:

1. Find all customers who signed up in March 2024.
2. Find all orders placed in May 2024.
3. Find all employees who joined before `2023-01-01`.
4. Show orders sorted from newest to oldest.
5. Count how many orders were placed in May 2024 and June 2024 separately.

Expected learning: date comparisons and grouping by month.

## Task 9: Small Challenge Queries

Try these after completing the earlier tasks:

1. Find products that have never been ordered.
2. Find customers who have placed more than one order.
3. Find orders whose total amount is greater than `1500`.
4. Find the department name and employee name for employees who handled at least one order.
5. Find the city with the highest number of customers.

Expected learning: `LEFT JOIN`, `HAVING`, and multi-table joins.

## Submission Format

Create a text or markdown file named:

```text
intern_sql_answers.md
```

For each question, paste:

1. The question number.
2. Your SQL query.
3. A short note describing what the query does.

Example:

    ## Task 2.1

    ```sql
    SELECT *
    FROM customers
    WHERE city = 'Delhi';
    ```

    This query shows only customers whose city is Delhi.

## Evaluation Checklist

The assignment is complete when:

- The Docker containers start successfully.
- pgweb opens at `http://localhost:8081`.
- Every query runs without SQL errors.
- The answer file contains all required queries.
- You can explain at least five queries in your own words.