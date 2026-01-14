---
tags:
  - Notes
  - CS3630
---
# Orientation
A __database__ is a collection of _related_ data [Elmasri]
- Represents some aspects of real world—"miniworld" [Elmasri] or "enterprise" [Ramakrishnan]
- Can be of any size and of varying complexity
- May be generated and maintained manually or using computers

A __Database Management System (DBMS)__ is a software package designed to store and manage databases
- Relational: MySQL, DB2, Informix, Oracle, Microsoft Access, Microsoft SQL Server, FoxBase, Paradox
- Graph: Neo4j, RedisGraph
We will be using
- MySQL: Everything is stored as a relation/table
- Neo4j: Everything is stored as graphs

Why use a DBMS?
- Data is large, like extremely large, beyond the limitation of general-purpose operating systems
- Allow users to manipulate the data in a convenient way
- Index data for efficient data retrieval
- And a lot more

## Course Info
### Topic 1: Database Development
#### Database Design
What data to store? How do you describe it?
- Entity-Relationship (ER) model
- Graphic model
- Document
#### Implementation
How to store the data in tables?
- Mapping from ER-diagram to relations
How to manipulate the data?
- Create a table, insert/delete a record, search, etc
- SQL, JDBC, JavaServer pages
### Topic 2: Internal of DBMS
How to store a table?
- Storage management: page, record, table
What basic operators are needed and how to implement them?
- Select, join, etc
- Sorting, indexing, etc
How to support user queries?
- Relational algebra and query optimization
How to support concurrent execution?
- Transaction management
### Topic 3: Advanced (if time at end of course)
- Spatial databases
- Internet search
- Data mining
- etc