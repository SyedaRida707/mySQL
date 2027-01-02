
## What is a Database?

**Definition:** A database is an organized collection of data stored in one place, so we can easily save, find, update, and delete information.

### Easy Explanation (Roman Urdu)

Database aik digital place hoti hai jahan hum apna data store karte hain, bilkul us tarah jaise hum apni information registers ya notebooks mein likhte hain.

### Real-Life Example: University Students

Suppose a university has 3 students:

| ID | Name | Age | Course |
|---|---|---|---|
| 1 | Ali | 20 | BSCS |
| 2 | Sara | 19 | BSIT |
| 3 | Ahmed | 21 | BBA |

Ye students ka data database mein save ho sakta hai.

### Database Operations (CRUD)

**1. Create (Add New Student)**

Agar university mein aik new student join karta hai, to uska record database mein add kar sakte hain.

| ID | Name | Age | Course |
|---|---|---|---|
| 1 | Ali | 20 | BSCS |
| 2 | Sara | 19 | BSIT |
| 3 | Ahmed | 21 | BBA |
| 4 | Ayesha | 18 | BSCS |

**2. Read (Search Student)**

Ali ka record search kar sakte hain.

| ID | Name | Age | Course |
|---|---|---|---|
| 1 | Ali | 20 | BSCS |

**3. Update (Change Student Information)**

Sara ki age 19 se 20 update kar sakte hain.

| ID | Name | Age | Course |
|---|---|---|---|
| 2 | Sara | 20 | BSIT |

**4. Delete (Remove Student)**

Ahmed ka record database se delete kar sakte hain.

| ID | Name | Age | Course |
|---|---|---|---|
| 1 | Ali | 20 | BSCS |
| 2 | Sara | 19 | BSIT |

### Important Note
CRUD stands for:
- **C – Create:** Add new data.
- **R – Read:** Find or view data.
- **U – Update:** Change existing data.
- **D – Delete:** Remove data.

## Types of Databases
There are two main types of databases:

1. **SQL (Relational Database):** Stores data in tables (rows and columns) with relationships between tables.
2. **NoSQL (Non-Relational Database):** Stores data in flexible formats such as documents and key-value pairs.

## SQL vs NoSQL Database

### 1. What is SQL?

**Definition:** SQL (Structured Query Language) databases store data in tables (rows and columns) with a fixed structure.

**Easy Explanation (Roman Urdu):**

SQL database mein data tables ki form mein store hota hai, bilkul Excel sheet ki tarah. Har table mein rows aur columns hote hain.

**Example: MySQL**

| ID | Name | Age | Course |
|---|---|---|---|
| 1 | Ali | 20 | BSCS |
| 2 | Sara | 19 | BSIT |
| 3 | Ahmed | 21 | BBA |

**Popular SQL Databases:**

- MySQL
- PostgreSQL
- SQLite
- Microsoft SQL Server
- Oracle Database

### 2. What is NoSQL?

**Definition:** NoSQL databases store data in flexible formats instead of traditional relational tables.

**Easy Explanation (Roman Urdu):**

NoSQL database mein data sirf tables ki form mein store nahi hota. Ismein data documents, key-value pairs aur other formats mein bhi store ho sakta hai.

**Example: MongoDB**

```json
{
  "id": 1,
  "name": "Ali",
  "age": 20,
  "course": "BSCS"
}
```

## Important Notes

- **Relational Database:** SQL
- **Non-Relational Database:** NoSQL
- **MySQL:** Relational Database.
- **MongoDB:** Non-Relational Database.


## Create Database in MySQL Using SQL Queries

### 1. CREATE DATABASE

**Definition:** CREATE DATABASE command is used to create a new database in MySQL.

**Syntax:**

```sql
CREATE DATABASE database_name;
```

**Example:**

```sql
CREATE DATABASE University;
```

### 2. SHOW DATABASES

**Definition:** SHOW DATABASES command is used to display all available databases.

```sql
SHOW DATABASES;
```

### 3. USE DATABASE

**Definition:** USE command is used to select a database for working.

```sql
USE University;
```

### 4. DROP DATABASE

**Definition:** DROP DATABASE command is used to delete a database permanently.

```sql
DROP DATABASE University;
```

**Important Notes:**

- `CREATE DATABASE` → Creates a new database.
- `SHOW DATABASES` → Displays all databases.
- `USE` → Selects a database.
- `DROP DATABASE` → Deletes a database.



## MySQL Data Types

| Category | Data Type | Size / Range | Purpose | Example |
|---|---|---|---|---|
| Numeric | TINYINT | 1 Byte (-128 to 127) | Small numbers store karne ke liye | `1` |
| Numeric | SMALLINT | 2 Bytes (-32,768 to 32,767) | Medium-sized numbers store karne ke liye | `32000` |
| Numeric | INT | 4 Bytes (-2,147,483,648 to 2,147,483,647) | Normal whole numbers store karne ke liye | `101` |
| Numeric | BIGINT | 8 Bytes | Very large whole numbers store karne ke liye | `1234567890` |
| Numeric | DECIMAL(P,S) P = total digits, S = decimal digits| Up to 65 digits | Exact decimal values / money store karne ke liye | `12345.90` |
| Numeric | FLOAT | 4 Bytes | Approximate decimal values store karne ke liye | `123.45` |
| Numeric | DOUBLE | 8 Bytes | Higher precision approximate decimal values store karne ke liye | `12345.6789` |
| String / Text | CHAR(n) | Fixed length (0–255) | Fixed-length text store karne ke liye | `'Ali'` |
| String / Text | VARCHAR(n) | Variable length (0 to 65,535) | Names, emails aur short text store karne ke liye | `'Ahmed'` |
| String / Text | TEXT | Up to 65,535 bytes | Long text, notes aur descriptions store karne ke liye | `'My Notes'` |
| Date & Time | DATE | Format: YYYY-MM-DD (3 Bytes)| Sirf date store karne ke liye | `'2026-12-13'` |
| Date & Time | TIME | Format: HH:MM:SS (3 Bytes) | Sirf time store karne ke liye | `'14:30:00'` |
| Date & Time | DATETIME | Format: YYYY-MM-DD HH:MM:SS (5 Bytes)  | Date aur time dono store karne ke liye | `'2026-12-13 14:30:00'` |
| Date & Time | TIMESTAMP | 4 Bytes (1970 to 2038) | Date aur time store karne ke liye, often automatic timestamps | `'2026-12-13 14:30:00'` |
| Boolean | BOOLEAN | Stored as TINYINT (1) | True / False values store karne ke liye | `0 (FALSE), 1 (TRUE)` |


