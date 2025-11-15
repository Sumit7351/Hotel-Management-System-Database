# Hotel Management System Database

This repository contains a complete **Hotel Management System Database** built using **MySQL**. The project includes:

* A fully working SQL file containing all tables, relationships, constraints, and sample data.
* Ready-to-run schema for college DBMS projects, assignments, or backend development.
* A realistic dataset that can be used for analytics, visualizations, or full-stack apps.

---

## 📌 Features

### ✔ Complete Hotel Database with 10 Tables:

* **customer** – stores customer details
* **booking** – booking type and booking date
* **reservation** – check-in/out and stay duration
* **room** – room details and pricing
* **address** – customer address
* **services** – available hotel services
* **line** – service usage per invoice
* **invoice** – bill generated for each reservation
* **transactions** – payment details
* **satisfaction** – customer feedback ratings

### ✔ Includes:

* Over **250+ data records**
* All **foreign keys fixed and working**
* Realistic hotel operations workflow

---

## 📂 Files Included

```
Hotel-Management-System-Database/
│
├── init_db.sql      # Main SQL project file
└── README.md        # Project documentation
```

---

## 🛠️ How to Run the SQL Project

### **Option 1 — MySQL Workbench**

1. Open MySQL Workbench.
2. Go to **Server → Data Import**.
3. Choose **Import from Self-Contained File**.
4. Select `init_db.sql`.
5. Select **Import into new schema**.
6. Set schema name to `hotel_db`.
7. Click **Start Import**.

### **Option 2 — MySQL Command Line**

```bash
mysql -u root -p < init_db.sql
```

Then use:

```sql
USE hotel_db;
SHOW TABLES;
```

---

## 📊 Useful SQL Queries

### 1. Total Revenue per Month

```sql
SELECT DATE_FORMAT(t.payment_date, '%Y-%m') AS month,
       SUM(r.room_price * rs.no_of_days) AS room_revenue,
       SUM(s.service_cost * l.service_quantityy) AS service_revenue,
       SUM(r.room_price * rs.no_of_days + s.service_cost * l.service_quantityy) AS total
FROM room r
JOIN reservation rs ON r.res_id = rs.res_id
JOIN invoice i ON i.res_id = rs.res_id
JOIN line l ON l.invoice_no = i.invoice_no
JOIN services s ON s.service_id = l.service_id
JOIN transactions t ON t.invoice_no = i.invoice_no
GROUP BY month;
```

### 2. Monthly Customer Count

```sql
SELECT COUNT(customer_id) AS num_customers,
       DATE_FORMAT(check_in_date, '%Y-%m') AS month
FROM reservation
GROUP BY month;
```

### 3. Invoice Total

```sql
SELECT i.invoice_no,
       (r.room_price*rs.no_of_days + s.service_cost*l.service_quantityy) AS total
FROM room r
JOIN reservation rs ON r.res_id = rs.res_id
JOIN invoice i ON i.res_id = rs.res_id
JOIN line l ON l.invoice_no = i.invoice_no
JOIN services s ON s.service_id = l.service_id;
```

---
