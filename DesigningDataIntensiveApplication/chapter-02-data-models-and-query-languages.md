# Chapter 2: Data Models and Query Languages

**Book:** Designing Data-Intensive Applications (DDIA)

## 1. Data Models

- Define how data is structured, stored and queried.
- Influence application design and problem-solving.
- Each abstraction layer hides the complexity of the layer below.

### Data Model Layers

- Real World → Objects and APIs
- Application → JSON, Relational or Graph
- Database → Bytes
- Hardware → Electrical signals

## 2. Relational Model (SQL)

- Introduced by Edgar Codd in 1970.
- Organizes data into tables, rows and columns.
- Uses foreign keys to establish relationships.
- Suitable for structured and interconnected data.

## 3. NoSQL

### Reasons for Adoption

- Greater scalability.
- High write throughput.
- Flexible schemas.
- Specialized query operations.
- Open-source alternatives.

### Polyglot Persistence

Using different types of databases according to application requirements.

## 4. Object-Relational Impedance Mismatch

- Application code uses objects.
- Relational databases use tables, rows and columns.
- Translation between these models creates complexity.
- ORM frameworks reduce boilerplate but cannot completely eliminate the mismatch.

**Examples:** Hibernate, SQLAlchemy.

## 5. Document Model

- Stores related information together as a JSON-like document.
- Supports nested, tree-like structures.
- Provides better data locality.
- Reduces the need for multiple queries and joins.

**Examples:** MongoDB, CouchDB.

## 6. Relationships

### One-to-Many

One user can have multiple jobs or education records.

- **Relational Model:** Separate tables using foreign keys.
- **Document Model:** Embedded arrays within a document.

### Many-to-One and Many-to-Many

- IDs can reference shared entities.
- Reduces unnecessary data duplication.

## 7. Normalization

- Reduces data duplication.
- Stores shared information in one place.
- Prevents inconsistent updates.
- Improves maintainability.

## 8. Why Use IDs Instead of Plain Text?

- Avoids duplication.
- Maintains consistency.
- Simplifies updates.
- Improves standardized searching.
- IDs remain unchanged even when associated information changes.

## Key Takeaway

Choose a data model according to the application's requirements and access patterns, rather than assuming one database is always better.


## Are Document Databases Repeating History?

- **Hierarchical model (IBM IMS):** Stored data in a tree structure, similar to modern document databases.
- Supported one-to-many relationships but struggled with many-to-many relationships and joins.
- Developers had to duplicate data (denormalization) or manually resolve references.
- **Relational and network models** emerged to overcome these limitations.

### Key Takeaway
Modern document databases face relationship challenges similar to those encountered in the 1960s.


## Network Model (CODASYL)

- Extends the hierarchical model by allowing multiple parents.
- Supports many-to-one and many-to-many relationships.
- Uses pointers and predefined access paths to retrieve records.
- Efficient on limited hardware but difficult to query and maintain.
- Changing access paths requires rewriting application code.

### Key Takeaway
The network model supports flexible relationships but has inflexible querying.


### The Relational Model

- Stores data in tables (relations) containing rows (tuples).
- Allows flexible querying without complex access paths.
- Query optimizer automatically selects execution order and indexes.
- New indexes can be added without modifying existing queries.
- Makes application development and adding new features easier.
- A general-purpose query optimizer benefits all applications.

### Comparison to Document Databases

- Document databases store related data inside parent documents (nesting).
- Relational databases store related data in separate tables.
- Both use IDs to represent many-to-one and many-to-many relationships.
- SQL uses **foreign keys**, while document databases use **document references**.
- Both resolve references at read time, unlike CODASYL, which linked records at insert time.
### Relational vs. Document Databases Today

- Document databases offer flexible schemas, nested data, and better data locality.
- Relational databases provide better support for joins and complex relationships.
- The choice depends on the application's data model.

### Which Data Model Leads to Simpler Application Code?

- Document databases work well for tree-like, one-to-many relationships.
- Shredding splits document-like data into multiple relational tables.
- Deep nesting makes accessing individual items difficult.
- Denormalization reduces joins but makes data consistency harder.
- Application-level joins increase complexity and may reduce performance.
- Relational databases suit many-to-many relationships.
- Graph databases are natural for highly interconnected data.

## Schema Flexibility in the Document Model

- **Schema-on-read:** Structure is interpreted when data is read.
- **Schema-on-write:** Structure is enforced when data is written.
- **Schemaless:** Documents can have different fields, but application code still assumes an implicit schema.
- **Schema evolution:** Document databases allow new fields without immediately migrating existing documents.
- Schema-on-read resembles dynamic typing, while schema-on-write resembles static typing.

### Advantages of Schema-on-read
- Flexible for heterogeneous data.
- Handles changing external data.
- Reduces immediate migration requirements.

### Advantages of Schema-on-write
- Ensures data consistency.
- Enforces predictable structure.
- Simplifies data validation.

### Key Takeaway
Neither approach is universally better. The choice depends on application requirements and data structure.


