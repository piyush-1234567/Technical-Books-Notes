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

## Data Locality for Queries

- **Data locality:** Related data is stored together in a single document.
- **Advantage:** Faster retrieval of entire documents with fewer index lookups and disk seeks.
- **Disadvantage:** Retrieving small portions of large documents can be inefficient.
- **Updates:** Modifying a document may require rewriting the entire document.
- **Best practice:** Keep documents small and avoid frequent size-increasing updates.
- **Other models:** Relational and column-family databases can also support data locality.
## Convergence of Document and Relational Databases

- **Relational databases:** Support XML and JSON for indexing, querying, and modifying documents.
- **Document databases:** Support relational features such as joins and references.
- **Hybrid databases:** Combine document flexibility with relational querying capabilities.

### Key Takeaway
Both database models complement each other, and combining their strengths provides greater flexibility.

## Query Languages for Data

- **Imperative:** Specifies how to retrieve data step by step (e.g., JavaScript loops).
- **Declarative:** Specifies what data is required, not how to retrieve it (e.g., SQL).
- **Query optimizer:** Determines the most efficient execution method using indexes and joins.
- **Ordering:** SQL does not guarantee result order without `ORDER BY`.

### Advantages of Declarative Languages
- Shorter and easier to understand.
- Automatic performance optimization.
- Hides implementation details.
- Easier parallel execution across multiple cores and machines.

### Key Takeaway
Imperative focuses on **how**, while declarative focuses on **what**.

## Declarative Queries on the Web

- **Declarative approach:** CSS and XSL specify which elements to style without defining how.
- **Imperative approach:** JavaScript manually traverses and modifies DOM elements.
- **Automatic updates:** CSS automatically removes styles when the matching condition changes.
- **Performance:** Browsers can optimize declarative rules without changing application code.
- **Readability:** Declarative code is shorter, simpler, and more maintainable.

### Key Takeaway
Declarative approaches focus on **what to achieve**, while imperative approaches specify **how to achieve it**.

## MapReduce Querying

- **MapReduce:** A programming model for processing large datasets across multiple machines.
- **Map:** Processes each document and emits key-value pairs.
- **Reduce:** Combines values belonging to the same key.
- **Pure functions:** Have no side effects, allowing safe parallel execution and retries.
- **Limitation:** More complex to write and optimize than declarative queries.
- **Aggregation pipeline:** MongoDB’s declarative alternative to MapReduce, similar to SQL.

### Key Takeaway
MapReduce enables distributed data processing, but declarative queries are generally easier to write and optimize.

## Graph-like Data Models

- **Graph model:** Suitable for complex many-to-many relationships.
- **Vertices (nodes):** Represent entities such as people, cities, or web pages.
- **Edges:** Represent relationships between vertices.
- **Property graph:** Vertices and edges contain unique IDs and key-value properties.
- **Graph traversal:** Allows efficient exploration of incoming and outgoing relationships.
- **Flexibility:** New entities and relationships can easily be added.
- **Applications:** Social networks, recommendation systems, road networks and web graphs.
- **Query languages:** Cypher, SPARQL, Datalog and Gremlin.

### Key Takeaway
Graph databases are particularly useful when relationships between data are as important as the data itself.

## The Cypher Query Language

- **Cypher:** A declarative query language designed for Neo4j property graphs.
- **CREATE:** Creates nodes and relationships.
- **MATCH:** Finds specific patterns in a graph.
- **RETURN:** Returns the requested data.
- **Arrow notation:** `-[:WITHIN]->` represents a directed relationship.
- **Variable-length paths:** `*0..` traverses zero or more relationships.
- **Query optimizer:** Automatically selects an efficient execution strategy.

### Key Takeaway
Cypher specifies **what graph pattern to find**, while the database determines **how to find it**.

## Graph Queries in SQL

- **Graph in SQL:** Graph data can be stored and queried using relational tables.
- **Limitation:** Variable-length graph traversal requires complex SQL queries.
- **Recursive CTE:** `WITH RECURSIVE` enables traversal across multiple relationships.
- **Cypher:** Handles graph traversal more concisely than SQL.
- **Joins:** SQL requires multiple joins to find related nodes.

### Key Takeaway
Choose the data model based on application requirements. Graph databases are more natural for complex relationships.

## Graph Databases Compared to the Network Model

- **Schema flexibility:** CODASYL restricts relationships; graph databases allow any node to connect to another.
- **Data access:** CODASYL requires predefined access paths; graph databases support direct access through IDs and indexes.
- **Ordering:** CODASYL maintains ordered records; graph databases have no inherent ordering.
- **Query language:** CODASYL uses imperative queries, while graph databases also support declarative languages like Cypher and SPARQL.

### Key Takeaway
Graph databases offer greater flexibility, easier querying, and adaptability compared to the network model.

# Triple-Stores, SPARQL and Datalog

## 1. Triple-Stores
- Store data as **(Subject, Predicate, Object)**.
- Example: `(Lucy, bornIn, Idaho)`
- **Subject:** Entity (vertex).
- **Predicate:** Relationship or property.
- **Object:** Another entity or literal value.
- Similar to the property graph model.

## 2. RDF (Resource Description Framework)
- Standard for representing and exchanging machine-readable data.
- Uses URIs to uniquely identify entities and predicates.
- **Turtle:** Human-readable RDF format.
- **Semantic Web:** Vision of interconnected, machine-readable web data.

## 3. SPARQL
- Query language for RDF triple-stores.
- Uses pattern matching similar to Cypher.
- `?variable` represents a variable.
- `*` represents zero or more relationship traversals.

## 4. Datalog
- Declarative, rule-based query language.
- **Facts:** Stored information.
- **Rules:** Derive new information from existing facts.
- **Recursion:** Traverses relationships repeatedly.
- Supports reusable rules for complex queries.

## 5. Data Model Comparison

| Model | Best suited for | Query Language |
|---|---|---|
| Relational | Structured data | SQL |
| Document | Self-contained documents | MongoDB Query |
| Property Graph | Complex relationships | Cypher |
| Triple-Store | Semantic relationships | SPARQL |
| Rule-Based | Logical inference | Datalog |

## Key Takeaways
- Document databases favor independent data.
- Graph databases favor interconnected data.
- Document and graph databases often use flexible schemas.
- No single data model fits every application.
- Choose the data model according to application requirements.
