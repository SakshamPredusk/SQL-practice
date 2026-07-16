#Task 1
##Task1.1
SELECT * FROM customers;
This query displays all the rows from the customers table.

##Task1.2
SELECT product_name, category, price FROM products;
This query displays product_name, category and price from the products table.

##Task1.3
SELECT full_name, job_title FROM employees;
This query displays employee names and job titles.

##Task1.4
SELECT order_id, order_date, status FROM orders;
This query displays order_id, order_date and status.


#Task2
##Task2.1
SELECT *
FROM customers
WHERE city = 'Delhi';
This query selects customers from Delhi.

##Task2.2
SELECT *
FROM products
WHERE price > 700;
This query selects products who have a price greater than 700.

##Task2.3
SELECT *
FROM employees
WHERE salary >= 60000;
This query selects employees who have a salary greater than or equal to 60000.

##Task2.4
SELECT * 
FROM orders
WHERE status = 'Pending';
This query selects orders which are pending.

##Task2.5
SELECT * 
FROM products
WHERE category = 'Stationery';
This query returns products which are under the stationery category.

##Task2.6
SELECT * 
FROM employees
WHERE is_active = FALSE;
This query returns inactive employees.

#Task3
##Task3.1
SELECT product_name, price 
FROM products
ORDER by price ASC;
This query sorts products where prices ascend.

##Task3.2
SELECT product_name, price 
FROM products
ORDER by price DESC;
This query sorts products where prices descend.

##Task3.3
SELECT full_name, joining_date 
FROM employees
ORDER BY joining_date DESC;
This query sorts joining dates by newest first.

##Task3.4
SELECT full_name, city 
FROM customers
ORDER BY city ASC, full_name ASC;
This query sorts customers alphabetically by city and then by full name.

##Task3.5
SELECT product_name, price 
FROM products
ORDER BY price ASC
LIMIT 5;
This query displays the five cheapest products.

#Task4
##Task4.1
SELECT COUNT(*) AS total_customers
FROM customers;
This query counts the total number of customers.

##Task4.2
SELECT COUNT(*) AS total_products
FROM products;
This query counts the total number of products.

##Task4.3
SELECT MAX(price) AS highest_price
FROM products
This query returns the highest product price.

##Task4.4
SELECT MIN(price) AS lowest_price
FROM products
This query returns the lowest product price.

##Task4.5
SELECT AVG(salary) as average_salary
FROM employees;
This query returns the average employee salary.

##Task4.6
SELECT SUM(stock_quantity) as total_quantity
FROM products;
This query returns the total stock quantity.

#Task5
##Task5.1
SELECT city, COUNT(*) AS customer_count
FROM customers
GROUP BY city
ORDER BY customer_count DESC;
This query 



