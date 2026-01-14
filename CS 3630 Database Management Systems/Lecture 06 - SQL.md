---
tags:
  - Notes
  - CS3630
---
# SQL
_SQL_ is a programming language used to store, process, and manipulate data stored in relational databases
- Relational databases have information stored in the form of tables—rows and columns with defined relationships between tables
- Supported by all relational database management systems—MySQL, Microsoft SQL Server, IBM DB2, Oracle Database, etc.

Some common commands
- Create
- Update
- Delete
- Select
- Insert
- Drop

Common data types
- `INT`: Integer - 4 bytes
- `CHAR(x)`: Fixed length character for exactly x bytes; padding with space when the string is shorter than x
- `VARCHAR(x)`: Variable length character of x bytes; maximum number of bytes is x
- `BLOB`: Binary large object data type; used for storing images, object code, binary files, etc.
- `TEXT`: Large textual data for storing text documents
- `FLOAT`: Single precision floating points - 4 bytes
- `DOUBLE`: Double precision floating point - 8 bytes
- `DECIMAL(M, D)`: M total number of digits with D decimal point digits
- `DATE`: Default date format is yyyy-mm-dd
- `TIME`: Format hh::mm::ss
- `DATETIME`: Both `DATE` and `TIME`

To create a table
```sql
CREATE TABLE Students (
	snum int,
	ssn int,
	name varchar(10),
	gender varchar(1),
	dob date,
	addr varchar(20),
	phone varchar(10),
	PRIMARY KEY (ssn)
);
```
And we can insert into the table like
```sql
INSERT INTO Students (snum, ssn, name, gender, dob, addr, phone)
VALUES
	(1001, 654651234, 'Randy', 'M', '2000-12-01', '301 E Hall', '5152700988'),
	(1002, 123097834, 'Victor', 'M', '2000/05/06', '270 W Hall', '5151234578'),
	(1003, 978012431, 'John', 'M', '1999/07/08', '201 W Hall', '5154132805'),
	(1004, 746897816, 'Seth', 'M', '1998/12/30', '199 N Hall', '5158891504'),
	(1005, 186032894, 'Nicole', 'F', '2001/04/01', '178 S Hall', '5158891155'),
	(1006, 534218752, 'Becky', 'F', '2001/05/16', '12 N Hall', '5157083698'),
	(1007, 432609519, 'Kevin', 'M', '2000/08/12', '75 E Hall', '5157082497');
```
And we can view the table schema and data by doing
```sql
DESCRIBE Students;

/* Select everything */
SELECT * FROM Students;

/* Select specific columns */
SELECT snum, name FROM Students;
```

The basic SQL query follows the format
```sql
SELECT DISTINCT target-list FROM relation-list WHERE qualification;
```
- target-list: a list of attributes of relations in a relation-list
- relation-list: a list of relation (table) names
- qualification: conditions, combined using `AND`, `OR`, and `NOT`
	- `SELECT DISTINCT target-list FROM relation-list WHERE condition1 AND condition2 AND condition3;`
	- `SELECT DISTINCT target-list FROM relation-list WHERE condition1 OR condition2 OR condition3;`
	- `SELECT DISTINCT target-list FROM relation-list WHERE NOT condition1;`
- `WHERE` is an optional keyword
- `DISTINCT` is an optional keyword indicating that the answer should not contain duplicates. By default, the duplicates are not eliminated
_Example queries_:
```sql
SELECT * FROM Students;
SELECT * FROM Students WHERE name='Emily';
SELECT * FROM Students WHERE NOT name='Emily';
SELECT COUNT(*) FROM Students WHERE NOT name='Emily';

SELECT name FROM Students;
SELECT snum, ssn FROM Students WHERE name='Emily' AND ssn='123456789';
SELECT snum, ssn FROM Students WHERE name='Emily' OR name='John';
```

To modify a row
```sql
UPDATE Students SET name='Scott' WHERE ssn=746897816;

UPDATE Students SET name='Scott'; /* Sets every row's name to Scott */
```

To delete rows
```sql
DELETE FROM Students WHERE name='Victor';

DELETE FROM Students WHERE snum>1005;

DELETE FROM Students; /* All rows are deleted */
```

There are aggregate operators and are used to perform something over a column
- `COUNT(*)`
- `COUNT([DISTINCT] A)`
- `SUM([DISTINCT] A)`
- `AVG([DISTINCT] A)`
- `MAX(A)`
- `MIN(A)`
```sql
/* Students S is an alias to reference the table */
SELECT COUNT(*) FROM Students; /* Returns number of rows */
SELECT MAX(S.dob) FROM Students S; /* Returns highest (most recent) dob */
SELECT COUNT(DISTINCT S.gender) FROM Students S; /* Returns how many distinct genders there are in the column */
```

`LIKE` is used in a `WHERE` clause to search for a specified pattern in a column.
```sql
/* The name, snum, and ssn of the students whose name contains letter n or N */
SELECT name, snum, ssn FROM Students WHERE name LIKE '%n%' or name LIKE '%N%';

/* The name, snum, and ssn of the students whose name does not contain hte letter n or N */
SELECT name, snum, ssn FROM Students WHERE name NOT LIKE '%n%' or name NOT LIKE '%N%';
```

To alter and drop a table
```sql
/* Add a column */
ALTER TABLE Students ADD email varchar(30);

/* Get rid of a column */
ALTER TABLE Students DROP COLUMN dob;

/* Change the type of a column (addr is currently varchar(20)) */
ALTER TABLE Students MODIFY COLUMN addr varchar(40);

DROP TABLE Students;
```

A foreign key is a field or collection of fields in one table that refers to the primary key(s) in other table(s). We can also utilize `UNIQUE` and `NOT NULL`
```sql
CREATE TABLE Employee (
	eid int,
	ename varchar(25),
	salary float,
	PRIMARY KEY(eid)
);

CREATE TABLE Department(
	did int,
	dname varchar(25) NOT NULL UNIQUE,
	budget float NOT NULL,
	managerid int,
	PRIMARY KEY(did),
	FOREIGN KEY (managerid) REFERENCES Employee(eid)
);

CREATE TABLE Works (
	eid int,
	did int,
	pct_time int NOT NULL,
	PRIMARY KEY (eid, did),
	FOREIGN KEY (eid) REFERENCES Employee(eid),
	FOREIGN KEY (did) REFERENCES Department(did)
);
```

If we want to delete or update, how do we handle referential integrity? SQL has 4 options:
- `NO ACTION`: Default and just means the delete/update is rejected
- `CASCADE` - also deletes all tuples that refer to the deleted tuple
- `SET NULL`/`SET DEFAULT` sets the foreign key value of referencing tuple to the default or NULL. Not all DBMS implement `SET DEFAULT`
```sql
CREATE TABLE Department (
	did int,
	dname varchar(25) NOT NULL UNIQUE,
	budget float NOT NULL,
	managerid int,
	PRIMARY KEY (did),
	FOREIGN KEY (managerid) REFERENCES Employee(eid) ON DELETE SET NULL
);

CREATE TABLE Department (
	did int,
	dname varchar(25) NOT NULL UNIQUE,
	budget float NOT NULL,
	managerid int,
	PRIMARY KEY (did),
	FOREIGN KEY (managerid) REFERENCES Employee(eid) ON DELETE CASCADE
)
```