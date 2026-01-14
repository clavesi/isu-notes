---
tags:
  - Notes
  - CS3630
---
# ER-Relation Mapping
A __relational database__ is a set of relations. A __relation__ is made up of two parts:
- _Schema_: specifies the name of a relation, plus name and type of each column
- _Instance_: a table with rows and columns
- Schema/Instance are similar to class/object
Think of a relation as as set of rows or tuples or records (i.e. all rows are distinct)

| sid   | name  | login      | age | gpa |
| ----- | ----- | ---------- | --- | --- |
| 53666 | Jones | jones@cs   | 18  | 3.4 |
| 53688 | Smith | smith@eecs | 18  | 3.2 |
| 54650 | Smith | smith@math | 19  | 3.8 |
This has a _cardinality_ of 3 and a _degree_ of 5. All rows are distinct.
## Integrity Constraints (ICs)
A __integrity constraint__ is a condition that must be true for _any_ instance of the database.
- They are specified when schemas are defined
- They are checked when relations are modified

A _legal_ instance of a relation is one that satisfies all specified ICs
- DBMS should now allow illegal instances
If the DBMS checks ICs, stored data is more faithful to real-world meaning
- No guarantee on data correctness, but helpful in avoiding data entry errors too

The two common types of ICs are:
- Primary Key Constraints (key)
- Referential Integrity Constraint (Foreign Key)
### Primary Key
A __key__ is a minimal set of the fields of a relation that can uniquely identify a tuple
- {SSN} is a key
- If there's >1 key for a relation, one of the keys is chosen (by DBA) to be the __primary key__. The other keys are called __candidate keys__.
The __superkey__ is a set of the fields of a relation that can uniquely identify a tuple
- {SSN, Name, Age} is a superkey
- A key must be a __superkey__ but not vice versa
### Foreign Key
A __foreign key__ is a set of fields in one relation that is used to "refer" to a tuple in another relation (and must correspond to the primary key of the second relation).
![[foreignkey.png]]
## The SQL Query Language
__Data Definition Language (DDL)__ enables the creation, deletion, and modification of definitions for tables and views and integrity constraint specification
__Data Manipulation Language (DML)__ allows users to query, insert, or to delete rows.

### Creating a Relation
To create a relation in SQL:
```mysql
CREATE TABLE Students
	(sid CHAR(20),
	name CHAR(20),
	login CHAR(20),
	age INTEGER,
	gpa REAL,
	PRIMARY KEY (sid))

CREATE TABLE Enrolled
	(sid CHAR(20),
	cid CHAR(20),
	grade CHAR(2)) 
```
Here, we create a `Students` relation. Observe that the type (domain) of each field is specified and enforced by the DBMS whenever tuples are added or modified.
The `Enrolled` table holds information about courses that students take.

We can have possibly many _candidate keys_ (specified using `UNIQUE`), one of which is chosen the primary key.
```mysql
-- A student can take a same course only once
CREATE TABLE Enrolled
	(sid CHAR(20),
	cid CHAR(20),
	grade CHAR(2),
	PRIMARY KEY (sid,cid)) 

/* Students can take only one course and no two students 
in a course receive the same grade */
CREATE TABLE Enrolled
	(sid CHAR(20),
	cid CHAR(20),
	grade CHAR(2),
	PRIMARY KEY (sid),
	UNIQUE (cid, grade)) 
```

To use foreign keys, such as only allowing students listed in `Students` to enroll
```mysql
CREATE TABLE Enrolled
	(sid CHAR(20),
	cid CHAR(20),
	grade CHAR(2),
	PRIMARY KEY (sid,cid),
	FOREIGN KEY (sid) REFERENCES Students (sid)) 
```
![[foreignkeystudentsenrolled.png]]

### Referential Integrity
What should be done if an `Enrolled` tuple with a non-existent student id is inserted? Reject it!
What should be done if a `Students` tuple is deleted?
- Not allowed if it appears in `Enrolled`
- Delete all `Enrolled` tuples that refer to it
- Set sid in `Enrolled` tuples that refer to it to a _default_ sid
- (In SQL, also: Set sid in `Enrolled` tuples that refer to it to a special value _null_, denoting it as unknown or inapplicable)
Similar if the primary key of `Students` tuple is updated

