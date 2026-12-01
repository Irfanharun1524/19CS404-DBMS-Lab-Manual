  # Experiment 3: DML Commands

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
<img width="1032" height="158" alt="Screenshot 2026-12-01 142450" src="https://github.com/user-attachments/assets/152958ac-c14d-46eb-a311-b394fbdf2aa3" />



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

<img width="1510" height="366" alt="Screenshot 2026-12-01 142601" src="https://github.com/user-attachments/assets/c9287db4-c984-4c34-9848-f75250326ede" />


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

<img width="1653" height="205" alt="Screenshot 2026-12-01 142659" src="https://github.com/user-attachments/assets/6be29bbb-18bc-4b34-a4bc-8f6d7583d24b" />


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

<img width="1558" height="125" alt="Screenshot 2026-12-01 142808" src="https://github.com/user-attachments/assets/5201591e-461f-4fdd-b5a3-9fa8b6b85b40" />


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

<img width="1595" height="160" alt="Screenshot 2026-12-01 142918" src="https://github.com/user-attachments/assets/a3e79e43-afaf-4286-a48d-6d34de46e26c" />


**Question 6**
---
-- 
Write a SQL query to delete a doctor from Doctors table whos specialization is 'Cardiology'



```sql
DELETE FROM Doctors
WHERE specialization = 'Cardiology';
```

**Output:**

<img width="1332" height="321" alt="Screenshot 2026-12-01 142958" src="https://github.com/user-attachments/assets/39824e3a-ce2d-4903-89c9-eac0b253bab5" />


**Question 7**
---
-- 
Write a SQL query to Delete customers from 'customer' table where 'OPENING_AMT' is between 4000 and 6000.

```sql
DELETE FROM customer
WHERE OPENING_AMT BETWEEN 4000 AND 6000;
```

**Output:**

<img width="1437" height="236" alt="Screenshot 2026-12-01 144003" src="https://github.com/user-attachments/assets/cc566b0e-6c2b-4859-81e8-f17bdfb91bac" />



**Question 8**
---
-- 
Write a SQL query to Delete All Doctors with a NULL Specialization



```sql
DELETE FROM Doctors
WHERE specialization IS NULL;
```

**Output:**

<img width="717" height="532" alt="Screenshot 2026-12-01 143750" src="https://github.com/user-attachments/assets/ea19578a-a94c-415b-a823-3d6a1d1a1b63" />


**Question 9**
---
-- 
Write a SQL query to Delete All Doctors whose ID ranges from 2 to 4.



```sql
DELETE FROM Doctors
WHERE doctor_id BETWEEN 2 AND 4;
```

**Output:**
<img width="955" height="592" alt="Screenshot 2026-12-01 143547" src="https://github.com/user-attachments/assets/68f93d9b-45c1-4985-be38-0cf108a3a9b2" />



**Question 10**
---
-- 
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is not equal to 3.



```sql
DELETE FROM customer
WHERE GRADE != 3;
```

**Output:**

<img width="383" height="266" alt="Screenshot 2026-12-01 143706" src="https://github.com/user-attachments/assets/6f8af247-b5cc-4dfa-beff-ee57ee8432a3" />



## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
