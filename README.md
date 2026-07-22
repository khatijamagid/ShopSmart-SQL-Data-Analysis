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

###Business questions and their logic rules: 

### Task 1: Customer Loyalty Segmentation
**Business Requirement:** Categorize customers into loyalty tiers based on lifetime spend to target marketing campaigns.
 * **Logic:**
   * If total_spent >= 500 \rightarrow 'Platinum'
   * If total_spent >= 200 \rightarrow 'Gold'
   * Otherwise \rightarrow 'Bronze'
### Task 2: Order Fulfillment Urgency
**Business Requirement:** Flag orders based on delivery duration to identify fulfillment bottlenecks.
 * **Logic:**
   * If shipping_days = 1 \rightarrow 'Same-Day Priority'
   * If shipping_days <= 3 \rightarrow 'Standard Shipping'
   * Otherwise \rightarrow 'Delayed Review'
### Task 3: Inventory Clearance & Restock Alerts
**Business Requirement:** Categorize products by stock level to prevent stockouts and guide warehouse replenishment.
 * **Logic:**
   * If units_in_stock = 0 \rightarrow 'Reorder Immediately'
   * If units_in_stock <= 10 \rightarrow 'Low Stock Warning'
   * Otherwise \rightarrow 'Sufficient Inventory'
### Task 4: High-Value Order Flagging
**Business Requirement:** Identify large transactions that require fraud security verification or VIP customer support handling.
 * **Logic:**
   * If order_amount >= 1000 \rightarrow 'High-Value VIP'
   * If order_amount >= 300 \rightarrow 'Standard Order'
   * Otherwise \rightarrow 'Low-Value Transaction'
### Task 5: Customer Activity Status
**Business Requirement:** Track user engagement based on days elapsed since their last purchase to target retention emails.
 * **Logic:**
   * If days_since_last_purchase <= 30 \rightarrow 'Active'
   * If days_since_last_purchase <= 90 \rightarrow 'At Risk'
   * Otherwise \rightarrow 'Inactive'