## MySQL Constraints

**Definition:** Constraints are rules applied to table columns to control and validate the data stored in a database.

| Constraint | Description / Purpose | Example |
|---|---|---|
| NOT NULL | Prevents NULL values. | `username VARCHAR(50) NOT NULL` |
| UNIQUE | Ensures all values are unique. | `email VARCHAR(100) UNIQUE` |
| DEFAULT | Automatically assigns a default value if no value is provided. | `status VARCHAR(10) DEFAULT 'active'` |
| CHECK | Validates a condition before inserting or updating data. | `age INT CHECK (age >= 18)` |
| PRIMARY KEY | Uniquely identifies each record (row) in a table. | `user_id INT PRIMARY KEY` |
| AUTO_INCREMENT | Automatically increases numeric values for new records. | `user_id INT AUTO_INCREMENT` |
| FOREIGN KEY | Creates a relationship between two tables. | `FOREIGN KEY (role_id) REFERENCES Roles(role_id)` |

### Important Notes

- **NOT NULL:** Value cannot be empty (NULL).
- **UNIQUE:** Duplicate values are not allowed.
- **DEFAULT:** Sets a default value.
- **CHECK:** Applies a condition.
- **PRIMARY KEY:** Uniquely identifies each row.
- **AUTO_INCREMENT:** Automatically generates the next numeric value.
- **FOREIGN KEY:** Connects two tables using a related column.

## Create Table in MySQL
**Table:** A table in MYSQL is a collection of data arranged in rows and columns. 

**Definition:** CREATE TABLE command is used to create a new table inside a database.

**Example:**

```sql
USE University;

CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    course VARCHAR(50)
);
```

### 2. SHOW TABLES

**Definition:** Displays all tables available in the selected database.

```sql
SHOW TABLES;
```

### 3. DESCRIBE TABLE

**Definition:** Displays the structure of a table, including columns, data types and constraints.

```sql
DESCRIBE Students;
```

### 4. DROP TABLE

**Definition:** Deletes a table permanently from the database.

```sql
DROP TABLE Students;
```

### Important Notes

- `CREATE TABLE` → Creates a new table.
- `SHOW TABLES` → Displays all tables.
- `DESCRIBE` → Shows table structure.
- `DROP TABLE` → Deletes a table.


## Altering Tables in MySQL

**Definition:** ALTER TABLE command is used to modify the structure of an existing table.

### 1. ADD COLUMN

**Purpose:** Adds a new column to an existing table.

```sql
ALTER TABLE Students
ADD email VARCHAR(100);
```
- also Multiple columns can be added or dropped in a single ALTER TABLE query.

```sql
ALTER TABLE Students
ADD COLUMN email VARCHAR(100),
DROP COLUMN age,
```

- also we can add constraint into existing column.
```sql
ALTER TABLE students
ADD CONSTRAINT age CHECK (age >=18);
```
### 2. MODIFY COLUMN

**Purpose:** Changes the data type or size of an existing column.

```sql
ALTER TABLE Students
MODIFY name VARCHAR(100);
```

### 3. CHANGE COLUMN

**Purpose:** Renames a column and can also change its data type.

```sql
ALTER TABLE Students
CHANGE name student_name VARCHAR(100);
```

```sql
ALTER TABLE Students
CHANGE COLUMN name student_name VARCHAR(100);
```

Both commands work the same way in MySQL. The `COLUMN` keyword is optional with `CHANGE`.

### 4. RENAME COLUMN

**Purpose:** Changes only the column name.

```sql
ALTER TABLE Students
RENAME COLUMN student_name TO full_name;
```

### 5. DROP COLUMN

**Purpose:** Deletes a column from an existing table.

```sql
ALTER TABLE Students
DROP COLUMN email;
```

### 6. RENAME TABLE

**Purpose:** Changes the name of an existing table.

```sql
ALTER TABLE Students
RENAME TO University_Students;
```

### Important Notes

- `ADD` → Adds a new column.
- `MODIFY` → Changes column data type or size.
- `CHANGE` → Renames a column and can change its data type.
- `RENAME COLUMN` → Changes column name only.
- `DROP COLUMN` → Deletes a column.
- `RENAME TO` → Changes table name.


# Data Store in MySQL

## 1. What is INSERT INTO?

- `INSERT INTO` is used to store or insert new records (rows) into a table.
- `VALUES` specifies the data that we want to insert.

## 2. Syntax

```sql
INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);
```

## 3. Create a Table

```sql
CREATE TABLE Students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    age INT,
    course VARCHAR(50)
);
```

## 4. Insert a Single Record

```sql
INSERT INTO Students (name, age, course)
VALUES ('Ali', 20, 'BSCS');
```

## 5. Insert Multiple Records

We can insert multiple records using a single INSERT INTO statement.

```sql
INSERT INTO Students (name, age, course)
VALUES
('Ahmed', 21, 'BSCS'),
('Sara', 19, 'BBA'),
('Ayesha', 20, 'BSIT');
```

## 6. INSERT Without Column Names

We can insert data without specifying column names.

**Syntax:**

```sql
INSERT INTO table_name
VALUES (value1, value2, value3);
```

**Example:**

```sql
INSERT INTO Students
VALUES (5, 'Usman', 22, 'BSCS');
```

- Values must follow the exact order of table columns.
- We must provide a value for every column, unless a suitable default or `DEFAULT` value is used.

If we use an INSERT query without specifying column names, we must provide values for all columns in the correct order.

If a column has AUTO_INCREMENT, we can use NULL to let MySQL automatically generate its value.

