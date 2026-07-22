# ShopSmart E-Commerce SQL Data Analysis Project

## 📌 Project Overview
ShopSmart is an e-commerce platform seeking data-driven insights to optimize customer segmentation, order fulfillment priority, and inventory restocking alerts. 

This project uses **MySQL** to transform raw transactional data into actionable business categories using conditional logic (`CASE WHEN`).

---

## 🛠️ Database Schema & Sample Data

```sql
CREATE DATABASE shopsmart_db;
USE shopsmart_db;

-- Customers Table
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(50),
    total_spent DECIMAL(10,2)
);

-- Orders Table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    shipping_days INT
);

-- Products Table
CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(50),
    units_in_stock INT
);

