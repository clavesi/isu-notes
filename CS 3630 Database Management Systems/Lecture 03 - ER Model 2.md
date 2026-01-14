---
tags:
  - Notes
  - CS3630
---
# ER Model 2
The [[Lecture 02 - ER Model 1#^d9b878|two questions]] are fundamental—most descriptions in user requirements can be translated into
- E: There are a number of entities E with attributes $a_{1},\dots,a_{n}$
- R: Entity A has a relationship with entity B
However, there is usually more information, e.g.
- Every student must take at least on course
- A vehicle can be registered under only one driver
- A vehicle must be registered under one and only one driver
As such, we want to expand the basic form of ER to express __participation constraints__.
## Uni-Participation
Also called __key constraint__
- Each entity in an entity set can participate in at most one relationship in a relationship set
- Notation: u
- If there is no such constraint, then it is called _multi-participation_, denoted as m
![[uniparticipation.png]]A department can participate in relationship "manages" at most one time.
- Every department can have at most one manager, but does not have to.
## Total Participation
- Every entity in an entity set must participate in a relation set
- Notation: solid line
- If there is no such constraint, then it is called _partial-participation_, denoted as a dotted line.
![[totalparticipation.png]]
Every department must participate in relationship "manages"
- Every department must have at least one manager
## Uni and Total Participation
- Every entity in an entity set must participate in a relation set and participate only once
- Notation: u and solid line
![[uniandtotalparticipation.png]]
Every department must participate in relationship "manages" and only once
- Every department must have one and only one manager

_Side note_: There is no standard on notations. Different notations may be used by different books, tools, or companies. Uni/Multi could be represented arrow/no arrow respectively and Partial/Total by thin/thick line
## Problems
### Problem 1
Multiple entity sets participate in a same relationship set
![[problem1lecture3.png]]
### Problem 2
Entity set or attribute
![[problem2lecture3.png]]
### Problem 3
Contraints
![[problem3lecture3.png]]
## ISA ('is a')
If we declare A ISA B, every A entity is also considered to be a B entity
![[lecture3isa.png]]
Reasons to use ISA:
- To add attributes specific to a subclass
- To identify entities that participate in a relationship

__Overlap constraints__:
- Can Joe be an Hourly_Emps as well as a Contract_Emps entity? (Allowed/Disallowed)
	- Default value: no overlap
	- Otherwise, write Hourly_Emps OVERLAPS Contract_Emps

__Covering constraints__:
- Does every Employees entity also have to be an Hourly_Emps or Contract_Emps entity? (Yes/No)
	- Default value: no
	- Otherwise write Hourly_Emps and Contract_Emps COVER Employees