- NULL → Can be used to generate an AUTO_INCREMENT value.

**Example:**

```sql
INSERT INTO Students
VALUES (NULL ,'rida', 21, 'BSCS');
```

## 7. INSERT with AUTO_INCREMENT

- `AUTO_INCREMENT` automatically generates a numeric ID.
- We don't need to provide the ID manually.
- MySQL assigns the next available value.

**Example:**

```sql
INSERT INTO Students (name, age, course)
VALUES ('Hassan', 21, 'BSCS');
```

## 8. Set DEFAULT Value Using ALTER TABLE

We can set a DEFAULT value even after creating a table using `ALTER TABLE`.


### 1. Set DEFAULT Value

```sql
ALTER TABLE Students
ALTER COLUMN age SET DEFAULT 18;
```

**Explanation:**
- `COLUMN` is optional, not mandatory.
- `ALTER TABLE` → Modifies an existing table.
- `ALTER COLUMN` → Modifies a column's properties.
- `SET DEFAULT 18` → Sets 18 as the default value for the age column.

### 2. Insert Using DEFAULT

We can use `DEFAULT` to insert a column's default value.

```sql
INSERT INTO Students (name, age, course)
VALUES ('Fatima', DEFAULT, 'BSCS');
```

**Result:**

| id | name | age | course |
|---|---|---|---|
| 1 | Fatima | 18 | BSCS |

MySQL automatically inserts 18 because it is the default value of the age column.

### 3. Remove DEFAULT Value

We can also remove a previously set default value.

```sql
ALTER TABLE Students
ALTER COLUMN age DROP DEFAULT;
```

### Remember

- `SET DEFAULT` → Sets a default value.
- `DROP DEFAULT` → Removes a default value.
- We can set or remove DEFAULT values even after creating a table using `ALTER TABLE`.

## 10. Important Points

- `INSERT INTO` adds new records to a table.
- `VALUES` provides the data to insert.
- Text values are written inside single quotes.
- Numeric values are usually written without quotes.
- Multiple records can be inserted in one query.
- `AUTO_INCREMENT` generates IDs automatically.
- Always match the values with their respective columns.

# DELETE, TRUNCATE, DROP & UPDATE in MySQL

## 1. DELETE ROW

`DELETE` is used to delete specific rows or all rows from a table.

### Delete a Specific Row

```sql
DELETE FROM Students
WHERE id = 1;
````

**Explanation:**

- `DELETE FROM` → Deletes data from a table.
- `WHERE` → Specifies which row to delete.
- `id = 1` → Deletes the row whose ID is 1.

### **Delete All Rows**

```
DELETE FROM Students;
```

This deletes all rows but keeps the table structure.

## **2. TRUNCATE TABLE**

`TRUNCATE` is used to delete all data from a table while keeping its structure.

```
TRUNCATE TABLE Students;
```

**Remember:**

- Deletes all rows.
- Keeps the table structure and columns.
- Resets AUTO_INCREMENT to its initial value in MySQL.

## **3. DROP TABLE**

`DROP TABLE` is used to delete the entire table, including its data and structure.

```
DROP TABLE Students;
```

**Remember:**

- Deletes all table data.
- Deletes the table structure.
- The table no longer exists.

## **4. UPDATE QUERY**

`UPDATE` is used to modify existing data in a table.

### **Update a Specific Row**

```
UPDATE Students
SET name = 'Rida'
WHERE id = 1;
```

**Explanation:**

- `UPDATE` → Specifies the table to update.
- `SET` → Specifies the new value.
- `WHERE` → Specifies which row to update.

### **Update Multiple Columns**

```
UPDATE Students
SET name = 'Rida', age = 21
WHERE id = 1;
```

### **Update All Rows**

```
UPDATE Students
SET age = 20;
```

This updates the age of every row because there is no WHERE condition.

## **Remember: Difference Between DELETE, TRUNCATE & DROP**

| Command  | Deletes Rows | Deletes Table Structure |
| -------- | ------------ | ----------------------- |
| DELETE   | Yes          | No                      |
| TRUNCATE | All rows     | No                      |
| DROP     | All rows     | Yes                     |

### **Important Notes**

- `DELETE` → Deletes specific rows or all rows.
- `TRUNCATE` → Deletes all table data.
- `DROP` → Deletes the entire table.
- `UPDATE` → Modifies existing data.
- Always use `WHERE` when you want to delete or update specific rows.

**Warning:** Without `WHERE`, DELETE and UPDATE affect all rows.

# Let's Practice MySQL

### 1. Create Database
- Create a database named `UniDB`.
- Switch to that database.

## Answer

```sql
CREATE DATABASE unidb;
USE unidb;
```


### 2. Create Table
Create a table named `Students` with the following columns:

- `student_id` → INT, PRIMARY KEY, AUTO_INCREMENT
- `name` → VARCHAR(50), NOT NULL
- `email` → VARCHAR(200), UNIQUE
- `age` → INT, CHECK (age >= 18)
- `course` → VARCHAR(50), DEFAULT 'BSCS'

## Answer
```sql
CREATE TABLE students(
student_id INT PRIMARY KEY AUTO_INCREMENT,
name VARCHAR(50) NOT NULL,
email VARCHAR(200) UNIQUE,
age INT CHECK (age >= 18),
course VARCHAR(50) DEFAULT 'BSCS'
);
```

### 3. Insert Records
- Insert a single record of a student with your own details.
- Insert multiple records of 3 students in a single query.

## Answer
```sql
-- 1. Insert using selected column names.
-- ID is AUTO_INCREMENT and course gets its DEFAULT value automatically.
INSERT INTO students(name, email, age)
VALUES ('RIDA', 'rida@gmail.com', 21);


-- 2. Insert using DEFAULT keyword explicitly.
-- ID is AUTO_INCREMENT and DEFAULT inserts the predefined course value.
INSERT INTO students(name, email, age, course)
VALUES ('SAHOON', 'sahoon@gmail.com', 21, DEFAULT);


