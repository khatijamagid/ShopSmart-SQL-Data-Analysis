CREATE DATABASE IF NOT EXISTS shopsmart_db;
USE shopsmart_db;

-- 1. Customers Table
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(50),
    total_spent DECIMAL(10,2),
    days_since_last_purchase INT
);

-- 2. Orders Table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_amount DECIMAL(10,2),
    shipping_days INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- 3. Products Table
CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(50),
    units_in_stock INT
);

-- Populate Customers
INSERT INTO customers (customer_name, total_spent, days_since_last_purchase) VALUES
('Aaliyah Khan', 650.00, 15),
('Liam Smith', 250.00, 45),
('Sipho Dlamini', 80.00, 120);

-- Populate Orders
INSERT INTO orders (order_id, customer_id, order_amount, shipping_days) VALUES
(101, 1, 1200.00, 1),
(102, 2, 450.00, 3),
(103, 3, 150.00, 5);

-- Populate Products
INSERT INTO products (product_name, units_in_stock) VALUES
('Wireless Mouse', 0),
('Mechanical Keyboard', 7),
('USB-C Hub', 25);



​
​