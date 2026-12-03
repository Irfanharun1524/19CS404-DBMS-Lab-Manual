# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- 
Write SQL query to extract the email domain from each patient's email address and count the number of patients with the same email domain.



```sql
SELECT SUBSTR(Email, INSTR(Email, '@') + 1) AS EmailDomain,
       COUNT(*) AS TotalPatients
FROM Patients
GROUP BY EmailDomain;
```

**Output:**



**Question 2**
---

How many prescriptions were written by each doctor?



```sql
SELECT DoctorID,
       COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**



**Question 3**
---

How many appointments are scheduled in each hour of the day?


Sample table:Appointments Table


name                              type
--------------------          ----------
AppointmentID               INTEGER
PatientID                         INTEGER
DoctorID                         INTEGER
AppointmentDateTime   DATETIME
Purpose                           TEXT
Status                              TEXT     




```sql
SELECT strftime('%H', AppointmentDateTime) AS HourOfDay,
       COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY HourOfDay
ORDER BY HourOfDay;
```

**Output:**



**Question 4**
---

Write a SQL query to find the average length of names for people living in Chennai?


Table: customer


name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER




```sql
SELECT AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city = 'Chennai';
```

**Output:**



**Question 5**
---

Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.


Sample table: orders


ord_no      purch_amt   ord_date    customer_id  salesman_id


----------  ----------  ----------  -----------  -----------


70001       150.5       2012-10-05  3005         5002


70009       270.65      2012-09-10  3001         5005


70002       65.26       2012-10-05  3002         5001




```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**



**Question 6**
---

Write a SQL query to find the total number of unique cities in the customer table?


Table: customer


name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER




```sql
SELECT COUNT(DISTINCT city) AS unique_cities
FROM customer;
```

**Output:**



**Question 7**
---

```sql



```


**Output:**

![Output7](output.png)

**Question 8**
---
-- Paste Question 8 here

```sql
-- Paste your SQL code below for Question 8
```

**Output:**

![Output8](output.png)

**Question 9**
---
-- Paste Question 9 here

```sql
-- Paste your SQL code below for Question 9
```

**Output:**

![Output9](output.png)

**Question 10**
---
-- Paste Question 10 here

```sql
-- Paste your SQL code below for Question 10
```

**Output:**

![Output10](output.png)


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
