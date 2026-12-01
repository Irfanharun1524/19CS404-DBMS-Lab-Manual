# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
-- 
Create a table named Bonuses with the following constraints:


BonusID as INTEGER should be the primary key.
EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
BonusAmount as REAL should be greater than 0.
BonusDate as DATE.
Reason as TEXT should not be NULL.



---SQL
```
CREATE TABLE Bonuses (
    BonusID INTEGER PRIMARY KEY,
    EmployeeID INTEGER,
    BonusAmount REAL CHECK (BonusAmount > 0),
    BonusDate DATE,
    Reason TEXT NOT NULL,
    FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
);
```

**Output:**

<img width="1503" height="116" alt="Screenshot 2026-12-01 083526" src="https://github.com/user-attachments/assets/9cf03475-35fe-47d8-b79b-bd4a98dbc926" />


**Question 2**
---
-- 
Create a table named Employees with the following constraints:


EmployeeID should be the primary key.
FirstName and LastName should be NOT NULL.
Email should be unique.
Salary should be greater than 0.
DepartmentID should be a foreign key referencing the Departments table.



---SQL
```
CREATE TABLE Employees(
    EmployeeID INTEGER PRIMARY KEY,
    FirstName NOT NULL,
    LastName NOT NULL,
    Email UNIQUE,
    Salary INTEGER CHECK (Salary > 0),
    DepartmentID INTEGER,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);
```

**Output:**

<img width="1140" height="205" alt="Screenshot 2026-12-01 083710" src="https://github.com/user-attachments/assets/2aedfc68-1d09-4094-a34d-4f77926b0fb6" />


**Question 3**
---
-- 
Write a SQL query to add a column named Date_of_birth as Date in the Student_details table

---SQL
```
ALTER TABLE Student_details
ADD COLUMN Date_of_birth Date;
```

**Output:**

<img width="1047" height="163" alt="Screenshot 2026-12-01 083817" src="https://github.com/user-attachments/assets/2e3c49ec-f3ed-49a1-ba5a-c883d722a22e" />

**Question 4**
---
-- 
Insert all students from Archived_students table into the Student_details table.


---SQL
```
INSERT INTO Student_details(RollNo,Name,Gender,Subject,MARKS)
SELECT RollNo, Name, Gender, Subject, MARKS
FROM Archived_students;
```

**Output:**


<img width="1637" height="208" alt="Screenshot 2026-12-01 083923" src="https://github.com/user-attachments/assets/6b29ff78-eb8f-46f4-9e41-d28ae2a4a93c" />

**Question 5**
---
-- 
Insert a customer with CustomerID 301, Name Michael Jordan, Address 123 Maple St, City Chicago, and ZipCode 60616 into the Customers table.


---SQL
```
INSERT INTO Customers (CustomerID, Name, Address, City, ZipCode) 
VALUES (301, 'Michael Jordan', '123 Maple St', 'Chicago', '60616');
```

**Output:**

<img width="1112" height="93" alt="Screenshot 2026-12-01 084011" src="https://github.com/user-attachments/assets/2aaad7e1-7871-457b-a8aa-46a0b956886f" />

**Question 6**
---
-- 
Create a table named Orders with the following columns:


OrderID as INTEGER
OrderDate as TEXT
CustomerID as INTEGE



---SQL
```
CREATE TABLE Orders(
    OrderID INTEGER,
    OrderDate TEXT,
    CustomerID INTEGER
);
```

**Output:**

<img width="1460" height="238" alt="Screenshot 2026-12-01 084050" src="https://github.com/user-attachments/assets/5fc246ee-5931-4726-90a7-dd2e5d3b07b1" />

**Question 7**
---
-- 
Insert the following employees into the Employee table:


EmployeeID  Name        Position    Department  Salary
----------  ----------  ----------  ----------  ----------
2           John Smith  Developer   IT          75000
3           Anna Bell   Designer    Marketing   68000



---SQL
```
INSERT INTO Employee (EmployeeID, Name, Position, Department, Salary) 
VALUES 
    (2, 'John Smith', 'Developer', 'IT', 75000),
    (3, 'Anna Bell', 'Designer', 'Marketing', 68000);

```

**Output:**

<img width="1508" height="217" alt="Screenshot 2026-12-01 084139" src="https://github.com/user-attachments/assets/cbab7ec1-e877-48cd-bbee-b5179350052a" />

**Question 8**
---
-- 
Create a table named Department with the following constraints:


DepartmentID as INTEGER should be the primary key.
DepartmentName as TEXT should be unique and not NULL.
Location as TEXT.



---SQL
```
CREATE TABLE Department(
    DepartmentID INTEGER PRIMARY KEY,
    DepartmentName TEXT UNIQUE NOT NULL,
    Location TEXT
);
```

**Output:**

<img width="1696" height="137" alt="Screenshot 2026-12-01 084227" src="https://github.com/user-attachments/assets/6b590be3-07b5-4aa5-9de2-dc094f085bfc" />

**Question 9**
---
-- 
Write an SQL Query to add the attributes designation, net_salary, and dob to the Companies table with the following data types:


designation as VARCHAR(50)
net_salary as NUMBER
dob as DATE



---SQL
```
ALTER TABLE Companies ADD COLUMN designation varchar(50);
ALTER TABLE Companies ADD COLUMN net_salary number;
ALTER TABLE Companies ADD COLUMN dob date;
```

**Output:**

<img width="1517" height="291" alt="Screenshot 2026-12-01 084301" src="https://github.com/user-attachments/assets/21c7229e-ee81-470b-b98c-7c8d27bf61fc" />

**Question 10**
---
--   
Create a table named Invoices with the following constraints:


InvoiceID as INTEGER should be the primary key.
InvoiceDate as DATE.
Amount as REAL should be greater than 0.
DueDate as DATE should be greater than the InvoiceDate.
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).



---SQL
```
CREATE TABLE Invoices (
    InvoiceID INTEGER PRIMARY KEY,
    InvoiceDate DATE,
    Amount REAL CHECK (Amount > 0),
    DueDate INTEGER CHECK (DueDate > InvoiceDate),
    OrderID INTEGER,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
```

**Output:**

<img width="1702" height="151" alt="Screenshot 2026-12-01 084348" src="https://github.com/user-attachments/assets/5c00a513-a30c-48ea-b036-e5e7f4916841" />


Module 1 SEB grades

<img width="973" height="52" alt="Screenshot 2026-12-01 084544" src="https://github.com/user-attachments/assets/0b391730-54a2-4a22-9116-1075dcfa23b5" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