-- 3. Insert without specifying column names.
-- We must provide values for all columns in the correct order.
-- NULL generates the AUTO_INCREMENT ID.
-- DEFAULT inserts the predefined course value.
INSERT INTO students
VALUES (NULL, 'ATRUBA', 'atruba@gmail.com', 22, DEFAULT);


-- 4. Insert Multiple Records in a Single Query.
-- We can insert multiple rows by separating each set of values with a comma.
-- This saves time because we don't need to write a separate INSERT query for every record.

INSERT INTO students(name, email, age)
VALUES ('MUQSIT', 'muqsit@gmail.com', 18),
       ('MUTIB', 'mutib@gmail.com', 18),
       ('MUHIB', 'muhib@gmail.com', 18);
```

### 4. Update Records
- Update the email of one student.
- Change the age of the student whose `student_id = 2` to `25`.

## Answer
```sql
UPDATE students
SET email = 'rida123@gmail.com'
WHERE student_id = 1;

UPDATE students
SET age = 25
WHERE student_id = 2;
```

### 5. Delete Records
- Delete the student whose `student_id = 1`.

## Answer
```sql
DELETE FROM students
WHERE student_id = 1;
```

# SELECT Query in MySQL

## What is SELECT Query?

- SELECT is used to retrieve (get and view) data from a table.
- It can display all columns or specific columns.
- We can filter, sort, and limit data using different clauses.

---

## 1. Select All Columns

- `*` means all columns.

```sql
SELECT * FROM students;
```

## 2. Select Specific Columns

- We can select only the columns we need.
```sql
SELECT name, email FROM students;
```

## 3. Column Alias (AS)

- AS is used to give a temporary name to a column in the result.
```sql
-- Give multiple columns aliases
SELECT name AS NAMES, email AS EMAILS FROM students;

-- Give a single column alias
SELECT name AS STUDENT_NAME FROM students;
```
- Here, name will appear as student_name in the result.
- It does not change the original column name in the table.

## 4. WHERE Clause

- WHERE is used to filter records based on a specific condition.
- It returns only those records that match the condition.
- WHERE can also be used with UPDATE and DELETE queries.
```sql
SELECT * FROM students
WHERE age = 21;
```

# SQL WHERE Clause Operators

## 1. WHERE Clause Operators – Comparison Operators

| Symbol / Keyword | Meaning / Use | Example |
|---|---|---|
| `=` | Equal to | `WHERE age = 18` |
| `<>` or `!=` | Not equal to | `WHERE age != 18` |
| `>` | Greater than | `WHERE age > 18` |
| `<` | Less than | `WHERE age < 20` |
| `>=` | Greater than or equal | `WHERE age >= 18` |
| `<=` | Less than or equal | `WHERE age <= 25` |
| `BETWEEN ... AND` | Range (includes starting and ending values) | `WHERE age BETWEEN 18 AND 25` |
| `IN` | Matches any value in the list | `WHERE age IN (18, 25)` |
| `NOT IN` | Excludes values in the list | `WHERE age NOT IN (18)` |
| `LIKE` | Pattern matching | `WHERE name LIKE 'S%'` |
| `NOT LIKE` | Does not match pattern | `WHERE name NOT LIKE 'a%'` |

### LIKE Operator Patterns
## Examples Using %

| Pattern | Meaning | Checking |
|---|---|---|
| `'S%'` | Starts with S | Checks from the left side (beginning). |
| `'%S'` | Ends with S | Checks from the right side (ending). |
| `'%S%'` | Contains S | Checks both sides and the middle (anywhere). |

**Note:** It doesn't matter whether we give letters in small or capital (depending on database collation).

## Examples Using _
- Each underscore (`_`) represents exactly one character.
- The number of underscores determines the number of character positions.

```sql
-- Names containing exactly 4 characters.
SELECT * FROM students
WHERE name LIKE '____';

-- Names containing exactly 5 characters.
SELECT * FROM students
WHERE name LIKE '_____';

-- Names starting with A and having exactly 4 characters.
SELECT * FROM students
WHERE name LIKE 'A___';

-- Names starting with A and having exactly 3 characters.
SELECT * FROM students
WHERE name LIKE 'A__';
```

### Understanding A___

| Pattern | Meaning |
|---|---|
| `A` | First character must be A. |
| `_` | Second character can be anything. |
| `_` | Third character can be anything. |
| `_` | Fourth character can be anything. |

**Total = 4 characters.**

Examples:

- `Aman` → Match
- `Arif` → Match
- `Ali` → No Match (only 3 characters)
- `Ahmed` → No Match (5 characters)

### Important Points

1. `%` represents zero or more characters.
2. `_` represents exactly one character.
3. `A%` means names starting with A, with any number of characters after A.
4. `%A` means names ending with A.
5. `%A%` means names containing A anywhere.
6. `A___` means names starting with A and having exactly 4 characters in total.

---

## 2. WHERE Clause Operators – Logical & NULL Operators

| Symbol / Keyword | Meaning / Use | Example |
|---|---|---|
| `AND` | Both conditions must be true | `WHERE location = 'Karachi' AND age > 18` |
| `OR` | Either condition can be true | `WHERE location = 'Karachi' OR age < 25` |
| `NOT` | Negates a condition | `WHERE NOT location = 'Karachi'` |
| `IS NULL` | Checks for NULL value | `WHERE location IS NULL` |
| `IS NOT NULL` | Checks for NOT NULL value | `WHERE location IS NOT NULL` |

---
# SQL Sorting, Limiting Results & String Functions

# 1. Sorting Data (ORDER BY)

`ORDER BY` is used to arrange data in ascending or descending order.

We can sort data by age, name, location, or any other column.

### A. Ascending Order (ASC)

- ASC means smallest to largest.
- It is the default sorting order.
- For text, it sorts A to Z.

**Example 1: Using ASC**

```sql
SELECT * FROM students
ORDER BY student_id ASC;
```
**Meaning:** Returns all records sorted by student_id from lowest to highest.

**Example 2: Without ASC**
```sql
SELECT * FROM students
ORDER BY age;
```
- Both queries produce the same sorting order because ASC is the default.

**Example 3: Sorting Text A to Z**
```sql
SELECT * FROM students
ORDER BY name ASC;
```
- Remember: Writing ASC is optional because it is the default sorting order.

### B. Descending Order (DESC)

- DESC means largest to smallest.
- For text, it sorts Z to A.

**Example:**

```sql
SELECT * FROM students
ORDER BY student_id DESC;
```

**Meaning:** Returns all records sorted by student_id from highest to lowest.

---

# 2. Limiting Results (LIMIT)

`LIMIT` is used to restrict the number of rows returned by a query.

It helps us fetch only the required number of records.

### Example 1: Get First 3 Records

```sql
SELECT * FROM department
LIMIT 3;
```

**Meaning:** Displays only the first 3 records.

### Example 2: Get Top 5 records by student_id

```sql
SELECT * FROM students
ORDER BY student_id DESC
LIMIT 5;
```

**Meaning:** Displays the 5 records with the highest student_id.

---

# 3. LIMIT With Start (OFFSET) and Count

`OFFSET` is used to skip a specific number of rows, while `LIMIT` specifies how many rows to fetch.

### Syntax

```sql
SELECT * FROM table_name
LIMIT offset, count;
```
### Example 1

```sql
SELECT * FROM department
LIMIT 0, 3;
```

**Meaning:** Skips 0 rows and fetches 3 rows (rows 1 to 3).

### Example 2

```sql
SELECT * FROM department
LIMIT 10, 10;
```

**Meaning:** Skips the first 10 rows and fetches the next 10 rows (rows 11 to 20).

---

Or:

```sql
SELECT * FROM table_name
LIMIT count OFFSET offset;
```
### Example 1

```sql
SELECT * FROM students
LIMIT 2 OFFSET 2;
```

- LIMIT 2 → Display 2 records.
- OFFSET 2 → Skip the first 2 records.

### Explanation

- **OFFSET:** Number of rows to skip.
- **COUNT:** Number of rows to fetch.
- **Start:** Uses zero-based indexing (0 = first row) means 0 row skip start 1 row.

```sql
--Same result using comma syntax.
SELECT * FROM students
LIMIT 2, 2;

