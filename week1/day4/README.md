# Advanced SQL Practice – Window Functions & CTEs

## Overview

This project demonstrates advanced SQL concepts using:

- Window Functions
- Ranking Functions
- Aggregate Window Functions
- CTEs (Common Table Expressions)
- Recursive CTEs
- Analytical Queries

The database contains:

- Employees
- Orders

This practice is useful for:

- SQL Interview Preparation
- Data Analytics
- Backend Development
- Database Learning
- Reporting and Analysis

---

# Important Note

These queries require:

```text
MySQL 8.0+
```

Because they use:

- Window Functions
- CTEs
- Recursive CTEs
- Analytical Functions

Check your MySQL version:

```sql
SELECT VERSION();
```

---

# Database Schema

---

# Employees Table

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(50),
    salary INT,
    hire_date DATE
);
```

## Purpose

Stores employee details.

### Columns

| Column | Description |
|---|---|
| employee_id | Unique employee ID |
| employee_name | Employee name |
| department | Department name |
| salary | Employee salary |
| hire_date | Joining date |

---

# Orders Table

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    employee_id INT,
    order_date DATE,
    total_amount INT
);
```

## Purpose

Stores customer order information.

### Columns

| Column | Description |
|---|---|
| order_id | Unique order ID |
| customer_id | Customer ID |
| employee_id | Employee handling order |
| order_date | Order date |
| total_amount | Total order amount |

---

# Insert Data

---

## Insert Employees

```sql
INSERT INTO employees VALUES
(1, 'Alice Johnson', 'Sales', 70000, '2020-01-15'),
(2, 'Bob Smith', 'Sales', 65000, '2021-03-20'),
(3, 'Charlie Brown', 'IT', 90000, '2019-07-01'),
(4, 'Diana Prince', 'IT', 95000, '2018-11-11');
```

---

## Insert Orders

```sql
INSERT INTO orders VALUES
(101, 1, 1, '2024-01-10', 500),
(102, 2, 2, '2024-01-11', 700),
(103, 1, 1, '2024-01-15', 1200),
(104, 3, 3, '2024-01-18', 300);
```

---

# Window Functions

## What is a Window Function?

A window function performs calculations across a set of rows related to the current row.

Unlike GROUP BY:

- Window functions do not collapse rows.
- Original rows remain visible.

### Syntax

```sql
function_name() OVER(
    PARTITION BY column
    ORDER BY column
)
```

---

# 1. ROW_NUMBER()

Assigns a unique row number to each row.

```sql
SELECT employee_name, salary,
ROW_NUMBER() OVER(
ORDER BY salary DESC
) AS row_num
FROM employees;
```

## Explanation

- Sorts employees by salary.
- Assigns sequential row numbers.

---

# 2. RANK()

Assigns ranks with gaps for duplicate values.

```sql
SELECT employee_name, salary,
RANK() OVER(
ORDER BY salary DESC
) AS rank_num
FROM employees;
```

## Explanation

If two employees have same salary:

```text
1, 1, 3
```

Rank 2 is skipped.

---

# 3. DENSE_RANK()

Assigns ranks without gaps.

```sql
SELECT employee_name, salary,
DENSE_RANK() OVER(
ORDER BY salary DESC
) AS dense_rank_num
FROM employees;
```

## Explanation

If two employees have same salary:

```text
1, 1, 2
```

No skipped ranks.

---

# 4. Top 3 Highest Paid Employees

```sql
SELECT *
FROM (
    SELECT employee_name, salary,
    ROW_NUMBER() OVER(
    ORDER BY salary DESC
    ) AS rn
    FROM employees
) t
WHERE rn <= 3;
```

## Explanation

- Generates row numbers
- Filters top 3 salaries

---

# 5. Rank Employees Within Department

```sql
SELECT employee_name, department, salary,
RANK() OVER(
PARTITION BY department
ORDER BY salary DESC
) AS dept_rank
FROM employees;
```

## Explanation

- PARTITION BY creates groups
- Ranking restarts for each department

---

# 6. Highest Salary in Each Department

```sql
SELECT employee_name, department, salary,
MAX(salary) OVER(
PARTITION BY department
) AS highest_salary
FROM employees;
```

