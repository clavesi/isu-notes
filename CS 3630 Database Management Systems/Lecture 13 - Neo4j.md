---
tags:
  - Notes
  - CS3630
---
# Neo4j Graph DBMS
In relational DBMS, we store everything in a table.
- Entity sets are stored in table where attributes are columns and values/data are rows.
- Similarly for relationship set, attributes are stored as columns and values/data are rows.
Key constraints are enforced using Primary, Candidate, and Foreign keys

A __graph DBMS__ instead stores everything in a graph, which is a collection of nodes and directed edges.
- Each node represents an entity
- Each edge represents a relationship
- Each node (and edge) can have one or more labels, where nodes (and edges) with a same label belong to a same set (like a table)

| RDBMS            | Graph DBMS                |
| ---------------- | ------------------------- |
| Tables           | Graphs                    |
| Entity Set       | Nodes                     |
| Relationship Set | Edges                     |
| Columns and Data | Key value pair properties |
| Key Constraints  | Constraints/Edges         |
| Join tables      | Graph Traversal           |
In this class, we will use Neo4j as our graph DBMS.
Instead of SQL, which is useful for structured data and relational queries, Neo4j uses _Cypher Query Language_ for data retrieval.
Here, we'll show the difference in the CRUD operations between SQL and CQL.

CREATE
```sql
INSERT INTO students (sid, name, age) VALUES (1, 'Alice', 30);
```
```cql
CREATE (n:students {sid:1, name:'Alice', age:30})
```

READ
```sql
SELECT * FROM students WHERE Name = 'Alice';
```
```cql
MATCH (n:students {name:'Alice'}) RETURN n
```

UPDATE
```sql
UPDATE students SET age=31 WHERE name='Alice';
```
```cql
MATCH (s:students {name:'Alice'}) SET s.age=29
```

DELETE
```sql
DELETE FROM students WHERE name='Alice';
```
```cql
MATCH (s:students {name:'Alice'}) DELETE s
```

Relationships in Neo4j are explicitly defined between nodes. To create one
```cql
MATCH (s:student {sid:100}), (c:course {number:'CSE101'})

CREATE (s)-[:register {regtime:date('2025-01-15'), grade:'A'}]->(c);
```
This creates a register relationship between students and course.