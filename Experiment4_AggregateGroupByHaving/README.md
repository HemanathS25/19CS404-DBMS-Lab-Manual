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
<img width="905" height="522" alt="{3A3072D6-FB48-4F84-BA00-9B8AC6A553A4}" src="https://github.com/user-attachments/assets/6caea12b-89e3-417d-ac34-147ac9f5a326" />


```sql
SELECT Specialty, COUNT(*) AS TotalDoctors
FROM Doctors
GROUP BY Specialty;
```

**Output:**

<img width="847" height="681" alt="{E08EF486-B646-41F3-8ED1-F086372C1BC2}" src="https://github.com/user-attachments/assets/b5251890-c525-4400-9e58-07913c09c3a5" />


**Question 2**
---
<img width="1064" height="500" alt="{85829D84-82A2-4854-8090-441319C9DDE2}" src="https://github.com/user-attachments/assets/ecc98117-efbb-4f3a-834a-9f2582243168" />


```sql
SELECT Specialty,
       AVG(CAST(strftime('%Y', '2024-05-15') AS INT)
           - CAST(strftime('%Y', DateofBirth) AS INT)
           - (strftime('%m-%d', '2024-05-15') < strftime('%m-%d', DateofBirth))) AS AvgAge
FROM Doctors
GROUP BY Specialty;
```

**Output:**

<img width="902" height="649" alt="567547862-da8e4cf9-d2c5-4e99-954c-134108b7e0d0" src="https://github.com/user-attachments/assets/5c30fa87-5159-4726-865b-91f21eab1518" />


**Question 3**
---
<img width="960" height="497" alt="{8C7F05E6-FDEA-4BFF-9F55-216A8E0A1A4B}" src="https://github.com/user-attachments/assets/cc7e3901-6899-43f9-8b19-e321b9220e6f" />


```sql
SELECT DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID;
```

**Output:**

<img width="753" height="649" alt="{94E7C94D-9BE4-404D-93ED-4A65F11EB37E}" src="https://github.com/user-attachments/assets/f70ac2f6-d0c1-4426-a558-47373d8ff5c8" />


**Question 4**
---
<img width="888" height="441" alt="{765121F7-0CA9-48FC-96E5-77BB33D80EF9}" src="https://github.com/user-attachments/assets/2511ca1c-f537-46e0-8f3d-de64821f087b" />


```sql
SELECT COUNT(*) AS COUNT
FROM customer
WHERE city = 'Noida';
```

**Output:**

<img width="411" height="355" alt="{129204F1-8F6E-4082-A15D-D12A39BCE2B8}" src="https://github.com/user-attachments/assets/1e4a9c06-e741-4f66-81d3-161030f12737" />


**Question 5**
---
<img width="755" height="430" alt="{85B6937B-542C-4400-BEC3-1C4FD3A959EA}" src="https://github.com/user-attachments/assets/727ee9c4-954d-4658-a1e6-39691c1e2f4d" />


```sql
SELECT name, email, LENGTH(email) AS min_email_length
FROM customer
ORDER BY LENGTH(email) ASC
LIMIT 1;
```

**Output:**

<img width="1015" height="292" alt="{AC8FC3B8-2913-4F0A-94D6-8077135C21CD}" src="https://github.com/user-attachments/assets/f5544647-4677-435d-8bc2-ef7a4e7a0085" />


**Question 6**
---
<img width="823" height="428" alt="{F483EEA8-81F2-4F21-9C79-EC39BBD99FC1}" src="https://github.com/user-attachments/assets/085c6d6a-d53a-4e2c-ba0d-7a1d932bdfc0" />


```sql
SELECT AVG(income) AS avg_income
FROM employee
WHERE name LIKE 'A%';
```

**Output:**

<img width="466" height="367" alt="{3BFEA0CF-E440-42B1-8F9D-A644AAD5C866}" src="https://github.com/user-attachments/assets/0604f227-c13b-4227-ab77-cf8d25646baf" />


**Question 7**
---
<img width="825" height="437" alt="{E47D2827-D8A5-40CE-942E-3DD129B74C3C}" src="https://github.com/user-attachments/assets/21475633-4277-4147-9aa7-0dda35297689" />


```sql
SELECT 
    AVG(LENGTH(email)) AS avg_email_length
FROM customer;
```

**Output:**

<img width="577" height="351" alt="{7FB9B644-1ED6-46B9-9BC9-2DA66F17AFD5}" src="https://github.com/user-attachments/assets/4774c306-c9a7-4cb2-967a-ee64a32ba627" />


**Question 8**
---
<img width="1233" height="476" alt="{32AD020C-77CA-47A1-B8F5-774FC8CEDE5D}" src="https://github.com/user-attachments/assets/568f809b-eac7-4c98-9836-4b035148d68f" />


```sql
SELECT
  jdate,
  MIN(workhour) AS "MIN(workhour)"
FROM
  employee1
GROUP BY
  jdate
HAVING
  MIN(workhour) < 10;
```

**Output:**

<img width="674" height="457" alt="{80F67E2B-EED5-45B9-B8A6-3976CC43D804}" src="https://github.com/user-attachments/assets/6b4f0fe9-5d40-48d2-aec1-5cd70282446d" />


**Question 9**
---
<img width="1237" height="423" alt="{6C26E39A-8591-414F-808A-D1E2D2E05942}" src="https://github.com/user-attachments/assets/9eac6260-8a06-47b6-bd53-f87805bcbd79" />


```sql
SELECT
    (age / 5) * 5 AS age_group,
    MIN(age)
FROM
    customer1
GROUP BY
    age_group
HAVING
    MIN(age) < 25;
```

**Output:**

<img width="672" height="354" alt="{E0AC2BC2-47F8-4429-91CC-9AC19AB3BA95}" src="https://github.com/user-attachments/assets/961b68da-8282-43c7-b369-954608368960" />


**Question 10**
---
<img width="1102" height="439" alt="{122B1890-3E5C-4F5A-ABD3-B74FAA50CAF5}" src="https://github.com/user-attachments/assets/5be0471a-589a-4816-821a-41ac6521d06f" />


```sql
SELECT address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary) > 5000;
```

**Output:**

<img width="596" height="465" alt="{7B704C89-5C22-4CD0-B310-A0350286C8D6}" src="https://github.com/user-attachments/assets/afcace1e-c352-4806-be8a-9a8d7afa80e4" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
