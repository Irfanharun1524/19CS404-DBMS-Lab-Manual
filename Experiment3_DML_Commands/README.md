## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
-- 
Write a SQL statement to Update the hire_date of employees in department 50 to 2024-01-24.


Employees table


---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id




```sql
UPDATE employees
SET hire_date = '2024-01-24'
WHERE department_id = 50;  
```

**Output:**

<img width="1032" height="151" alt="Screenshot 2026-12-01 145533" src="https://github.com/user-attachments/assets/ada66702-b880-4e6d-a0e3-42fb8a88ae54" />


**Question 2**
---
-- 
Write a SQL statement to Increase the salary by 500 and email as 'updated' for employees with job ID 'SA_REP' and commission percentage greater than 0.15


Employees table


---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id




```sql
UPDATE employees
SET salary = salary + 500,
    email = 'updated'
WHERE job_id = 'SA_REP'
AND commission_pct > 0.15;
```

**Output:**


<img width="1652" height="402" alt="Screenshot 2026-12-01 145917" src="https://github.com/user-attachments/assets/b7b17026-0843-4097-b61b-e54d5a927e95" />



**Question 3**
---
-- 
Write a SQL statement to Update the address to '58 Lakeview, Magnolia' where supplier ID is 5 in the suppliers table.


Suppliers Table 


name               type
-----------------  ---------------
supplier_id        INT
supplier_name      VARCHAR(100)
contact_person     VARCHAR(100)
phone_number       VARCHAR(20)
email              VARCHAR(100)
address            VARCHAR(250)




```sql
UPDATE suppliers
SET address = '58 Lakeview, Magnolia'
WHERE supplier_id = 5;
```

**Output:**

<img width="1706" height="207" alt="Screenshot 2026-12-01 150010" src="https://github.com/user-attachments/assets/f0b6c569-d5c0-48d4-ac2e-3f900ed57c6b" />



**Question 4**
---
-- 
Write a SQL statement to change salary of employee to 8000 whose Employee ID is 105, if the existing salary is less than 5000.


Employees table


---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id




```sql
UPDATE employees
SET salary = 8000
WHERE employee_id = 105
AND salary < 5000;
```

**Output:**

<img width="1630" height="135" alt="Screenshot 2026-12-01 150249" src="https://github.com/user-attachments/assets/b787c354-5c15-4f2e-94f6-0a6a25596288" />

**Question 5**
---
-- 
Change the supplier name to upper case where contact person contains ' Singh' in suppliers table.


name               type
-----------------  ---------------
supplier_id        INT
supplier_name      VARCHAR(100)
contact_person     VARCHAR(100)
phone_number       VARCHAR(20)
email              VARCHAR(100)
address            VARCHAR(250)




```sql
UPDATE suppliers
SET supplier_name = UPPER(supplier_name)
WHERE contact_person LIKE '%Singh%';
```

**Output:**

<img width="1663" height="162" alt="Screenshot 2026-12-01 150328" src="https://github.com/user-attachments/assets/e81f946c-b267-47d1-8e24-8aafaf850491" />


**Question 6**
---
--  
Write a SQL query to delete a doctor from Doctors table whos specialization is 'Cardiology'



```sql
DELETE FROM Doctors
WHERE specialization = 'Cardiology';
```

**Output:**

<img width="1333" height="306" alt="Screenshot 2026-12-01 150352" src="https://github.com/user-attachments/assets/3fdfb3de-941d-4097-9127-00bda99c200d" />


**Question 7**
---
-- 
Write a SQL query to Delete customers from 'customer' table where 'OPENING_AMT' is between 4000 and 6000.



```sql
DELETE FROM customer
WHERE OPENING_AMT BETWEEN 4000 AND 6000;
```

**Output:**

<img width="1625" height="272" alt="Screenshot 2026-12-01 150445" src="https://github.com/user-attachments/assets/1d3c1d7c-0ac4-4486-b1cc-ad2220bea36c" />


**Question 8**
---
-- 
Write a SQL query to Delete All Doctors with a NULL Specialization



```sql
DELETE FROM Doctors
WHERE specialization IS NULL;
```

**Output:**

<img width="705" height="530" alt="Screenshot 2026-12-01 150509" src="https://github.com/user-attachments/assets/def7c654-f16a-464b-880a-c3bb11e33bc3" />


**Question 9**
---
--
Write a SQL query to Delete All Doctors whose ID ranges from 2 to 4.



```sql
DELETE FROM Doctors
WHERE doctor_id BETWEEN 2 AND 4;
```

**Output:**

<img width="1123" height="701" alt="Screenshot 2026-12-01 150531" src="https://github.com/user-attachments/assets/51f59812-561d-4bd9-84c9-e1a4a9773a39" />


**Question 10**
---
-- 
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is not equal to 3.



```sql
DELETE FROM customer
WHERE GRADE != 3;<img width="1032" height="151" alt="Screenshot 2026-12-01 145533" src="https://github.com/user-attachments/assets/9208af82-ffdf-499a-b3c9-f812c36e992a" />

```

**Output:**

<img width="605" height="420" alt="Screenshot 2026-12-01 150550" src="https://github.com/user-attachments/assets/f49138d5-5ed2-4eff-872a-be5be595929a" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
