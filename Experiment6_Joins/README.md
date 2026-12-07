# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--

Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "salesman_name") and the "cust_name" column from the "customer" table (aliased as "customer_name"), with a left join on the "salesman_id" column.


Customer Table: (customer_id, cust_name, city, grade, salesman_id)


Salesman Table: (salesman_id, name, city, commission)




```sql
SELECT s.name AS salesman_name,
       c.cust_name AS customer_name
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id;
```

**Output:**

<img width="696" height="807" alt="Screenshot 2026-12-07 114534" src="https://github.com/user-attachments/assets/62c65ddf-c8c2-43c4-8c95-92bcbddaf349" />


**Question 2**
---

Write a SQL statement to make a report with customer name, city, order number, order date, and order amount in ascending order according to the order date to determine whether any of the existing customers have placed an order or not.



```sql
SELECT c.cust_name,
       c.city,
       o.ord_no,
       o.ord_date,
       o.purch_amt AS "Order Amount"
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1248" height="885" alt="Screenshot 2026-12-07 114545" src="https://github.com/user-attachments/assets/402debba-1cbf-4f07-afda-e52be367f8b5" />


**Question 3**
---

From the following tables write a SQL query to find salespeople who received commissions of more than 12 percent from the company. Return Customer Name, customer city, Salesman, commission.  

```sql
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS Salesman,
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**

<img width="1038" height="548" alt="Screenshot 2026-12-07 114552" src="https://github.com/user-attachments/assets/6fceb1fb-2db5-4b87-9422-eb1d916e5678" />


**Question 4**
---

Write the SQL query that achieves the selection of all columns from the "nurses" table (aliased as "n") and the "department_name" column from the "departments" table, with an inner join on the "department_id" column.



```sql
SELECT n.*,
       d.department_name
FROM nurses n
INNER JOIN departments d
ON n.department_id = d.department_id;
```

**Output:**

<img width="1280" height="380" alt="Screenshot 2026-12-07 114606" src="https://github.com/user-attachments/assets/f8d2f8b9-74c6-49d7-87d5-af50819ca281" />


**Question 5**
---

Write an SQL query to select all columns from the 'customer' table (aliased as 'c') by performing a LEFT JOIN with the 'orders' table on the 'customer_id' column, including only those orders where the order date falls between '2012-08-01' and '2012-08-30'.


'customer' Table: (customer_id, cust_name, city, grade, salesman_id)


'orders' Table: (ord_no, purch_amt, ord_date, customer_id, salesman_id)




```sql
SELECT c.*
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
AND o.ord_date BETWEEN '2012-08-01' AND '2012-08-30'
WHERE o.ord_no IS NOT NULL;
```

**Output:**

<img width="1225" height="317" alt="Screenshot 2026-12-07 114617" src="https://github.com/user-attachments/assets/bdb17f01-3ff1-4b0e-990b-7844099aa515" />


**Question 6**
---

From the following tables write a SQL query to find the details of an order. Return ord_no, ord_date, purch_amt, Customer Name, grade, Salesman, commission. 



```sql
SELECT o.ord_no,
       o.ord_date,
       o.purch_amt,
       c.cust_name AS "Customer Name",
       c.grade,
       s.name AS Salesman,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1613" height="931" alt="Screenshot 2026-12-07 114630" src="https://github.com/user-attachments/assets/f438c59b-7b9e-41f6-b1ed-73921779cf31" />


**Question 7**
---

From the following tables write a SQL query to find those orders where the order amount exists between 500 and 2000. Return ord_no, purch_amt, cust_name, city.



```sql
SELECT o.ord_no,
       o.purch_amt,
       c.cust_name,
       c.city
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1092" height="325" alt="Screenshot 2026-12-07 114636" src="https://github.com/user-attachments/assets/0ba700a3-981c-40db-b3c8-6ce68b2a6b1c" />


**Question 8**
---

Write the SQL query that achieves the selection of the first name from the "patients" table (aliased as "patient_name") and the specialization from the "doctors" table (aliased as "Doctor_specialization"), with an inner join on the "doctor_id" column and a condition filtering for patients admitted between '2024-01-01' and '2024-01-31'.



```sql
SELECT p.first_name AS patient_name,
       d.specialization AS Doctor_specialization
FROM patients p
INNER JOIN doctors d
ON p.doctor_id = d.doctor_id
WHERE p.admission_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**

<img width="583" height="260" alt="Screenshot 2026-12-07 114641" src="https://github.com/user-attachments/assets/66ceb0a4-8bf2-407f-b18e-ba9eac96e26a" />


**Question 9**
---

Write a SQL statement to join the tables salesman, customer and orders so that the same column of each table appears once and only the relational rows are returned. 


```sql
SELECT o.ord_no,
       o.purch_amt,
       o.ord_date,
       c.cust_name,
       c.city AS customer_city,
       c.grade,
       s.name AS salesman_name,
       s.city AS salesman_city,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;```

```

**Output:**

<img width="1510" height="658" alt="Screenshot 2026-12-07 114658" src="https://github.com/user-attachments/assets/f37dc9d8-ccc7-4337-8151-854706d2da84" />


**Question 10**
---

Write the SQL query that achieves the selection of the first name from the "patients" table, with an inner join on the "patient_id" column and a condition filtering for surgeries with a surgery date of '2024-01-15'.:

```sql
SELECT p.first_name
FROM patients p
INNER JOIN surgeries s
ON p.patient_id = s.patient_id
WHERE s.surgery_date = '2024-01-15';
```
**Output:**

<img width="373" height="302" alt="Screenshot 2026-12-07 114705" src="https://github.com/user-attachments/assets/13db908f-3266-45cf-ae8b-c970d7814d8b" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
