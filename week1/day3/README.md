# SQL JOIN Practice – Complete Guide

## Overview

This project demonstrates different types of SQL JOIN operations using a Student Management Database.

The database contains:

- Students
- Instructors
- Courses
- Enrollments

This practice helps understand:

- Table relationships
- JOIN operations
- NULL handling
- Multi-table queries
- Relational database concepts

---

# What is a JOIN in SQL?

A JOIN is used to combine rows from two or more tables based on a related column.

JOINs help retrieve connected data stored across multiple tables.

Example:

- Students table stores student details
- Courses table stores course details
- Enrollments table connects students and courses

Using JOINs, we can find:

- Which student enrolled in which course
- Which instructor teaches which course
- Students without enrollments
- Courses without instructors

---

# Types of JOINs

## 1. INNER JOIN

Returns only matching rows from both tables.

### Syntax

```sql
SELECT *
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### Example

```sql
SELECT s.student_name, c.course_name
FROM students s
INNER JOIN enrollments e
ON s.student_id = e.student_id
INNER JOIN courses c
ON e.course_id = c.course_id;
```

### Explanation

- Displays only students who enrolled in courses.
- Unmatched rows are ignored.

---

# 2. LEFT JOIN

Returns:

- All rows from the left table
- Matching rows from the right table
- NULL when no match exists

### Syntax

```sql
SELECT *
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

### Example

```sql
SELECT s.student_name, c.course_name
FROM students s
LEFT JOIN enrollments e
ON s.student_id = e.student_id
LEFT JOIN courses c
ON e.course_id = c.course_id;
```

### Explanation

- Displays all students.
- Shows enrolled courses if available.
- Students without enrollments still appear.

---

# 3. RIGHT JOIN

Returns:

- All rows from the right table
- Matching rows from the left table

### Syntax

```sql
SELECT *
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

### Example

```sql
SELECT s.student_name, e.course_id
FROM students s
RIGHT JOIN enrollments e
ON s.student_id = e.student_id;
```

### Explanation

- Displays all enrollment records.
- Shows matching student names.

---

# 4. FULL OUTER JOIN

Returns:

- All matching rows
- Unmatched rows from both tables

MySQL does not support FULL OUTER JOIN directly.

So it is simulated using:

- LEFT JOIN
- UNION
- RIGHT JOIN

### Syntax

```sql
SELECT *
FROM table1
LEFT JOIN table2
ON table1.column = table2.column

UNION

SELECT *
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

---

# 5. CROSS JOIN

Returns all possible combinations between two tables.

### Syntax

```sql
SELECT *
FROM table1
CROSS JOIN table2;
```

### Example

```sql
SELECT s.student_name, c.course_name
FROM students s
CROSS JOIN courses c;
```

### Explanation

If there are:

- 6 students
- 6 courses

Result:

```text
6 × 6 = 36 rows
```

Every student is paired with every course.

---

# Database Schema

## Instructors Table

```sql
CREATE TABLE instructors (
    instructor_id INT PRIMARY KEY,
    instructor_name VARCHAR(100),
    department VARCHAR(100)
);
```

### Purpose

Stores instructor details.

---

## Students Table

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    email VARCHAR(100)
);
```

### Purpose

Stores student information.

---

## Courses Table

```sql
CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100),
    instructor_id INT NULL,
    FOREIGN KEY (instructor_id) REFERENCES instructors(instructor_id)
);
```

### Purpose

Stores course information.

---

## Enrollments Table

```sql
CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    enrollment_date DATE,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

### Purpose

Connects students and courses.

---

# Insert Data

## Insert Instructors

```sql
INSERT INTO instructors VALUES
(1, 'Sarah Connor', 'Databases'),
(2, 'Michael Scott', 'Programming'),
(3, 'Tony Stark', 'Cloud Computing'),
(4, 'Bruce Wayne', 'Cyber Security');
```

---

## Insert Students

```sql
INSERT INTO students VALUES
(1, 'Alice Johnson', 'alice@email.com'),
(2, 'Bob Smith', 'bob@email.com'),
(3, 'Charlie Brown', 'charlie@email.com'),
(4, 'Diana Prince', 'diana@email.com'),
(5, 'Ethan Hunt', 'ethan@email.com'),
(6, 'Fiona Green', 'fiona@email.com');
```

---

## Insert Courses

```sql
INSERT INTO courses VALUES
(101, 'SQL Basics', 1),
(102, 'Python Fundamentals', 2),
(103, 'Data Analytics', NULL),
(104, 'Cloud Computing', 3),
(105, 'Machine Learning', NULL),
(106, 'Cyber Security', 4);
```

---

## Insert Enrollments

