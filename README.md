# ShopSmart Database Project

This repository contains the database setup and initial seed data for the **ShopSmart** system.

```sql
-- GitHub SQL Setup Script: ShopSmart Database
-- Engine Target: MySQL

CREATE DATABASE IF NOT EXISTS `shopsmart_db`;
USE `shopsmart_db`;

-- Drop existing tables to allow safe re-running
DROP TABLE IF EXISTS `orders`;
DROP TABLE IF EXISTS `customers`;
DROP TABLE IF EXISTS `products`;

-- 1. Customers Table
CREATE TABLE `customers` (
    `customer_id` INT AUTO_INCREMENT PRIMARY KEY,
    `customer_name` VARCHAR(50) NOT NULL,
    `total_spent` DECIMAL(10, 2) DEFAULT 0.00,
    `days_since_last_purchase` INT DEFAULT 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 2. Orders Table
CREATE TABLE `orders` (
    `order_id` INT PRIMARY KEY,
    `customer_id` INT NOT NULL,
    `order_amount` DECIMAL(10, 2) NOT NULL,
    `shipping_days` INT DEFAULT 0,
    CONSTRAINT `fk_orders_customers` 
        FOREIGN KEY (`customer_id`) 
        REFERENCES `customers` (`customer_id`) 
        ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 3. Products Table
CREATE TABLE `products` (
    `product_id` INT AUTO_INCREMENT PRIMARY KEY,
    `product_name` VARCHAR(50) NOT NULL,
    `units_in_stock` INT DEFAULT 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Populate Customers
INSERT INTO `customers` (`customer_name`, `total_spent`, `days_since_last_purchase`) VALUES 
    ('Aaliyah Khan', 650.00, 15),
    ('Liam Smith', 250.00, 45),
    ('Sipho Dlamini', 80.00, 120);

-- Populate Orders
INSERT INTO `orders` (`order_id`, `customer_id`, `order_amount`, `shipping_days`) VALUES 
    (101, 1, 1200.00, 1),
    (102, 2, 450.00, 3),
    (103, 3, 150.00, 5);

-- Populate Products
INSERT INTO `products` (`product_name`, `units_in_stock`) VALUES 
    ('Wireless Mouse', 0),
    ('Mechanical Keyboard', 7),
    ('USB-C Hub', 25);


Below is a structured project containing questions based on the **ShopSmart** database. These cover everything from basic checks to business analytics and database maintenance.

# ShopSmart Database Practice & Portfolio Questions

## Level 1: Basic Retrieval & Data Filtering
*Goal: Get comfortable querying single tables and using standard WHERE and ORDER BY clauses.*

 1. **Active Stock Check:** Write a query to list all products that currently have **more than 0 units** in stock.

 2. **High Spenders:** Find all customers who have spent a **total of $200.00 or more**.

 3. **Recent Buyers:** Retrieve all customers who made a purchase within the **last 30 days** (days_since_last_purchase). Sort the results from most recent to least recent.

 4. **Fast Shipping:** List all orders that were shipped in **3 days or less**.
## Level 2: Aggregations & Summary Stats
*Goal: Practice using aggregate functions like SUM(), AVG(), COUNT(), and GROUP BY.*
 5. **Revenue Breakdown:** Write a query to calculate the **total revenue** generated across all orders in the orders table.
 6. **Average Order Value:** What is the **average amount spent per order**?
 7. **Customer Spending Summary:** Calculate the **total amount spent on orders** grouped by each customer_id.
 8. **Inventory Warning:** Write a query to count how many total products in the catalog are currently **out of stock**.
## Level 3: Joins & Relational Analysis
*Goal: Practice connecting customers and orders using INNER JOIN and LEFT JOIN.*
 9. **Order Details with Names:** Write a query that displays order_id, order_amount, and the matching customer_name for every order.
 10. **Customer Purchase Count:** Display each customer's name alongside the **total number of orders** they have placed (even if they have 0 orders).
 11. **Big Ticket Orders:** Identify any customer who placed an individual order **greater than $500.00**. Return their customer_name, order_id, and order_amount.
## 🚀 Level 4: Business Logic & Data Manipulation
*Goal: Practice modifying data and writing real-world business queries.*
 12. **Restock Update:** The store received a new shipment! Write an UPDATE statement to add **15 units** to the Wireless Mouse inventory.
 13. **Customer Segmentation (CASE Statement):** Write a query that categorizes customers into tiers based on their total_spent:
   * 'VIP' if total_spent \ge 500
   * 'Regular' if total_spent between 100 and 499.99
   * 'Inactive / Low Spender' if total_spent < 100
 14. **Churn Risk Detection:** Write a query to find customers who haven't bought anything in **over 60 days** BUT have a lifetime total_spent over **$100.00**. (These are high-value customers at risk of leaving!)

Answers: 

### 1. Active Stock Check
**Question:** Write a query to list all products that currently have more than 0 units in stock.

```sql
SELECT * 
FROM products
WHERE units_in_stock > 0;
```
**Query Output:**

| product_id | product_name | units_in_stock |
| :--- | :--- | :--- |
| 2 | Mechanical Keyboard | 7 |
| 3 | USB-C Hub | 25 |

### 3. Recent Buyers
**Question:** Retrieve all customers who made a purchase within the last 30 days (`days_since_last_purchase`). Sort the results from most recent to least recent.
```sql
SELECT customer_name, days_since_last_purchase
FROM customers
WHERE days_since_last_purchase <= 30
ORDER BY days_since_last_purchase ASC;
```
**Query Output:**

| customer_name | days_since_last_purchase |
| :--- | :--- |
| Aaliyah Khan | 15 |


### 4. Fast Shipping
**Question:** List all orders that were shipped in 3 days or less.
```sql
SELECT order_id, customer_id, order_amount, shipping_days
FROM orders
WHERE shipping_days <= 3;
```
**Query Output:**

| order_id | customer_id | order_amount | shipping_days |
| :--- | :--- | :--- | :--- |
| 101 | 1 | 1200.00 | 1 |
| 102 | 2 | 450.00 | 3 |
### 2. High Spenders
**Question:** Find all customers who have spent a total of $200.00 or more.
```sql
SELECT customer_name, total_spent
FROM customers
WHERE total_spent >= 200.00;
```
**Query Output:**

| customer_name | total_spent |
| :--- | :--- |
| Aaliyah Khan | 650.00 |
| Liam Smith | 250.00 |