-- Skip 2 records and display the next 2 records.
SELECT * FROM students
LIMIT 2 OFFSET 2;
```

# 4. LIMIT With Sorting

We can use `ORDER BY` and `LIMIT` together to get a specific number of sorted records.

### Syntax

```sql
SELECT * FROM table_name
ORDER BY column_name ASC | DESC
LIMIT count;
```

### Important Points

- ASC → Smallest to largest (default).
- DESC → Largest to smallest.

### Example

```sql
SELECT * FROM students
ORDER BY student_id DESC
LIMIT 4;
```

**Meaning:** Displays the top 4 records with the highest student_id.


# Let's Practice

### 1. Display Records Whose Names Start With 'N'.

```sql
SELECT * FROM students
WHERE name LIKE 'N%';
```

### 2. Display Records in Karachi With Age Greater Than 18.

```sql
SELECT * FROM students
WHERE location = 'karachi'
AND age > 18;
```

### 3. Display Records Located in lahore, karachi Using IN.

```sql
SELECT * FROM students
WHERE location IN ('lahore', 'karachi);
```

### 4. Display Top 3 Records With the Highest age.

```sql
SELECT * FROM students
ORDER BY age DESC
LIMIT 3;
```

# String Functions

String functions help manipulate and work with text data in SQL.

They are used to change text, combine strings, extract parts of strings, calculate string length, and remove extra spaces.

## String Functions Table

| Function | Definition | Example | Output |
|---|---|---|---|
| `UPPER()` | Converts text to uppercase | `SELECT UPPER(name) AS Capital FROM students;` | rida → RIDA |
| `LOWER()` | Converts text to lowercase | `SELECT LOWER(name) AS small FROM students;` | RIDA → rida |
| `CONCAT()` | Joins two or more strings | `SELECT CONCAT(name, '@', location) AS special_word FROM students;` | rida@karachi |
| `SUBSTRING()` | Extracts part of a string | `SELECT SUBSTRING(location,1,4) start_char FROM students;` | kara (from Karachi) |
| `LENGTH()` | Returns the length of a string in bytes | `SELECT LENGTH(location) AS length_location FROM students;` | Karachi → 7 |
| `TRIM()` | Removes spaces from both ends | `SELECT TRIM(location) AS remove_space FROM students;` | Removes extra spaces |

## A. UPPER()

Converts lowercase letters into uppercase letters.

**Example:**

```sql
SELECT name, UPPER(name) AS capital
FROM students;
```

**Output:**

| name | capital |
|---|---|
| rida | RIDA |
| rahim | RAHIM |
| ranain | RANAIN |

## B. LOWER()

Converts uppercase letters into lowercase letters.

**Example:**

```sql
SELECT name, LOWER(name) AS small
FROM students;
```

**Output:**

| name | small |
|---|---|
| RIDA | rida |
| ATRUBA | atruba |
| MAMA | mama |

## C. CONCAT()

Joins two or more strings together.

**Example:**

```sql
SELECT name, location, CONCAT(name, '@', location) AS special_words
FROM students;
```

**Output:**

| name | location | special_words |
|---|---|---|
| rida | karachi | rida@karachi |
| atruba | dubai | atruba@dubai |

## D. SUBSTRING()

Extracts a specific part of a string.

**Syntax:**

```sql
SUBSTRING(string, start, length)
```

- String → Original text.
- Start → Starting position (1-based indexing).
- Length → Number of characters to extract.

**Example:**

```sql
SELECT location,
SUBSTRING(location, 1, 3) AS Short_Name
FROM students;
```

**Output:**

| location | Short_Name |
|---|---|
| New York | New |
| Chicago | Chi |
| Karachi | Kar |

## E. LENGTH()

Returns the length of a string in bytes.

**Example:**

```sql
SELECT name, LENGTH(name) AS Length_name
FROM students;
```

**Output:**

| name | Length_name |
|---|---|
| HR | 2 |
| IT | 2 |
| Sales | 5 |

## F. TRIM()

Removes extra spaces from the beginning and ending of a string.

**Example:**

```sql
SELECT TRIM(location) AS remove_space
FROM students;
```

**Meaning:** Removes unnecessary spaces from both sides of the location text.

---

# More String Function Examples

### 1. Convert Location Into Uppercase

```sql
SELECT *,
UPPER(location) AS locationUPPER
FROM students;
```

### 2. Convert Location Into Lowercase

```sql
SELECT *,
LOWER(location) AS locationLOWER
FROM students;
```

### 3. Combine Name and Location

```sql
SELECT CONCAT(name, '-', location) AS name_location
FROM students;
```

### 4. Extract First 4 Characters of Uppercase Location

```sql
SELECT SUBSTRING(UPPER(location), 1, 4) AS Short_Name
FROM students;
```

### 5. Find Name Length

```sql
SELECT name, LENGTH(name) AS Length_name
FROM students;
```

### 6. Update Names by Adding Spaces

```sql
UPDATE students
SET name = CONCAT(' ',name, ' ')
WHERE student_id IN (1, 2, 3, 4);
```

**Meaning:** Adds a space before and after the students name for the selected records.

### 7. Remove Extra Spaces From Names

```sql
SELECT TRIM(name) AS space_Remove
FROM students;
```

**Meaning:** Displays records names after removing spaces from both ends.

---

# 8. Important Points to Remember

| Keyword / Function | Purpose |
|---|---|
| `ORDER BY` | Sorts records |
| `ASC` | Smallest to largest / A to Z |
| `DESC` | Largest to smallest / Z to A |
| `LIMIT` | Restricts the number of records |
| `OFFSET` | Skips a specific number of records |
| `UPPER()` | Converts text to uppercase |
| `LOWER()` | Converts text to lowercase |
| `CONCAT()` | Joins strings |
| `SUBSTRING()` | Extracts part of a string |
| `LENGTH()` | Returns string length in bytes |
| `TRIM()` | Removes spaces from both ends |

# SQL Numeric Functions

Numeric functions are used to perform different calculations on numbers.

## 1. Numeric Functions

| Function | Definition | Example | Output |
|---|---|---|---|
| `ABS()` | Returns absolute value | `SELECT ABS(-25);` | 25 |
| `ROUND(x,y)` | Rounds number x to y decimal places | `SELECT ROUND(123.456,2);` | 123.46 |
| `FLOOR()` | Rounds down to nearest integer | `SELECT FLOOR(10.9);` | 10 |
| `CEIL()` / `CEILING()` | Rounds up to nearest integer | `SELECT CEIL(10.1);` | 11 |
| `MOD(x,y)` | Returns remainder of division x / y | `SELECT MOD(17,5);` | 2 |

### Numeric Function Examples

### UPDATE 

- we can update query because we use contraint in age so we delete it for the abs() example.

```sql
SHOW CREATE TABLE students;
```
Displays the complete table structure.

Example:

CONSTRAINT `students_chk_1` CHECK (`age` >= 0)

constraint name is different mine is 👇

students_chk_1 → Constraint name.

How to Remove a Constraint?

syntax
```sql
ALTER TABLE students
DROP CHECK constraint_name;
```

```sql
ALTER TABLE students
DROP CHECK students_chk_1;
```
DROP CHECK removes the CHECK constraint.

Replace students_chk_1 with the actual constraint name.

```sql
UPDATE students
SET age =  -22
WHERE student_id IN (1, 2, 3, 4);
```
**1. ABS()**

```sql
SELECT ABS(age) AS AGE FROM students;
```

Output: `22`

**2. ROUND()**

```sql
ALTER TABLE students
ADD per float;

update students
set per = 123.57
where student_id = 4;

SELECT ROUND(per,1) AS round_num FROM students where student_id = 4;
```

Output: `123.6`

**3. FLOOR()**

```sql
SELECT FLOOR(PER) AS NEAREST_NUM FROM students WHERE student_id = 4;
```

Output: `123`

**4. CEIL()**

```sql
SELECT CEIL(per) AS UP_NUM FROM students WHERE student_id = 4;
```

Output: `124`

**5. MOD()**

```sql
SELECT MOD(17, 5) AS remainder;
```

Output: `2`

---

# SQL Aggregate Functions

Aggregate functions perform calculations on multiple rows and return a single value.

## 2. Aggregate Functions

| Function | Definition | Example | Output (Department Table) |
|---|---|---|---|
| `COUNT()` | Counts number of records | `SELECT COUNT(*) AS RECORDS FROM students;` | 15 |
| `SUM()` | Calculates total of values | `SELECT SUM(age) AS SUM_age FROM students;` | 123 |
| `AVG()` | Finds average value | `SELECT AVG(age) AS avg_age FROM students;` | 22.5000 |
| `MAX()` | Finds maximum value | `SELECT MAX(age) AS MAX_age FROM students;` | 25 |
| `MIN()` | Finds minimum value | `SELECT MIN(age) AS MIN_age FROM students;` | 19 |

### Aggregate Function Examples

**1. COUNT()**

Counts the total number of records.

```sql
SELECT COUNT(*) AS RECORDS FROM students;
```

**2. SUM()**

Calculates the total age.

```sql
SELECT SUM(age) AS SUM_age FROM students;
```

**3. AVG()**

Calculates the average age.

```sql
SELECT AVG(age) AS avg_age FROM students;
```

**4. MAX()**

Finds the highest age.

```sql
SELECT MAX(age) AS MAX_age FROM students;
```

**5. MIN()**

Finds the lowest age.

```sql
SELECT MIN(age) AS MIN_age FROM students;
```

### Using COUNT(), SUM() and AVG() Together

```sql
SELECT
    COUNT(*) AS Counts,
    SUM(age) AS Total,
    SUM(age) / COUNT(*) AS AvgValue
FROM students;
```

### Using All Aggregate Functions Together

```sql
SELECT
    COUNT(*) AS Counts,
    SUM(age) AS Total,
    AVG(age) AS AvgValue,
    MAX(age) AS MaxValue,
    MIN(age) AS MinValue
FROM students;
```

---

# 3. GROUP BY

`GROUP BY` is used to group rows that have the same values so we can perform aggregate calculations on each group.

### Example 1: Total Age by Location

```sql
SELECT location, 
       SUM(age) AS Total_age
FROM students GROUP BY location;
```

**Meaning:** Groups records by location and calculates the total age of each location.

### Example 2: Count records by course

```sql
SELECT course, 
COUNT(*) AS students_count 
FROM students GROUP BY course;
```

**Meaning:** Counts the number of records in each course.

### Example 3: Minimum age by Location

```sql
SELECT location,
    MIN(age) AS MinData
FROM students GROUP BY location;
```

**Meaning:** Finds the minimum age for each location.

---

# 4. Important Points to Remember

| Function / Keyword | Purpose |
|---|---|
| `ABS()` | Returns absolute value |
| `ROUND()` | Rounds a number |
| `FLOOR()` | Rounds down |
| `CEIL()` | Rounds up |
| `MOD()` | Returns remainder |
| `COUNT()` | Counts records |
| `SUM()` | Calculates total |
| `AVG()` | Calculates average |
| `MAX()` | Finds maximum value |
| `MIN()` | Finds minimum value |
| `GROUP BY` | Groups rows with the same values |

# HAVING Clause in SQL

`HAVING` is used for conditions. It filters grouped records created by `GROUP BY` based on a condition.

- HAVING filters grouped records.
- It is used with `GROUP BY` to apply conditions.
- HAVING is generally used with aggregate functions.

## 1. Locations With More Than 2 RECORDS

```sql
SELECT location, COUNT(*) AS Record_Count
FROM students
GROUP BY location
HAVING COUNT(*) > 2;
```

**Meaning:** Displays locations that have more than 2 records.

## 2. Locations Where Minimum age Is Greater Than 18

```sql
SELECT location, MIN(age) AS MinAge
FROM students
GROUP BY location
HAVING MinAge > 18;
```

**Meaning:** Displays locations where the minimum records age is greater than 18.

---

# Let's Practice

## 1. Display the First 4 Letters of Each Records Name Along With the Full Name.

### Example Output

| name | ShortName |
|---|---|
| HR | HR |
| IT | IT |
| Sales | Sale |
| Marketing | Mark |
| Finance | Fina |
| Operations | Oper |
| R&D | R&D |

### SQL Query

```sql
SELECT name, SUBSTRING(name,1,4) AS short_name
FROM students;
```
---

## 2. Find the Remainder When Each Records age Is Divided by 2 Using a Numeric Function.

### Example Output

| name | age | Remainder |
|---|---:|---:|
| rida | 25 | 1 |
| raza | 22 | 0 |

### SQL Query

```sql
SELECT name, 
       age ,
       MOD(age,2) AS remainder
FROM students;
```
---

## 3. Find the Highest age records in Each Location.

### Example Output

| Location | Age |
|---|---:|
| karachi | 23 |
| lahore | 13 |


### SQL Query

```sql
SELECT location,
       MAX(age) AS Age
FROM students 
GROUP BY location;
```
---

## 4. Find the Lowest age records in Each Location.

### Example Output

| Location | minage |
|---|---:|
| karachi | 20 |
| lahore | 18 |

### SQL Query

```sql
SELECT location,
       MIN(age) AS minAge
FROM students 
GROUP BY location;
```
---

## 5. Display Locations Where the Maximum Records age Is Less Than 25.

### Example Output

| Location | Maxage |
|---|---:|
| karachi | 19 |
| lahore | 18 |


### SQL Query

```sql
SELECT location,
       MAX(age) AS Maxage
FROM students 
GROUP BY location
HAVING Maxage < 25;
```
# Primary Key

A Primary Key uniquely identifies each record in a table.

## Rules of Primary Key

1. Must be unique for each row.
2. Cannot be NULL.
3. Only one Primary Key is allowed per table (it can be Composite).

### Example: Create Department Table

    CREATE TABLE department (
        dept_id INT PRIMARY KEY,
        dept_name VARCHAR(50),
        location VARCHAR(50),
        budget INT
    );

### Explanation

- `dept_id` → Primary Key.
- `dept_name` → Department name.
- `location` → Department location.
- `budget` → Department budget.

### Important Points

- A Primary Key cannot contain duplicate or NULL values.
- Every table should have a Primary Key to identify records.
- A Composite Primary Key consists of two or more columns used together to uniquely identify a record.

---
# Composite Key in SQL

- A Composite Key, or Composite Primary Key, refers to cases where more than one column is used to specify the Primary Key of a table.

**Example**
```sql
CREATE TABLE student_courses (
    student_id INT,
    course_id INT,
    student_name VARCHAR(50),
    PRIMARY KEY (student_id, course_id)
);
```
Here: 

- student_id and course_id together form a Composite Primary Key.
  Unique combination not same id or same course id add.

- In such cases, all Foreign Keys will also need to include all the columns in the Composite Key.

**Example**
```sql
CREATE TABLE course_details (
    detail_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    marks INT,
    FOREIGN KEY (student_id, course_id)
    REFERENCES student_courses(student_id, course_id)
);
```
Explanation
- student_id and course_id are both Foreign Keys.
- Both columns reference the Composite Primary Key of student_courses.
- We must include both columns because the referenced Primary Key consists of two columns.

**Important Note:**

If a Composite Primary Key contains two columns, the Foreign Key referencing it must also contain both columns.

**Bas ek baat yaad rakho:**

Agar Parent Table ki Primary Key hai:

`PRIMARY KEY (student_id, course_id)`

Toh Child Table mein Foreign Key hogi:

`FOREIGN KEY (student_id, course_id)`

Dono columns reference karna zaroori hai. 😊

- Note that the columns that make up a Composite Key can be of different data types.

**Example**
```sql
CREATE TABLE example (
    student_id INT,
    course_code VARCHAR(10),
    PRIMARY KEY (student_id, course_code)
);
```





## Composite Primary Key

A Composite Primary Key consists of two or more columns used together to uniquely identify a record in a table.

### Example

Suppose we have a `student_courses` table:

| student_id | course_id | student_name |
|---|---|---|
| 1 | 101 | Ali |
| 1 | 102 | Ali |
| 2 | 101 | Sara |
| 2 | 102 | Sara |

### SQL Query

```sql
CREATE TABLE student_courses (
    student_id INT,
    course_id INT,
    student_name VARCHAR(50),
    PRIMARY KEY (student_id, course_id)
);
```

**Explanation**
- student_id → Identifies the student.
- course_id → Identifies the course.
- PRIMARY KEY (student_id, course_id) → Both columns work together to uniquely identify each record.

## Why Do We Use Composite Primary Key?

A Composite Primary Key is used when a single column cannot uniquely identify a record, so we combine two or more columns to make each record unique.

### Example

In a `student_courses` table:

- One student can enroll in multiple courses.
- One course can have multiple students.
- `student_id` alone cannot identify each enrollment.
- `course_id` alone cannot identify each enrollment.
- Therefore, we combine `student_id` and `course_id` to uniquely identify each enrollment.

**Reason:** We use a Composite Primary Key to uniquely identify records when one column is not enough.

**Remember**
- Single Primary Key: Uses one column to uniquely identify a record.
- Composite Primary Key: Uses two or more columns together to uniquely identify a record.

# Foreign Key

A Foreign Key is a column in one table that refers to the Primary Key of another table to link them together.

### Example: Create Employees Table

    CREATE TABLE employees (
        emp_id INT PRIMARY KEY,
        emp_name VARCHAR(50) NOT NULL,
        salary INT,
        dept_id INT,
        FOREIGN KEY (dept_id) REFERENCES department(dept_id)
    );

### Explanation

- `emp_id` → Primary Key of employees table.
- `emp_name` → Employee name.
- `salary` → Employee salary.
- `dept_id` → Foreign Key referencing the department table.

### Important Points

1. A Foreign Key creates a relationship between two tables.
2. It references a Primary Key or UNIQUE key of another table.
3. It helps maintain referential integrity.
4. A Foreign Key can contain duplicate values.
5. A Foreign Key can contain NULL values unless NOT NULL is specified.

## Difference Between Primary Key and Foreign Key

| Primary Key | Foreign Key |
|---|---|
| Uniquely identifies each record. | Links two tables together. |
| Cannot contain NULL values. | Can contain NULL values unless restricted. |
| Must contain unique values. | Can contain duplicate values. |
| Only one Primary Key constraint per table. | Multiple Foreign Keys can exist in a table. |
| Identifies records in its own table. | References a key in another or the same table. |

---

# JOIN

JOIN in SQL is used to combine data from two or more tables using a common column.

For example, we can combine the Employees table and Department table using `dept_id`.

## Types of JOIN

1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN

---

# 1. INNER JOIN

Returns only records with matching keys in both tables.

### Example

    SELECT
        e.emp_name,
        e.salary,
        d.dept_name,
        d.location
    FROM employees e
    INNER JOIN department d
    ON e.dept_id = d.dept_id;

### Meaning

- `employees e` → Employees table with alias e.
- `department d` → Department table with alias d.
- `ON` → Specifies the matching condition.
- `e.dept_id = d.dept_id` → Matches department IDs in both tables.

**Output:** Only employees whose department ID matches a department record are displayed.

### Another INNER JOIN Example

    SELECT
        e.emp_id,
        e.emp_name,
        e.salary,
        d.dept_id,
        d.dept_name,
        d.location
    FROM employees e
    INNER JOIN department d
    ON e.dept_id = d.dept_id
    ORDER BY e.emp_id;

---

# 2. LEFT JOIN

Returns all employees, including those without a matching department.

- Returns all records from the left table.
- Matching records from the right table are also displayed.
- Non-matching department information appears as NULL.

### Example

    SELECT
        e.emp_name,
        e.salary,
        d.dept_name,
        d.location
    FROM employees e
    LEFT JOIN department d
    ON e.dept_id = d.dept_id;

### Meaning

Displays all employees, whether they belong to a department or not.

**Remember:** LEFT JOIN returns all records from the left table (`employees`).

---

# 3. RIGHT JOIN

Returns all departments, including those without employees.

- Returns all records from the right table.
- Matching employee records are also displayed.
- Non-matching employee information appears as NULL.

### Example

    SELECT
        e.emp_name,
        e.salary,
        d.dept_name,
        d.location
    FROM employees e
    RIGHT JOIN department d
    ON e.dept_id = d.dept_id;

### Meaning

Displays all departments, whether they have employees or not.

**Remember:** RIGHT JOIN returns all records from the right table (`department`).

---

# Let's Practice

## 1. Find Employees Who Do Not Belong to Any Department

### SQL Query (Using LEFT JOIN)

    SELECT
        e.emp_name,
        e.salary
    FROM employees e
    LEFT JOIN department d
    ON e.dept_id = d.dept_id
    WHERE d.dept_id IS NULL;

### Meaning

Displays employees who do not have a matching department record.

### Another Query

    SELECT
        e.emp_name,
        e.salary
    FROM employees e
    WHERE e.dept_id IS NULL;

**Meaning:** Displays employees whose department ID is NULL.

**Note:** These two queries are slightly different:

- `WHERE d.dept_id IS NULL` finds employees without a matching department.
- `WHERE e.dept_id IS NULL` finds employees whose department ID itself is NULL.

---

# Important Points to Remember

| Topic | Purpose |
|---|---|
| Primary Key | Uniquely identifies each record. |
| Foreign Key | Creates a relationship between tables. |
| JOIN | Combines data from multiple tables. |
| INNER JOIN | Returns matching records from both tables. |
| LEFT JOIN | Returns all left table records and matching right table records. |
| RIGHT JOIN | Returns all right table records and matching left table records. |
| ON | Specifies the matching condition. |
| NULL | Represents a missing or unknown value. |
| ORDER BY | Sorts the query results. |

---

# JOIN Quick Comparison

| JOIN Type | What Does It Return? |
|---|---|
| INNER JOIN | Only matching records from both tables. |
| LEFT JOIN | All left table records + matching right table records. |
| RIGHT JOIN | All right table records + matching left table records. |