## Explanation

Shows department maximum salary for every employee.

---

# Aggregate Window Functions

---

# 7. Running Total of Orders

```sql
SELECT order_id, order_date, total_amount,
SUM(total_amount) OVER(
ORDER BY order_date
) AS running_total
FROM orders;
```

## Explanation

Calculates cumulative order totals.

---

# 8. Cumulative Sales Per Employee

```sql
SELECT employee_id, order_date, total_amount,
SUM(total_amount) OVER(
PARTITION BY employee_id
ORDER BY order_date
) AS cumulative_sales
FROM orders;
```

## Explanation

Tracks cumulative employee sales.

---

# LAG and LEAD Functions

---

# 9. Previous Order Amount Using LAG

```sql
SELECT customer_id, order_date, total_amount,
LAG(total_amount) OVER(
PARTITION BY customer_id
ORDER BY order_date
) AS previous_order
FROM orders;
```

## Explanation

Returns previous order amount.

---

# 10. Next Order Amount Using LEAD

```sql
SELECT customer_id, order_date, total_amount,
LEAD(total_amount) OVER(
PARTITION BY customer_id
ORDER BY order_date
) AS next_order
FROM orders;
```

## Explanation

Returns next order amount.

---

# 11. Difference Between Current and Previous Order

```sql
SELECT customer_id, order_date, total_amount,
total_amount -
LAG(total_amount) OVER(
PARTITION BY customer_id
ORDER BY order_date
) AS difference_amount
FROM orders;
```

## Explanation

Calculates order amount difference.

---

# 12. Moving Average of Last 3 Orders

```sql
SELECT order_id, order_date, total_amount,
AVG(total_amount) OVER(
ORDER BY order_date
ROWS BETWEEN 2 PRECEDING
AND CURRENT ROW
) AS moving_avg
FROM orders;
```

## Explanation

Calculates rolling average for last 3 rows.

---

# 13. Salary Quartiles Using NTILE

```sql
SELECT employee_name, salary,
NTILE(4) OVER(
ORDER BY salary DESC
) AS quartile
FROM employees;
```

## Explanation

Divides employees into 4 equal groups.

---

# 14. First Order by Each Customer

```sql
SELECT *
FROM (
    SELECT customer_id,
           order_id,
           order_date,
           ROW_NUMBER() OVER(
           PARTITION BY customer_id
           ORDER BY order_date
           ) AS rn
    FROM orders
) t
WHERE rn = 1;
```

## Explanation

Finds first order for each customer.

---

# 15. Latest Order by Each Customer

```sql
SELECT *
FROM (
    SELECT customer_id,
           order_id,
           order_date,
           ROW_NUMBER() OVER(
           PARTITION BY customer_id
           ORDER BY order_date DESC
           ) AS rn
    FROM orders
) t
WHERE rn = 1;
```

## Explanation

Finds latest order for each customer.

---

# 16. Salary with Department Average

```sql
SELECT employee_name, department, salary,
AVG(salary) OVER(
PARTITION BY department
) AS dept_avg
FROM employees;
```

## Explanation

Displays average department salary.

---

# 17. Employees Earning Above Department Average

```sql
SELECT *
FROM (
    SELECT employee_name,
           department,
           salary,
           AVG(salary) OVER(
           PARTITION BY department
           ) AS dept_avg
    FROM employees
) t
WHERE salary > dept_avg;
```

## Explanation

Filters employees above department average salary.

---

# 18. Department Payroll

```sql
SELECT employee_name, department, salary,
SUM(salary) OVER(
PARTITION BY department
) AS payroll
FROM employees;
```

## Explanation

Calculates total department salary expense.

---

# 19. Salary Percentage Contribution

```sql
SELECT employee_name, department, salary,
ROUND(
salary * 100.0 /
SUM(salary) OVER(
PARTITION BY department
), 2
) AS contribution_percent
FROM employees;
```

## Explanation

Shows salary contribution percentage.

---

# 20. Total Employees Count

```sql
SELECT employee_name,
COUNT(*) OVER() AS total_employees
FROM employees;
```

## Explanation

Displays total employee count for every row.

---

