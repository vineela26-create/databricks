# 📘 Day 1 – SQL Practice (Employee Management Database)

## 📌 Overview

On Day 1, I worked on building a basic **Employee Management Database** using SQL. The goal was to understand core SQL concepts like table creation, data insertion, filtering, aggregation, and joins.

---

## 🏗️ Database Design

I created three tables:

### 1. Employee Table

Stores employee details:

* `emp_id` – Unique employee ID
* `name` – Employee name
* `age` – Employee age
* `salary` – Employee salary
* `department_id` – Department reference
* `hire_date` – Date of joining

### 2. Department Table

Stores department details:

* `department_id` – Unique department ID
* `name` – Department name

### 3. Project Table

Stores project details:

* `project_id` – Unique project ID
* `name` – Project name
* `department_id` – Associated department

---

## 📝 Data Insertion

Inserted sample data into all three tables to simulate a real-world organization structure.

---

## 🔍 SQL Operations Performed

### ✅ Basic Queries

* Retrieved all employee records
* Selected specific columns like `name` and `salary`

### 🔎 Filtering (WHERE Clause)

* Employees older than 30
* Employees in a specific department
* Pattern matching using `LIKE`
* String length filtering
* Date-based filtering (year, month, range)

### 📊 Aggregate Functions

* Total salary using `SUM()`
* Average salary using `AVG()`
* Minimum salary using `MIN()`

### 📈 Grouping (GROUP BY)

* Count of employees per department
* Average salary per department
* Total salary per department
* Employees grouped by hire year

### 🎯 Filtering Groups (HAVING)

* Departments with more than 2 employees
* Departments with average salary > 55000
* Years with more than 1 employee hired

### 🔃 Sorting (ORDER BY)

* Sorted employees by salary, age, and hire date
* Multi-column sorting (department + salary)

---

## 🔗 Joins (Combining Tables)

### INNER JOIN

* Employee with Department
* Project with Department
* Employee with Project

### LEFT JOIN

* All employees with department info
* All departments with employee info (including empty ones)

---

## 📚 Key Concepts Learned

* Table creation and relationships
* Data filtering using conditions
* Aggregate functions and grouping
* Difference between `WHERE` and `HAVING`
* Sorting results efficiently
* Using joins to combine multiple tables

---

## 🚀 Conclusion

Day 1 focused on building a strong foundation in SQL by working with a structured database and performing various operations. This practice improved my understanding of real-world data handling and query writing.

---