```sql
INSERT INTO enrollments VALUES
(1, 1, 101, '2024-01-10'),
(2, 1, 102, '2024-01-12'),
(3, 2, 101, '2024-01-15'),
(4, 3, 104, '2024-01-20'),
(5, 4, 106, '2024-01-25');
```

---

# Query Explanations

---

# 1. All Students and Enrolled Courses

```sql
SELECT s.student_name, c.course_name
FROM students s
LEFT JOIN enrollments e
ON s.student_id = e.student_id
LEFT JOIN courses c
ON e.course_id = c.course_id;
```

## Explanation

- Displays all students.
- Shows enrolled course names.
- Students without enrollments still appear.

### JOIN Used

- LEFT JOIN

---

# 2. Courses with No Students Enrolled

```sql
SELECT c.course_name
FROM courses c
LEFT JOIN enrollments e
ON c.course_id = e.course_id
WHERE e.student_id IS NULL;
```

## Explanation

- Finds courses without enrollments.
- NULL indicates no matching enrollment.

### JOIN Used

- LEFT JOIN

---

# 3. Instructors and Courses They Teach

```sql
SELECT i.instructor_name, c.course_name
FROM instructors i
LEFT JOIN courses c
ON i.instructor_id = c.instructor_id;
```

## Explanation

- Displays instructors and their courses.
- Instructors without courses also appear.

### JOIN Used

- LEFT JOIN

---

# 4. Courses Without Instructors

```sql
SELECT course_name
FROM courses
WHERE instructor_id IS NULL;
```

## Explanation

- Finds courses with no assigned instructor.

---

# 5. Students and Enrollment Info Using RIGHT JOIN

```sql
SELECT s.student_name, e.course_id
FROM students s
RIGHT JOIN enrollments e
ON s.student_id = e.student_id;
```

## Explanation

- Displays all enrollments.
- Shows matching student names.

### JOIN Used

- RIGHT JOIN

---

# 6. Students Not Enrolled in Any Course

```sql
SELECT s.student_name
FROM students s
LEFT JOIN enrollments e
ON s.student_id = e.student_id
WHERE e.course_id IS NULL;
```

## Explanation

- Finds students without enrollments.

### JOIN Used

- LEFT JOIN

---

# 7. FULL OUTER JOIN – Students and Enrollments

```sql
SELECT s.student_name, e.course_id
FROM students s
LEFT JOIN enrollments e
ON s.student_id = e.student_id

UNION

SELECT s.student_name, e.course_id
FROM students s
RIGHT JOIN enrollments e
ON s.student_id = e.student_id;
```

## Explanation

- Combines LEFT JOIN and RIGHT JOIN.
- Simulates FULL OUTER JOIN in MySQL.

### JOIN Used

- LEFT JOIN
- RIGHT JOIN
- UNION

---

# 8. Courses Never Appeared in Enrollments

```sql
SELECT c.course_name
FROM courses c
LEFT JOIN enrollments e
ON c.course_id = e.course_id
WHERE e.course_id IS NULL;
```

## Explanation

- Finds courses that nobody selected.

### JOIN Used

- LEFT JOIN

---

# 9. FULL OUTER JOIN – Instructors and Courses

```sql
SELECT i.instructor_name, c.course_name
FROM instructors i
LEFT JOIN courses c
ON i.instructor_id = c.instructor_id

UNION

SELECT i.instructor_name, c.course_name
FROM instructors i
RIGHT JOIN courses c
ON i.instructor_id = c.instructor_id;
```

## Explanation

- Displays all instructors and courses.
- Includes unmatched rows.

### JOIN Used

- LEFT JOIN
- RIGHT JOIN
- UNION

---

# 10. Student, Course and Instructor Report

```sql
SELECT
    s.student_name,
    c.course_name,
    i.instructor_name
FROM students s
LEFT JOIN enrollments e
ON s.student_id = e.student_id
LEFT JOIN courses c
ON e.course_id = c.course_id
LEFT JOIN instructors i
ON c.instructor_id = i.instructor_id;
```

## Explanation

Combines:

- Students
- Enrollments
- Courses
- Instructors

Creates a complete report.

### JOIN Used

- Multiple LEFT JOINs

---

# Bonus Challenge – CROSS JOIN

```sql
SELECT
    s.student_name,
    c.course_name
FROM students s
CROSS JOIN courses c;
```

## Explanation

Creates all possible combinations between students and courses.

### JOIN Used

- CROSS JOIN

---

# Concepts Practiced

- PRIMARY KEY
- FOREIGN KEY
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN Simulation
- CROSS JOIN
- UNION
- NULL Handling
- Multi-table Queries

---

# Conclusion

This SQL JOIN practice project demonstrates how relational databases connect multiple tables using JOIN operations.

This project is useful for:

- SQL interview preparation
- College lab practice
- Backend development
- Database design understanding
- Real-world SQL applications