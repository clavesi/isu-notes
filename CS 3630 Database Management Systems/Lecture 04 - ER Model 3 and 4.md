---
tags:
  - Notes
  - CS3630
---
# ER Model 3 and 4
## Exercises
### Exercise 1
- A company has a number of employees. The attributes of EMPLOYEE include Employee_ID(identifier), Name, Address, and Birthdate.
- The company also has several projects. Attributes of PROJECT include Project_ID(identifier), Project_Name, and Start_Date.
- Each Employee may be assigned to one or more projects, or may not be assigned to a project.
- A project must have at least one employee assigned, and may have any number of employees assigned.
- An employee’s billing rate may vary by project, and the company wishes to record the applicable billing rate (Billing_Rate) for each employee when assigned to a particular project. 
### Exercise 2
- A university has a large number of courses in its catalog. Attributes of COURSE include Course_number(identifier), Course_name, and Units.
- Each course may have one or more different courses as prerequisites, or may have no prerequisites. Similarly, a particular course may be a prerequisite for any number of courses, or may not be prerequisite for any other course.
### Exercise 3
- There are a number of people, attributes of which include SSN, name, and gender.
- A person may have to do with another person, e.g., sharing common interests such as fishing, soccer, and so on.
	- Is this ER-diagram efficient to implement? How about searching of all persons who have to do with a given person?
	- An alternative solution: using each person’s id as a table name and let the table store the people s/he has to do with and the relationship.
		- Yet this is no longer an ER diagram
	- Another solution is Graph model (e.g., Neo4J)
### Exercise 4
- A hospital has a large number of registered physicians and patients.
- Attributes of PHYSICIAN include Physician_ID(identifier) and Specialty.
- Attributes of Patients include Patient_ID(identifier) and Patient_Name.
- Any patient who is admitted must have exactly one admitting physician. A physician may optionally admit any number of patients.
- Once admitted, a given patient must be treated by at least one physician. A particular physician may treat any number of patients, or may not treat any patients.
- Whenever a patient is treated by a physician, the hospital wishes to record the details of the treatment (Treatment_Detail). Components of Treatment_Detail include Date, Time, and Results. 
### Exercise 5
- A university has a number of people
	- attributes: SSN, name, address
- A person can be a faculty, a student, a staff
	- faculty attributes: rank, salary, research areas, grants
	- student attributes: first enrollment date, gpa
	- staff attributes: rank, salary, specialty
- A person must be either a faculty, a student, and/or a staff
	- A student can be a staff and vice versa
	- A faculty can be a student and vice versa
### Exercise 6
- Construct an E-R diagram for the instructor of the COMS DB course to record the following information.
	- The instructor has a number of students and a number of teaching assistants (TAs)
	- Each student has SSN, CName, and Email
	- Each TA has a TName and Email
	- Each student is assigned with one and only one TA as his/her primary TA
	- A TA may or may not have any student
	- The course has a number of tasks (e.g., homework, project, exam), each of which has a TaskName, DueDate, and Points
	- A student may take several tasks and each task must be graded by at least one TA. The date that a student submits a task and the points they receive must be recorded.
## Closing Remarks
ER design is _subjective_. There are often many ways to model a given scenario.

Analyzing alternatives can be tricky, especially for a large enterprise. Common choices include:
- Entity vs attribute, entity vs relationship, binary or $n$-ary relationship, whether or not to use ISA hierarchies.

ER diagrams can use different notations, but they use the same concept

Several software tools are available for creating ER diagrams: IBM Rational Rose, Microsoft Visio

_Question_: Is there anything that cannot be described by ER model?