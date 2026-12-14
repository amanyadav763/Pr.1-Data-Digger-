# Pr.1-Data-Digger-

🛒 Data Digger – E-Commerce Store (MySQL)

📌 Project Overview

Data Digger is a MySQL-based E-Commerce Store Database Management project. It is designed to manage customer information, orders, product details, and order transactions using SQL queries.

This project demonstrates practical SQL skills, including database creation, table relationships, data manipulation, filtering, aggregation, joins, subqueries, and deletion operations.

🎯 Project Objectives

- Create and manage an E-Commerce database.
- Store and retrieve customer information.
- Manage customer orders and order details.
- Maintain product prices and stock quantities.
- Analyze sales and revenue.
- Identify top-selling products.
- Perform database operations using SQL.

🗄️ Database Structure

Database Name: "DataDigger"

The project contains four main tables:

Table Name| Description
Customers| Stores customer details
Orders| Stores customer order information
Products| Stores product names, prices, and stock
OrderDetails| Stores product-wise order information

🔗 Table Relationships

- Customers → Orders: One-to-Many
- Orders → OrderDetails: One-to-Many
- Products → OrderDetails: One-to-Many

Primary Keys and Foreign Keys are used to maintain relationships and data integrity.

🛠️ Technologies Used

- MySQL
- SQL
- MySQL Workbench (for executing queries)

📊 SQL Concepts Covered

1. CREATE DATABASE
2. CREATE TABLE
3. INSERT INTO
4. SELECT
5. UPDATE
6. DELETE
7. WHERE and LIKE
8. ORDER BY
9. BETWEEN
10. Aggregate Functions:
    - SUM()
    - MAX()
    - MIN()
    - AVG()
    - COUNT()
11. JOINS
12. GROUP BY
13. ORDER BY
14. LIMIT
15. Subqueries
16. UNION
17. Foreign Keys
18. ON DELETE CASCADE
19. Date Functions (CURDATE and INTERVAL)

📈 Key Analysis Performed

- Retrieved all customer records.
- Filtered customers whose names start with Alice.
- Retrieved orders for a specific customer.
- Identified orders placed in the last 30 days.
- Calculated highest, lowest, and average order amounts.
- Retrieved products sorted by price.
- Identified the most expensive and cheapest products.
- Calculated total revenue.
- Identified the top 3 most ordered products.
- Counted how many times a specific product was sold.
- Performed customer, order, and product deletion operations.

🚀 How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Copy the project SQL script.
5. Execute the complete script.
6. Run SELECT queries to verify the results.

📂 Project File Structure

Data-Digger/
│
├── README.md
└── DataDigger.sql

💡 Learning Outcomes

Through this project, I gained practical experience in:

- Database design and management.
- Writing and executing SQL queries.
- Understanding primary and foreign keys.
- Managing relational databases.
- Performing data analysis using SQL.
- Generating useful business insights from e-commerce data.

👨‍💻 Author

Aman Yadav

Aspiring Data Analyst | SQL | Excel | Python

---