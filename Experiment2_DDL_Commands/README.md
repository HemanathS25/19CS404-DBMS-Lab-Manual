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
<img width="1143" height="379" alt="{9A84A195-ED34-4D8E-BD0A-C54FCB821D9E}" src="https://github.com/user-attachments/assets/245f7d12-a939-4de8-8c5f-a3547e8ee469" />


```sql
CREATE TABLE Members (
    MemberID INTEGER,
    MemberName TEXT,
    JoinDate DATE
);
```

**Output:**

<img width="1255" height="417" alt="{244681A0-D845-441A-95D0-6E08CA517657}" src="https://github.com/user-attachments/assets/d6cf77a6-b513-4803-8969-a33807ccaac5" />


**Question 2**
---
<img width="1249" height="406" alt="{21F654E3-E48D-458D-A049-9C1414C44892}" src="https://github.com/user-attachments/assets/e182795d-e9ec-4f6a-b002-449709efce39" />


```sql
CREATE TABLE Invoices (
    InvoiceID INTEGER PRIMARY KEY,
    InvoiceDate DATE,
    Amount REAL CHECK (Amount > 0),
    DueDate DATE,
    OrderID INTEGER,
    CHECK (DueDate > InvoiceDate),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
```

**Output:**

<img width="1255" height="303" alt="{19C7A336-550E-4639-87B4-D6F603A5197C}" src="https://github.com/user-attachments/assets/c7a122a4-e97e-4de7-af81-8c8e52da793d" />

**Question 3**
---
<img width="1237" height="329" alt="{7293F24D-FF2C-4818-9420-FF0583B15DB4}" src="https://github.com/user-attachments/assets/5aedf7d0-b09a-4995-9d85-798948315fb0" />


```sql

CREATE TABLE Department (
    DepartmentID INTEGER PRIMARY KEY,
    DepartmentName TEXT NOT NULL UNIQUE,
    Location TEXT
);
```

**Output:**

<img width="1263" height="309" alt="{7C930A6F-4618-4F92-B0A2-6B9A33E62DC1}" src="https://github.com/user-attachments/assets/267944c3-5f3e-4cc8-b826-a4a2cca66204" />


**Question 4**
---
<img width="762" height="340" alt="{9A806036-3EC0-40E1-9E2E-440D49DB0381}" src="https://github.com/user-attachments/assets/0dabf1b9-4311-4c02-8b71-4b29b6e93e2d" />


```sql
INSERT INTO Employee (EmployeeID, Name, Department, Salary)
SELECT EmployeeID, Name, Department, Salary
FROM Former_employees;
```

**Output:**
<img width="1158" height="279" alt="{B819EA11-8ADD-43EE-A89F-817FF0B89E28}" src="https://github.com/user-attachments/assets/69665c4d-3327-4d7d-a69d-c3daf0ff8166" />


**Question 5**
---
<img width="1258" height="465" alt="{3E2E3650-DDA9-414C-83FA-14D4E1CE448F}" src="https://github.com/user-attachments/assets/eff32817-c15a-4c92-abc8-0c83cd22904e" />


```sql
ALTER TABLE Companies ADD COLUMN designation varchar(50);
ALTER TABLE Companies ADD COLUMN net_salary number;
```

**Output:**

<img width="1256" height="390" alt="{C417343D-FB56-4661-A66E-FFA7CEA23769}" src="https://github.com/user-attachments/assets/ad21855f-6da2-4d95-acfa-8f98a91202d5" />


**Question 6**
---
<img width="1159" height="451" alt="{08D04EED-1BC9-48F0-BA87-B572BA29826B}" src="https://github.com/user-attachments/assets/b8d4fc62-1ee9-4ed5-849a-1cc1d5c0b0c6" />


```sql
INSERT INTO Books (ISBN, Title, Author)
VALUES ('978-6655443321', 'Big Data Analytics', 'Karen Adams');
```

**Output:**

<img width="1247" height="332" alt="{936857C8-F48C-496C-8DF1-A0284C1977A7}" src="https://github.com/user-attachments/assets/28d97e16-f929-4a94-a1a4-4b0208d8e117" />


**Question 7**
---
<img width="1236" height="355" alt="{C89A6E29-DE06-4AE2-897E-4A34E53E53E2}" src="https://github.com/user-attachments/assets/f5683cbf-1259-4355-8d74-b1a83307835d" />

```sql
CREATE TABLE Orders (
    OrderID INTEGER PRIMARY KEY,
    OrderDate DATE NOT NULL,
    CustomerID INTEGER,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);
```

**Output:**

<img width="1251" height="324" alt="{C3370807-C803-482A-9CFD-8A517337D415}" src="https://github.com/user-attachments/assets/8d5d7089-97f8-468b-a13a-da9706758d43" />


**Question 8**
---
<img width="1252" height="374" alt="{D0BB933B-ED8C-4491-8ED9-4EA223833B51}" src="https://github.com/user-attachments/assets/8ec97227-1a3c-4161-b840-ba1ba34e6da6" />


```sql
CREATE TABLE Products (
    ProductID INTEGER PRIMARY KEY,
    ProductName TEXT NOT NULL UNIQUE,
    Price REAL CHECK (Price > 0),
    StockQuantity INTEGER CHECK (StockQuantity >= 0)
);
```

**Output:**

<img width="1268" height="345" alt="{361E3D3E-1C3D-4ED1-885A-ADFD47DAB9D4}" src="https://github.com/user-attachments/assets/16415130-65e2-4a8e-aadf-617e10d398e2" />


**Question 9**
---
<img width="1003" height="549" alt="{BD832EC4-A384-484E-A86C-C6AE21AA48D7}" src="https://github.com/user-attachments/assets/c110df56-9bc4-4328-ac9e-dfdb41b937e6" />


```sql
ALTER TABLE Student_details ADD COLUMN mobilenumber number;
```

**Output:**

<img width="1289" height="345" alt="{6FC2AFAB-CC91-4F13-BC69-81F48E48E1A9}" src="https://github.com/user-attachments/assets/50d66479-af0a-44cb-9b36-7e3457ca1966" />


**Question 10**
---
<img width="905" height="368" alt="{AC36ABD6-0AF7-4A2F-A7D8-3E2F163211F8}" src="https://github.com/user-attachments/assets/03b7c299-7ae8-404a-98ac-6e1b82cecb33" />


```sql
INSERT INTO Employee (EmployeeID, Name, Position, Department, Salary)
VALUES
    (2, 'John Smith', 'Developer', 'IT', 75000),
    (3, 'Anna Bell', 'Designer', 'Marketing', 68000);
```

**Output:**

<img width="1267" height="401" alt="{DE900366-3291-478F-8695-4F7219957B0B}" src="https://github.com/user-attachments/assets/f27e76b7-cebd-49c1-b6eb-2daa9159ba30" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