In SQL/92, there are 4 options on deleting and updating
- Default is _NO ACTION_ (delete/update is rejected)
- `CASCADE` (also delete all tuples that refer to the deleted tuple)
- `SET NULL`/`SET DEFAULT` (sets foreign key value of referencing tuple)
```mysql
CREATE TABLE Enrolled(
	sid CHAR(20),
	cid CHAR(20),
	grade CHAR(2),
	PRIMARY KEY (sid,cid),
	FOREIGN KEY (sid) REFERENCES Students ON DELETE CASCADE)

CREATE TABLE Enrolled(
	sid CHAR(20),
	cid CHAR(20),
	grade CHAR(2),
	PRIMARY KEY (sid,cid),
	FOREIGN KEY (sid) REFERENCES Students ON DELETE SET NULL)
```
### Destroying and Altering Relations
```mysql
DROP TABLE Students
```
Destroys the relation `Students`. The schema information and the tuples are deleted

```mysql
ALTER TABLE Students
	ADD firstYear integer
```
The schema of `Students` is altered by adding a new field and every tuple in the current instance is extended with a `NULL` value in the new field.

```mysql
ALTER TABLE Students
	drop column firstYear
```
Remove the field `firstYear`
### Adding and Deleting Rows
Inserting
```mysql
INSERT INTO Students (sid, name, login, age, gpa)
VALUS ('53688', 'Smith', 'smith@ee', 18, 3.2)
```

Delete all rows satisfying some conditions (e.g. name = Smith)
```mysql
DELETE FROM Students S WHERE S.name = 'Smith'
```
## Database Design: ER to Relational
For each regular entity set E in the ER diagram, create a relation R that includes all the simple attributes of E. Include only the simple component attributes of a composite attribute.
Choose one of the key attributes of E as the primary key of R. If the chosen key is composite, the simple attributes that form the key are taken together as the primary key of R.
![[basicemployeeer.png]]
becomes
```mysql
CREATE TABLE Employees
	(ssn CHAR(11),
	name CHAR(20),
	lot INTEGER,
	PRIMARY KEY (ssn))
```



To translate a relationship set to a relation, attributes of the relation must include:
- Keys for each participating entity set (as foreign keys)
	- This set of attributes forms a key for the relation
- All descriptive attributes
![[basicrelationer.png]]
becomes
```mysql
CREATE TABLE Works_In(
	ssn CHAR(11),
	did INTEGER,
	since DATE,
	PRIMARY KEY (ssn, did),
	FOREIGN KEY (ssn) REFERENCES Employees (ssn),
	FOREIGN KEY (did) REFERENCES Departments (did)
)
```



To translate a Uni-participation constraint, map relationship to a table.
![[basicrelationunier.png]]
becomes
```mysql
CREATE TABLE Manages(
	ssn CHAR(11),
	did INTEGER,
	since DATE,
	PRIMARY KEY (did),
	FOREIGN KEY (ssn) REFERENCES Employees (ssn),
	FOREIGN KEY (did) REFERENCES Departments (did)
)
```
Note that `did` is the key now! Here, we use separate tables for `Employees` and `Departments`.
Since each department has a unique manager, we could instead combine Manages and Departments so we get
```mysql
CREATE TABLE Dept(
	did INTEGER,
	dname CHAR(2),
	budget REAL,
	mgrssn CHAR(11),
	since DATE,
	PRIMARY KEY (did),
	FOREIGN KEY (mgrssn) REFERENCES EMPLOYEES (ssn)
)
```



To handle a total and uni-participation constraint
![[basicrelationtotalunier.png]]
```mysql
CREATE TABLE Dept(
	did INTEGER,
	dname CHAR(2),
	budget REAL,
	mgrssn CHAR(11) NOT NULL,
	since DATE,
	PRIMARY KEY (did),
	FOREIGN KEY (mgrssn) REFERENCES EMPLOYEES (ssn)
)
```
By specifying `NOT NULL`, `mgrssn` must have a value, thus satisfying the total participation constraint. This is a walk-around approach to support uni-total participation.



To translate a IS-A hierarchy to a relation
![[basicrelationisaer.png]]
There's the general approach to use 3 relations
- `Employees(ssn, name, lot)`
- `Hourly_Emps(ssn, hourly_wages, hours_worked)`
- `Contract_Emps(ssn, contractid)`
Such that
- Must delete `Hourly_Emps` row if referenced `Employees` row is deleted
- Queries involving all employees are easy
- Queries involving just `Hourly_Emps` require a join to get some attributes

Alternatively, you use just `Hourly_Emps` and `Contract_Emps`
- `Hourly_Emps(ssn, name, lot, hourly_wages, hours_worked)`
- `Contract_Emps(ssn, name, lot, contractid)`
Such that
- Each employee must be in one of these two subclasses
## Translation Overview
![[ertodatabasemodel.png]]