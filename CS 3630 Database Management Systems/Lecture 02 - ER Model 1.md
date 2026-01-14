---
tags:
  - Notes
  - CS3630
---
# ER Model 1
## Database Design
A database is a collection of data that represents some aspects of the real world—"miniworld". What data do we store?
- Database design starts from understanding user requirements and requires communication

## Entity-Relationship (ER) model
The ER is a high-level conceptual data model. Whatever we do, we want to answer two questions
1. What __entities__ does this miniworld have?
2. What __relationships__ exist among these entities?

An __entity__ is a uniquely identifiable object that exists on its own.
- It has __attributes__
- An attribute is a __key attribute__ if its values are distinct for each individual entity
	- There may be multiple key attributes
- Similar entities (having same attributes) form an __entity set__
![[entitynotation.png]]

A __relationship__ is an association among two or more entities and a __relationship set__ is a collection of similar relationships.
![[relationshipset.png]]

1. Every record tells a piece of information in a certain format
2. If you want something to be stored in the database, you must describe in the format
3. If a piece of information cannot be described with the format, it cannot be stored in the database
![[recordformat.png]]

Two entity sets may have multiple relationships
![[entityset-multirelationship.png]]

Entities in a same set can participate in some relationship
![[sameset-somerelationship.png]]

More than two entity sets may participate in the same relationship set
![[multirelationshipset.png]]

## Recap
So far, we only have two notations E and R, but they are very powerful in describing a world. When designing a database, think about these two questions and answer in corresponding grammars ^d9b878
1. What entities it has
2. What relationships exist among these entities

Example: A database for university
1. E: Faculty, students, courses, buildings, vehicles, research projects, departments, parking lots
2. R: A faculty teaches some students enrolled in a course in a certain building