# Common Table Expressions (CTEs)

## What is a CTE?

A CTE creates a temporary result set.

### Syntax

```sql
WITH cte_name AS (
    query
)
SELECT * FROM cte_name;
```

---

# 21. Total Sales Per Employee

```sql
WITH sales_cte AS (
    SELECT employee_id,
           SUM(total_amount) AS total_sales
    FROM orders
    GROUP BY employee_id
)
SELECT * FROM sales_cte;
```

## Explanation

Calculates total sales for each employee.

---

# 22. Employees with Sales Above Company Average

```sql
WITH sales_cte AS (
    SELECT employee_id,
           SUM(total_amount) AS total_sales
    FROM orders
    GROUP BY employee_id
)
SELECT *
FROM sales_cte
WHERE total_sales >
(
    SELECT AVG(total_sales)
    FROM sales_cte
);
```

## Explanation

Finds employees above average sales.

---

# 23. Customer Spending Rankings

```sql
WITH customer_spending AS (
    SELECT customer_id,
           SUM(total_amount) AS total_spending
    FROM orders
    GROUP BY customer_id
)
SELECT customer_id,
       total_spending,
       RANK() OVER(
       ORDER BY total_spending DESC
       ) AS spending_rank
FROM customer_spending;
```

## Explanation

Ranks customers by spending.

---

# Recursive CTE

---

# 24. Recursive Numbers 1 to 10

```sql
WITH RECURSIVE nums AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1
    FROM nums
    WHERE n < 10
)
SELECT * FROM nums;
```

## Explanation

Generates numbers recursively.

---

# 25. Orders Above Average Amount

```sql
WITH avg_orders AS (
    SELECT *
    FROM orders
    WHERE total_amount >
    (
        SELECT AVG(total_amount)
        FROM orders
    )
)
SELECT * FROM avg_orders;
```

## Explanation

Finds orders above average value.

---

# 26. Rank Customers by Spending

```sql
WITH customer_totals AS (
    SELECT customer_id,
           SUM(total_amount) AS total_spending
    FROM orders
    GROUP BY customer_id
)
SELECT customer_id,
       total_spending,
       RANK() OVER(
       ORDER BY total_spending DESC
       ) AS rank_num
FROM customer_totals;
```

## Explanation

Ranks customers using total spending.

---

# 27. Second Highest Salary in Each Department

```sql
SELECT *
FROM (
    SELECT employee_name,
           department,
           salary,
           DENSE_RANK() OVER(
           PARTITION BY department
           ORDER BY salary DESC
           ) AS rnk
    FROM employees
) t
WHERE rnk = 2;
```

## Explanation

Finds second highest salary in every department.

---

# 28. Difference from Department Maximum Salary

```sql
SELECT employee_name,
       department,
       salary,
       MAX(salary) OVER(
       PARTITION BY department
       ) - salary AS salary_gap
FROM employees;
```

## Explanation

Shows salary gap from highest department salary.

---

# 29. Top Performing Employee by Department

```sql
WITH employee_sales AS (
    SELECT
        e.employee_id,
        e.employee_name,
        e.department,
        SUM(o.total_amount) AS total_sales
    FROM employees e
    LEFT JOIN orders o
    ON e.employee_id = o.employee_id
    GROUP BY e.employee_id,
             e.employee_name,
             e.department
)
SELECT *
FROM (
    SELECT *,
           RANK() OVER(
           PARTITION BY department
           ORDER BY total_sales DESC
           ) AS rnk
    FROM employee_sales
) t
WHERE rnk = 1;
```

## Explanation

Finds top sales employee in each department.

---

# Concepts Practiced

- Window Functions
- ROW_NUMBER
- RANK
- DENSE_RANK
- NTILE
- LAG
- LEAD
- Running Totals
- Moving Averages
- PARTITION BY
- CTEs
- Recursive CTEs
- Aggregate Functions
- Analytical Queries

---

# Conclusion

This project demonstrates advanced SQL analytical concepts used in:

- Data Analytics
- Reporting
- Dashboarding
- Business Intelligence
- Backend Systems
- SQL Interviews

These queries help understand real-world SQL problem-solving and advanced database operations.