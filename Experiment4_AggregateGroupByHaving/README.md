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

Write a SQL query to find the shortest email address in the customer table?


Table: customer


name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER



```sql
SELECT name, email,
       LENGTH(email) AS min_email_length
FROM customer
ORDER BY LENGTH(email)
LIMIT 1;
```


**Output:**



**Question 8**
---

Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the average age for each group, and excludes groups where the average age is not less than 24.



```sql
SELECT (age / 5) * 5 AS age_group,
       AVG(age)
FROM customer1
GROUP BY age_group
HAVING AVG(age) < 24;
```

**Output:**



**Question 9**
---

Write a SQL query to identify the cities (addresses) where the average salary is greater than Rs. 5000, as per the "customer1" table.



```sql
SELECT address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary) > 5000;
```

**Output:**



**Question 10**
---

Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the minimum work hours for each date, and excludes dates where the minimum work hour is not less than 10.



```sql
SELECT jdate, MIN(workhour)
FROM employee1
GROUP BY jdate
HAVING MIN(workhour) < 10;
```

**Output:**




## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
