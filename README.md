# ⚡ Electronics Store Management System

## 📌 Project Overview

The **Electronics Store Management System** is a Database Management System (DBMS) project designed to manage the daily operations of an electronics retail store.

The system maintains organised records of electronic products, categories, suppliers, customers, employees, sales, stock, bills and payments in a centralised database.

It aims to reduce manual paperwork, avoid duplicate data entry, improve billing accuracy and make inventory management easier.

## 🎯 Project Objectives

- Maintain accurate electronic product details.
- Manage product categories and supplier information.
- Track stock quantities and low-stock products.
- Store customer and employee information.
- Generate sales bills and record payments.
- Maintain accurate sales and payment records.
- Generate useful management reports.
- Improve data security through access permissions and backups.

## 🛠️ Technologies

- **Database Management System:** MySQL (Proposed)
- **Project Type:** Database Management System (DBMS)
- **Operating Environment:** Store Computers

## 📂 Main Modules

1. **Product Management** – Add, update and manage electronic product details.
2. **Category Management** – Organise products into different categories.
3. **Supplier Management** – Maintain supplier contact information.
4. **Customer Management** – Store and manage customer details.
5. **Employee Management** – Maintain employee records and roles.
6. **Stock Management** – Monitor available stock and reorder levels.
7. **Sales Management** – Create sales orders and calculate bills.
8. **Payment Management** – Record cash, UPI and card payments.
9. **Report Management** – Generate sales, stock and payment reports.
10. **Audit Management** – Maintain records of important employee actions.

## 🗄️ Database Tables

The proposed relational database contains the following entities:

| Table Name | Description |
|---|---|
| PRODUCT | Stores electronic product details |
| CATEGORY | Stores product categories |
| SUPPLIER | Stores supplier information |
| CUSTOMER | Stores customer details |
| EMPLOYEE | Stores employee details and roles |
| SALES_ORDER | Stores sales transaction details |
| ORDER_ITEM | Stores products included in each sale |
| PAYMENT | Stores payment information |
| AUDIT_LOG | Records important employee activities |

## ⚙️ Key Features

- Add, update and manage electronic products.
- Search products and check available stock.
- Identify products that need reordering.
- Generate customer sales bills.
- Calculate item subtotals and total bill amounts.
- Record successful payments.
- Automatically reduce stock after completed sales.
- Provide role-based access permissions.
- Maintain database backup and recovery.
- Generate management reports.

## 📊 Reports

The system is designed to generate the following reports:

- **Daily Sales Report** – Displays sales details and total sales for a selected date.
- **Low Stock Report** – Identifies products that need to be reordered.
- **Top Customers Report** – Displays customers based on total spending.
- **Best-Selling Products Report** – Shows products ranked by quantity sold.
- **Payment Methods Report** – Displays transaction counts and payment amounts by payment method.

## 🔐 Business Rules

- Every product must have a unique Product ID.
- Product selling price must be greater than zero.
- Sale quantity must not exceed available stock.
- Every sale must contain at least one product.
- A sale is completed only after successful payment.
- Only the manager can change product selling prices.
- Stock must not become negative.
- Every sale must have a unique Sale ID.
- Every payment must be linked to an existing sale.

## ✅ Advantages

- Reduces manual paperwork.
- Improves data accuracy and consistency.
- Makes product and stock management easier.
- Reduces duplicate records.
- Provides faster billing and data retrieval.
- Improves security through role-based permissions.
- Supports backup and recovery.

## 🔮 Future Enhancements

- Online shopping integration.
- Product barcode scanning.
- Warranty and serial number tracking.
- Delivery tracking.
- Advanced sales analytics.
- Automated supplier ordering.

## 📝 Conclusion

The Electronics Store Management System provides a structured database solution for managing an electronics retail store. It helps organise product information, inventory, suppliers, customers, employees, sales and payments.

A relational DBMS such as MySQL can improve data consistency, security, transaction management and reporting. This project provides the requirements and database structure for the future development of an efficient electronics store management application.

**Project Type:** Database Management System (DBMS)  
**Academic Year:** 2024–2027
