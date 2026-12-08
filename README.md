
-- BUSINESS DATA ANALYSIS USING SQL

-- 1. Create Database
CREATE DATABASE BusinessDB;
USE BusinessDB;

-- 2. Create Customers Table
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50),
    city VARCHAR(50)
);

-- 3. Create Products Table
CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50),
    price DECIMAL(10,2)
);

-- 4. Create Sales Table
CREATE TABLE Sales (
    sale_id INT PRIMARY KEY,
    customer_id INT,
    product_id INT,
    quantity INT,
    sale_date DATE,
    FOREIGN KEY (customer_id)
        REFERENCES Customers(customer_id),
    FOREIGN KEY (product_id)
        REFERENCES Products(product_id)
);

-- 5. Insert Customer Data
INSERT INTO Customers VALUES
(1, 'Arun', 'Chennai'),
(2, 'Bala', 'Coimbatore'),
(3, 'Charan', 'Madurai'),
(4, 'David', 'Chennai'),
(5, 'Ezhil', 'Salem');

-- 6. Insert Product Data
INSERT INTO Products VALUES
(101, 'Laptop', 50000),
(102, 'Mobile', 20000),
(103, 'Headphones', 2000),
(104, 'Keyboard', 1500);

-- 7. Insert Sales Data
INSERT INTO Sales VALUES
(1, 1, 101, 1, '2026-01-10'),
(2, 2, 102, 2, '2026-01-12'),
(3, 3, 103, 3, '2026-01-15'),
(4, 1, 104, 2, '2026-02-01'),
(5, 4, 101, 1, '2026-02-05'),
(6, 5, 102, 1, '2026-02-10'),
(7, 2, 103, 4, '2026-02-15'),
(8, 3, 104, 3, '2026-03-01');

-- 8. Display All Sales
SELECT * FROM Sales;

-- 9. Filter Sales Using WHERE
SELECT *
FROM Sales
WHERE quantity >= 2;

-- 10. Sort Sales Using ORDER BY
SELECT *
FROM Sales
ORDER BY sale_date DESC;

-- 11. Total Quantity Sold by Product
SELECT product_id,
       SUM(quantity) AS total_quantity
FROM Sales
GROUP BY product_id;

-- 12. Total Revenue by Product
SELECT p.product_name,
       SUM(s.quantity * p.price) AS total_revenue
FROM Sales s
JOIN Products p
ON s.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_revenue DESC;

-- 13. Customer Purchase Analysis
SELECT c.customer_name,
       SUM(s.quantity) AS total_items,
       SUM(s.quantity * p.price) AS total_spent
FROM Customers c
JOIN Sales s
ON c.customer_id = s.customer_id
JOIN Products p
ON s.product_id = p.product_id
GROUP BY c.customer_name
ORDER BY total_spent DESC;

-- 14. Monthly Sales Trend
SELECT MONTH(s.sale_date) AS sale_month,
       SUM(s.quantity * p.price) AS monthly_revenue
FROM Sales s
JOIN Products p
ON s.product_id = p.product_id
GROUP BY MONTH(s.sale_date)
ORDER BY sale_month;

-- 15. Overall Business Performance
SELECT
    COUNT(*) AS total_orders,
    SUM(s.quantity) AS total_items_sold,
    SUM(s.quantity * p.price) AS total_revenue,
    AVG(s.quantity * p.price) AS average_order_value
FROM Sales s
JOIN Products p
ON s.product_id = p.product_id;
