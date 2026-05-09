# hostel-reservation-db

> A fully structured MySQL database backend for a hostel room reservation system, built as part of the Database Programming (SECP3623) course at Universiti Teknologi Malaysia.

---

## Table of Contents

- [Overview](#overview)
- [Team Members](#team-members)
- [Database Schema](#database-schema)
- [Features](#features)
- [SQL Implementation](#sql-implementation)
  - [DDL – Schema & Constraints](#ddl--schema--constraints)
  - [DML – Data Manipulation](#dml--data-manipulation)
  - [DQL – Query Demonstrations](#dql--query-demonstrations)
  - [Optimization & Indexing](#optimization--indexing)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)

---

## Overview

This project implements a relational database system for managing hostel room reservations. It covers the complete lifecycle of a reservation — from registering students and browsing available rooms, to confirming bookings and processing payments.

The database was built entirely in SQL (MySQL), demonstrating DDL, DML, and DQL operations, along with query optimization using BTREE and FULLTEXT indexing.

**Course:** Database Programming (SECP3623) — Section 02, Semester 01 2025/2026  
**Due:** 28th November 2025

---

## Team Members

| Name | Matric No. | Role |
|---|---|---|
| Muhammad Afiq Danish bin Mohd Hazni | A23CS0118 | Database Designer (DDL) |
| Dheshieghan A/L Saravana Moorthy | A23CS0072 | Data Manipulation & Query Developer (DML + DQL) |
| Muhammad Syahmi Faris bin Rusli | A23CS0138 | Query Specialist (DQL) |
| Pravinraj A/L Sivabathi | A23CS0171 | Indexing & Optimization Analyst |

---

## Database Schema

The database `project_group4` consists of six interrelated tables:

```
students
  └── reservations ──┬── rooms ──┬── room_types
                     │           └── room_locations
                     └── payments
```

| Table | Primary Key | Foreign Keys | Description |
|---|---|---|---|
| `students` | `student_id` | — | Stores student personal info |
| `room_types` | `type_id` | — | Defines room categories and pricing |
| `room_locations` | `location_id` | — | Defines hostel college locations |
| `rooms` | `room_id` | `type_id`, `location_id` | Individual room records |
| `reservations` | `reservation_id` | `student_id`, `room_id` | Booking records |
| `payments` | `payment_id` | `reservation_id` | Payment transactions |

---

## Features

- Normalized relational schema with full referential integrity
- Comprehensive constraint coverage: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`
- Full suite of SQL query demonstrations (filtering, sorting, aggregation, joins, subqueries, set operations)
- Query performance optimization using BTREE and FULLTEXT indexes
- Before/after performance analysis using `EXPLAIN ANALYZE`

---

## SQL Implementation

### DDL – Schema & Constraints

The schema is defined in `Afiq_project1.sql`. Key implementation details:

**Database creation:**
```sql
CREATE DATABASE project_group4;
USE project_group4;
```

**Constraints used:**

- `PRIMARY KEY` — unique identifier per table (e.g. `student_id`, `room_id`, `reservation_id`)
- `FOREIGN KEY` — with `ON DELETE CASCADE` (for student deletions) and `ON DELETE RESTRICT` (for room deletions)
- `UNIQUE` — prevents duplicate IC numbers and room type names
- `NOT NULL` — enforces required fields across all tables
- `CHECK` — enforces logical rules such as `end_date > start_date` and positive pricing
- `DEFAULT` — auto-populates `reserve_date` with `CURDATE()`

---

### DML – Data Manipulation

At least 10 records were inserted into every main table. Sample operations:

**Insert:**
```sql
INSERT INTO students (student_id, fname, lname, ic_number, phone, email, faculty, gender)
VALUES (1, 'Chew', 'Chiu Xian', '040101-01-1234', '0192345890', 'cxchew@graduate.utm.my', 'ENG', 'Male');
```

**Update:**
```sql
-- Update student phone number
UPDATE students SET phone = '0192345890' WHERE student_id = 1;

-- Mark rooms as occupied after reservation
UPDATE rooms SET status = 'Occupied' WHERE room_id IN (101, 108);
```

**Delete:**
```sql
-- Delete expired reservations (with safe update mode handling)
SET SQL_SAFE_UPDATES = 0;
DELETE FROM reservations WHERE end_date < '2025-12-15';
SET SQL_SAFE_UPDATES = 1;
```

---

### DQL – Query Demonstrations

The project demonstrates a comprehensive range of query types:

**1. Filtering**
```sql
-- Female students in the Science faculty
SELECT * FROM students WHERE gender = 'Female' AND faculty = 'SCI';

-- Reservations starting in December with end date before the 20th
SELECT * FROM reservations
WHERE start_date BETWEEN '2025-12-01' AND '2025-12-31'
  AND NOT end_date > '2025-12-20';
```

**2. Sorting**
```sql
SELECT * FROM students ORDER BY lname ASC, fname DESC;
SELECT * FROM room_types ORDER BY price DESC LIMIT 5;
```

**3. Aggregation**
```sql
SELECT faculty, COUNT(*) AS total_students FROM students GROUP BY faculty;
SELECT SUM(amount) AS total_revenue FROM payments;
SELECT type, AVG(price) AS avg_price FROM room_types GROUP BY type;
```

**4. Grouping & HAVING**
```sql
SELECT location_id, COUNT(*) AS total_rooms FROM rooms GROUP BY location_id;
SELECT location_id, COUNT(*) AS total_rooms FROM rooms
GROUP BY location_id HAVING COUNT(*) > 1;
```

**5. String & Numeric Functions**
```sql
SELECT
  CONCAT(fname, ' ', lname) AS full_name,
  UPPER(faculty) AS faculty_uppercase,
  LENGTH(email) AS email_length,
  SUBSTR(fname, 1, 3) AS fname_3letters,
  ROUND(rt.price) AS rounded_price,
  TRUNCATE(rt.price, 0) AS truncated_price
FROM students s
JOIN reservations r ON s.student_id = r.student_id
JOIN rooms rm ON r.room_id = rm.room_id
JOIN room_types rt ON rm.type_id = rt.type_id;
```

**6. Conditional Logic**
```sql
SELECT student_id, fname, lname, faculty,
  CASE
    WHEN faculty = 'ENG' THEN 'Engineering Student'
    WHEN faculty = 'SCI' THEN 'Science Student'
    ELSE 'Other Faculty'
  END AS student_category
FROM students;
```

**7. Subqueries**
```sql
-- Single-row: payments above average
SELECT * FROM payments WHERE amount > (SELECT AVG(amount) FROM payments);

-- Multiple-row: students with reservations
SELECT * FROM students WHERE student_id IN (SELECT student_id FROM reservations);

-- Correlated: students with at least one reservation
SELECT s.* FROM students s WHERE EXISTS (
  SELECT 1 FROM reservations r WHERE r.student_id = s.student_id
);
```

**8. Set Operations**
```sql
-- UNION: combine male and female students
SELECT fname, lname FROM students WHERE gender = 'Male'
UNION
SELECT fname, lname FROM students WHERE gender = 'Female';

-- NOT EXISTS: students with no reservations
SELECT * FROM students s WHERE NOT EXISTS (
  SELECT 1 FROM reservations r WHERE r.student_id = s.student_id
);
```

**9. Joins**
```sql
-- NATURAL JOIN
SELECT * FROM reservations NATURAL JOIN payments;

-- INNER JOIN: reservations with student names
SELECT r.reservation_id, CONCAT(s.fname, ' ', s.lname) AS student_name, r.room_id, r.start_date
FROM reservations r INNER JOIN students s ON s.student_id = r.student_id;

-- LEFT OUTER JOIN: all rooms, including unreserved
SELECT rm.room_id, rm.room_number, r.reservation_id
FROM rooms rm LEFT JOIN reservations r ON rm.room_id = r.room_id;

-- SELF JOIN: rooms sharing the same type
SELECT a.room_id AS roomA, b.room_id AS roomB, a.type_id
FROM rooms a JOIN rooms b ON a.type_id = b.type_id WHERE a.room_id <> b.room_id;
```

---

### Optimization & Indexing

Query performance was analyzed using `EXPLAIN ANALYZE` before and after index creation.

**BTREE Index on `price`:**

| | Before | After |
|---|---|---|
| Strategy | Full table scan | Range access |
| Query cost | 4.75 | 2.42 |

```sql
CREATE INDEX idx_price_btree ON room_types(price);
```

**FULLTEXT Index on `college`:**

| | Before | After |
|---|---|---|
| Strategy | LIKE with leading wildcard (full scan) | MATCH...AGAINST (index lookup) |
| Query cost | High (Inner hash join) | 0.7 (Nested loop inner join) |

```sql
CREATE FULLTEXT INDEX idx_college_fulltext ON room_locations(college);

-- Usage example
SELECT rl.college, rm.room_number FROM room_locations rl
JOIN rooms rm ON rl.location_id = rm.location_id
WHERE MATCH(rl.college) AGAINST ('College' IN NATURAL LANGUAGE MODE);
```

**Verify indexes:**
```sql
SHOW INDEX FROM room_types;
SHOW INDEX FROM room_locations;
```

---

## Getting Started

**Prerequisites:** MySQL 8.0+

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/hostel-reservation-db.git
   cd hostel-reservation-db
   ```

2. Run the schema and seed scripts in order:
   ```bash
   mysql -u root -p < Afiq_project1.sql
   ```

3. (Optional) Run the query demonstration scripts:
   ```bash
   mysql -u root -p project_group4 < queries_demo.sql
   ```

4. (Optional) Apply indexes for optimization:
   ```bash
   mysql -u root -p project_group4 < indexing.sql
   ```

---
`
