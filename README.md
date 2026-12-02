# 🛒 Database Design for an E-commerce Store

![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-336791)
![Project](https://img.shields.io/badge/Project-Capstone-blueviolet)

A **MySQL-based relational database design and SQL analytics project** that models the core data of an e-commerce store. It brings together customers, products, orders, order items, and payments, then uses SQL queries to explore sales performance, customer spending, best-selling products, and cancellations.

> **Scope:** This repository contains SQL scripts for database creation, sample data, and analysis. It does not include a storefront, backend API, or user interface.

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Tech Stack](#-tech-stack)
- [Database Schema](#-database-schema)
- [Entity Relationships](#-entity-relationships)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [SQL Analysis](#-sql-analysis)
- [Sample Data](#-sample-data)
- [SQL Skills Demonstrated](#-sql-skills-demonstrated)
- [Possible Improvements](#-possible-improvements)
- [Author](#-author)

## 📌 Project Overview

The project creates a database named `sankethshop` and organizes e-commerce information into **five connected tables**. Primary keys uniquely identify records, while foreign keys link customers to orders, orders to line items and payments, and line items to products.

The sample data makes it possible to practice answering practical business questions such as:

- How much revenue is recorded in payments?
- Which products generate the most revenue from delivered orders?
- Which customers have spent the most?
- Which products have the highest quantities ordered?
- How many orders have been cancelled?

## 🎯 Objectives

- Design a relational schema for common e-commerce activities.
- Represent customer, product, order, line-item, and payment information in separate tables.
- Apply primary keys, foreign keys, and a unique email constraint.
- Populate the schema with realistic sample records.
- Use joins, filtering, grouping, aggregation, and sorting for business analysis.

## 🛠 Tech Stack

| Technology | Purpose |
| --- | --- |
| **MySQL** | Relational database engine |
| **SQL** | Data definition, insertion, and analytical queries |
| **MySQL Workbench** *(optional)* | Graphical tool to run and inspect SQL scripts |

## 🗃 Database Schema

Database name: **`sankethshop`**

| Table | Purpose | Key columns |
| --- | --- | --- |
| `customers` | Stores customer details and sign-up dates | `customer_id` (PK), `name`, `email` (unique), `city`, `signup_date` |
| `products` | Stores catalog and inventory details | `product_id` (PK), `product_name`, `category`, `price`, `stock` |
| `orders` | Tracks customer orders and their statuses | `order_id` (PK), `customer_id` (FK), `order_date`, `order_status` |
| `order_items` | Connects orders to products with quantities | `order_item_id` (PK), `order_id` (FK), `product_id` (FK), `quantity` |
| `payments` | Records payment mode, amount, and date for orders | `payment_id` (PK), `order_id` (FK), `payment_mode`, `amount`, `payment_date` |

### Entity Relationships

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    ORDERS ||--o{ PAYMENTS : has

    CUSTOMERS {
        INT customer_id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR city
        DATE signup_date
    }
    PRODUCTS {
        INT product_id PK
        VARCHAR product_name
        VARCHAR category
        DECIMAL price
        INT stock
    }
    ORDERS {
        INT order_id PK
        INT customer_id FK
        DATE order_date
        VARCHAR order_status
    }
    ORDER_ITEMS {
        INT order_item_id PK
        INT order_id FK
        INT product_id FK
        INT quantity
    }
    PAYMENTS {
        INT payment_id PK
        INT order_id FK
        VARCHAR payment_mode
        DECIMAL amount
        DATE payment_date
    }
```

**Relationship summary:** A customer may have multiple orders; an order may contain multiple line items; each line item references one product; and payments are associated with orders. The schema allows multiple payment records to refer to the same order because `payments.order_id` is not unique.

## 📁 Repository Structure

```text
Database-Design-for-an-E-commerce-Store/
├── README.md
└── Capstone Project - Database Design for an E-commerce Store/
    ├── E-commerce Tables.sql
    ├── E-commerce Data.sql
    └── E-commerce Analysis Queries.sql
```

| File | Description |
| --- | --- |
| [`E-commerce Tables.sql`](Capstone%20Project%20-%20Database%20Design%20for%20an%20E-commerce%20Store/E-commerce%20Tables.sql) | Creates the `sankethshop` database and five tables |
| [`E-commerce Data.sql`](Capstone%20Project%20-%20Database%20Design%20for%20an%20E-commerce%20Store/E-commerce%20Data.sql) | Inserts sample customers, products, orders, order items, and payments |
| [`E-commerce Analysis Queries.sql`](Capstone%20Project%20-%20Database%20Design%20for%20an%20E-commerce%20Store/E-commerce%20Analysis%20Queries.sql) | Runs five business-focused analytical queries |

## 🚀 Getting Started

### Prerequisites

Install **MySQL Server**. A SQL client such as MySQL Workbench is helpful but optional.

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/Database-Design-for-an-E-commerce-Store.git
cd Database-Design-for-an-E-commerce-Store
```

### 2. Create the database and tables

Open `E-commerce Tables.sql` in MySQL Workbench and execute it, or use the MySQL CLI:

```bash
mysql -u root -p < "Capstone Project - Database Design for an E-commerce Store/E-commerce Tables.sql"
```

This script creates and selects the `sankethshop` database and defines the tables and foreign keys.

### 3. Insert sample data

```bash
mysql -u root -p < "Capstone Project - Database Design for an E-commerce Store/E-commerce Data.sql"
```

### 4. Run analytical queries

```bash
mysql -u root -p < "Capstone Project - Database Design for an E-commerce Store/E-commerce Analysis Queries.sql"
```

Alternatively, run the three scripts in **that same order** in MySQL Workbench. The scripts contain `USE sankethshop;` where needed.

> **Note:** The schema script uses `CREATE DATABASE` and `CREATE TABLE` without `IF NOT EXISTS`; and the data script uses `INSERT`. Re-running them without resetting the database may cause existing-object errors or duplicate data.

## 📊 SQL Analysis

The repository includes five analytical queries:

| # | Analysis | SQL approach |
| --- | --- | --- |
| 1 | **Total revenue** | `SUM(amount)` from `payments` |
| 2 | **Revenue by product** | Join `order_items`, `products`, and `orders`; filter to `Delivered`; aggregate `quantity × price` |
| 3 | **Top customers by spend** | Join `customers`, `orders`, and `payments`; sum payment amounts by customer |
| 4 | **Best-selling products** | Join `order_items` and `products`; sum ordered quantities |
| 5 | **Cancelled orders** | Count rows in `orders` with status `Cancelled` |

### Example: Revenue by Product

```sql
SELECT p.product_name, SUM(oi.quantity * p.price) AS revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE o.order_status = 'Delivered'
GROUP BY p.product_name
ORDER BY revenue DESC;
```

This query calculates line-item value for **delivered orders** and ranks products by that value.

### Example: Top Customers by Spend

```sql
SELECT c.name, SUM(p.amount) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN payments p ON o.order_id = p.order_id
GROUP BY c.name
ORDER BY total_spent DESC;
```

This query totals **recorded payments** for each customer.

### Important Interpretation Notes

- **Total revenue** sums the payment records; it is not independently reconciled against product prices and line items.
- **Revenue by product** calculates `quantity × listed price` for delivered orders, which can differ from recorded payment amounts.
- **Best-selling products** counts ordered quantities across **all order statuses**, not just delivered orders.
- The sample data includes cancelled and pending orders, so filter by status whenever the analysis requires completed sales.

## 🧪 Sample Data

The data script contains:

| Dataset | Records |
| --- | ---: |
| Customers | 20 |
| Products | 20 |
| Orders | 20 |
| Order items | 22 |
| Payments | 15 |

Products include clothing, accessories, and stationery. Sample orders have `Delivered`, `Pending`, and `Cancelled` statuses. Recorded payment methods include UPI, credit card, and debit card.

## 🧠 SQL Skills Demonstrated

- Relational database design
- Primary and foreign keys
- Unique constraints
- One-to-many relationships
- `CREATE DATABASE`, `CREATE TABLE`, and `INSERT INTO`
- Multi-table `JOIN` operations
- `WHERE`, `GROUP BY`, and `ORDER BY`
- Aggregate functions: `SUM()` and `COUNT()`
- Business-oriented SQL reporting

## 🔮 Possible Improvements

The following are **future enhancement ideas**, not features currently implemented:

- Add `NOT NULL`, `CHECK`, and other business-rule constraints.
- Store unit price in `order_items` to retain historical purchase prices.
- Add product categories as a separate lookup table.
- Support shipment tracking, refunds, and richer payment statuses.
- Add indexes and test query performance on larger datasets.
- Create an ER diagram image or a reporting dashboard.
- Introduce tests for data integrity and analytics accuracy.

## 👤 Author

**Sankethks27**  
GitHub: [@Sankethks27](https://github.com/Sankethks27)

---

⭐ If you found this project useful, consider starring the [repository](https://github.com/Sankethks27/Database-Design-for-an-E-commerce-Store)!

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
