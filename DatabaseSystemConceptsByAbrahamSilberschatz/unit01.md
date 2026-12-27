# Chapter 01 – Introduction to Database Systems

## 1. Introduction to DBMS

A **Database Management System (DBMS)** is a collection of interrelated data and programs used to access and manage that data efficiently.

### Primary Goals
- Efficient data storage and retrieval.
- Data security and integrity.
- Recovery from system failures.
- Concurrent access without inconsistency.
- Reduction of data redundancy.

---

## 2. Database-System Applications

Databases are primarily used to manage data that is:
- Highly valuable.
- Relatively large.
- Accessed by multiple users simultaneously.

### Major Applications

| Domain | Purpose |
|---|---|
| Enterprise | Sales, payroll and accounting |
| Banking | Accounts and transactions |
| Manufacturing | Inventory and supply chains |
| Universities | Students, courses and grades |
| Airlines | Reservations and schedules |
| Telecommunications | Calls, messages and billing |
| Social Media | Users, posts and connections |
| E-commerce | Orders and recommendations |
| Navigation | Locations and routes |
| Finance | Investments and market data |

### Database Abstraction

Abstraction hides internal implementation details and provides a simplified interface to users.

**Example:** A driver operates a car without understanding its internal engine.

Similarly, users access databases without knowing how data is physically stored.

---

## 3. Modes of Database Usage

### 3.1 Online Transaction Processing (OLTP)

Handles frequent, small-scale database transactions.

**Examples:**
- Bank transfers.
- Online shopping.
- Flight bookings.
- Course registrations.

### 3.2 Data Analytics

Analyzes large amounts of data to discover patterns and support business decisions.

**Examples:**
- Loan eligibility prediction.
- Product recommendations.
- Sales forecasting.
- Targeted advertisements.

### OLTP vs Data Analytics

| Feature | OLTP | Data Analytics |
|---|---|---|
| Purpose | Transaction processing | Decision-making |
| Data access | Small | Large |
| Operations | Insert, update, delete | Complex queries |
| Users | Operational users | Analysts |
| Example | Bank transfer | Fraud pattern analysis |

---

## 4. Purpose of Database Systems

Traditional file-processing systems have several disadvantages that DBMS addresses.

### 4.1 Data Redundancy and Inconsistency

- **Redundancy:** Duplication of the same data across multiple files.
- **Inconsistency:** Different copies of the same data contain conflicting values.

**Example:** A student's address is updated in one department but not another.

### 4.2 Difficulty in Accessing Data

New requirements often require writing new application programs in file-processing systems.

DBMS simplifies data retrieval using query languages like SQL.

```sql
SELECT * FROM students
WHERE credit_hours >= 60;
```

### 4.3 Data Isolation

Data is scattered across different files and formats, making retrieval and integration difficult.

### 4.4 Integrity Problems

Data must satisfy predefined constraints.

**Example:** An account balance must never be negative.

```sql
CHECK (balance >= 0)
```

### 4.5 Atomicity Problems

A transaction must execute completely or not at all.

**Example:** Transferring ₹500 from Account A to Account B.

- Debit ₹500 from A.
- Credit ₹500 to B.
- If either operation fails, both must be rolled back.

### 4.6 Concurrent-Access Anomalies

Simultaneous transactions may produce incorrect results.

**Example:**

Initial balance = ₹10,000

| Transaction 1 | Transaction 2 |
|---|---|
| Read 10000 | Read 10000 |
| Withdraw 500 | Withdraw 100 |
| Write 9500 | Write 9900 |

Correct balance = ₹9,400.

This problem is known as the **Lost Update Problem**.

### 4.7 Security Problems

Different users should have different access permissions.

**Example:**
- Payroll staff → Financial records.
- Faculty → Academic records.
- Students → Their own records.

---

## 5. View of Data

A database system provides an abstract view of data by hiding unnecessary storage and implementation details.

---

## 6. Data Models

A **Data Model** is a collection of conceptual tools used to describe:

- Data.
- Data relationships.
- Data semantics.
- Consistency constraints.

### 6.1 Relational Data Model

Represents data using tables (relations).

- **Relation:** Table.
- **Tuple:** Row.
- **Attribute:** Column.

Example:

| Student_ID | Name | Department |
|---|---|---|
| 101 | Rahul | CSE |
| 102 | Aman | IT |

### 6.2 Entity-Relationship (ER) Model

Represents real-world entities and their relationships.

- **Entity:** A distinguishable real-world object.
- **Attribute:** Property of an entity.
- **Relationship:** Association between entities.

Example:

`Student → Enrolls → Course`

Primarily used in database design.

### 6.3 Semi-Structured Data Model

Allows data of the same type to have different attributes.

Common representations:
- JSON
- XML

Example:

```json
[
  {"id": 1, "name": "Rahul"},
  {"id": 2, "name": "Aman", "skills": ["Python"]}
]
```

### 6.4 Object-Based Data Model

Integrates object-oriented programming concepts into databases.

Supports:
- Objects.
- Encapsulation.
- Methods.
- Object identity.

---

## 7. Relational Data Model

Data is organized into tables with uniquely named columns.

Example:

**Instructor Table**

| ID | Name | Department | Salary |
|---|---|---|---|
| 22222 | Einstein | Physics | 95000 |
| 10101 | Srinivasan | CSE | 65000 |

**Department Table**

| Department | Building | Budget |
|---|---|---|
| Physics | Watson | 90000 |
| CSE | Taylor | 100000 |

Both tables can be related through the Department attribute.

---

## 8. File System vs DBMS

| File System | DBMS |
|---|---|
| High redundancy | Reduced redundancy |
| Data inconsistency | Consistency enforcement |
| Difficult data retrieval | Flexible queries |
| Limited security | Access control |
| Difficult concurrency | Concurrency control |
| Manual recovery | Recovery mechanisms |
| Application-level constraints | Database-level constraints |

---

## 9. Key Takeaways

- DBMS manages and organizes interrelated data.
- Database abstraction hides implementation complexity.
- OLTP handles transactions, while analytics supports decisions.
- Atomicity ensures all-or-nothing execution.
- Concurrency control prevents conflicting updates.
- Relational databases organize data into tables.
- Data models define how data and relationships are represented.

# 1.3.3 Data Abstraction

Data abstraction hides complex database implementation details from users.

## Three Levels of Abstraction

- **Physical Level (How):** Describes how data is stored using files, records, bytes and indexes.
- **Logical Level (What):** Describes what data is stored and the relationships among data.
- **View Level (Part):** Displays only the required portion of the database, simplifying access and improving security.

## Abstraction Hierarchy

- View Level (Highest)
- Logical Level
- Physical Level (Lowest)

## Physical Data Independence

The ability to change physical storage structures without affecting the logical schema.

## Example

- **Physical:** Records stored as bytes on disk.
- **Logical:** Instructor table containing ID, Name, Department and Salary.
- **View:** Clerk can access student information but not instructor salaries.
# 1.3.4 Instances and Schemas

- **Instance:** Actual data stored in the database at a particular moment.
- **Schema:** Overall structure or design of the database.

## Types of Schemas
- **Physical Schema:** Describes how data is stored.
- **Logical Schema:** Describes data, structure and relationships.
- **View Schema:** Describes the portion of the database visible to users.

## Key Concepts
- **Physical Data Independence:** Changing the physical schema without affecting application programs.
- **Schema Redundancy:** Unnecessary duplication of data that causes update anomalies.
- Logical schema is most important for application developers.

## Analogy
- Schema → Variable declaration and data type.
- Instance → Current value of the variable.

# 1.4 Database Languages

- **DDL (Data Definition Language):** Defines database schemas and constraints.
- **DML (Data Manipulation Language):** Retrieves and modifies data.
- SQL combines both DDL and DML.

## 1.4.1 Data Definition Language (DDL)

- Defines database structure, storage methods and integrity constraints.
- **Domain Constraints:** Restrict attribute values to valid data types or domains.
- **Referential Integrity:** Ensures valid references between tables using foreign keys.
- **Authorization:** Controls user permissions (SELECT, INSERT, UPDATE, DELETE).
- **Data Dictionary:** Stores metadata (data about data), including schemas and constraints.

# 1.4.2 The SQL Data-Definition Language

- SQL DDL defines tables, data types and integrity constraints.
- **Primary Key:** Ensures unique identification of records.
- **Foreign Key:** Ensures referential integrity between tables.

```sql
CREATE TABLE department (
    dept_name CHAR(20) PRIMARY KEY,
    building CHAR(15),
    budget NUMERIC(12,2)
);
```

# 1.4.3 Data-Manipulation Language (DML)

DML allows users to retrieve, insert, update and delete data.

- **Procedural DML:** Specifies what data is needed and how to retrieve it.
- **Declarative DML:** Specifies what data is needed, not how to retrieve it.
- **Query Language:** A subset of DML used for data retrieval.
- **Query Processor:** Translates queries into physical-level operations.

# 1.4.4 The SQL Data-Manipulation Language

- SQL is a declarative (nonprocedural) language.
- A query takes one or more tables as input and returns a single table.

## Example: Single Table Query
```sql
SELECT name
FROM instructor
WHERE dept_name = 'History';
```

## Example: Multiple Table Query
```sql
SELECT instructor.ID, department.dept_name
FROM instructor, department
WHERE instructor.dept_name = department.dept_name
AND department.budget > 95000;
```

# 1.4.5 Database Access from Application Programs

- SQL alone cannot handle all computations, user input/output or network communication.
- **Host Language:** Languages like Python, Java and C++ execute SQL queries and handle additional operations.
- **Database API:** Enables applications to send SQL statements and retrieve results.
- **ODBC (Open Database Connectivity):** Database connectivity interface for C and other languages.
- **JDBC (Java Database Connectivity):** Database connectivity interface for Java.

# 1.5 Database Design

Database design involves defining schemas, relationships and data requirements.

## Phases of Database Design

1. **Requirement Analysis:** Identify user and business requirements.
2. **Conceptual Design:** Define entities, attributes and relationships using ER models and normalization.
3. **Logical Design:** Convert the conceptual schema into database-specific tables and constraints.
4. **Physical Design:** Define file organization, indexes and storage structures.

## Key Concepts

- **ER Model:** Represents entities and their relationships.
- **Normalization:** Reduces data redundancy and update anomalies.
- **Functional Requirements:** Operations users perform, such as searching, inserting, updating and deleting data.

# 1.6 Database Engine

A database engine consists of three major components:

- **Storage Manager:** Manages data storage and retrieval, minimizing disk I/O.
- **Query Processor:** Converts SQL queries into efficient physical-level operations.
- **Transaction Manager:** Ensures transactions execute completely or not at all, handling concurrency and failures.

## Parallel Processing

Modern database engines use parallel storage and query processing to efficiently handle large amounts of data.

# 1.6.1 Storage Manager

- Acts as an interface between stored data and application programs.
- Translates DML statements into low-level file-system commands.

## Components
- **Authorization & Integrity Manager:** Checks permissions and constraints.
- **Transaction Manager:** Maintains consistency during failures and concurrent transactions.
- **File Manager:** Manages disk space and storage structures.
- **Buffer Manager:** Transfers and caches data between disk and RAM.

## Storage Structures
- **Data Files:** Store actual data.
- **Data Dictionary:** Stores metadata.
- **Indexes:** Enable faster data retrieval.

# 1.6.2 Query Processor

- **DDL Interpreter:** Stores schema definitions in the data dictionary.
- **DML Compiler:** Converts queries into execution plans and selects an efficient plan.
- **Query Evaluation Engine:** Executes the generated instructions.

# 1.6.3 Transaction Management

A transaction is a collection of operations performing a single logical unit of work.

- **Atomicity:** All operations execute or none do.
- **Consistency:** Preserves database integrity.
- **Durability:** Committed changes survive failures.
- **Recovery Manager:** Restores the database after failures.
- **Concurrency-Control Manager:** Prevents conflicts between concurrent transactions.

# 1.7 Database and Application Architecture

- **Centralized:** Database runs on a single server.
- **Parallel:** Multiple processors or machines process data efficiently.
- **Distributed:** Data and processing are spread across multiple locations.

## Application Architectures
- **Two-tier:** Client ↔ Database Server.
- **Three-tier:** Client ↔ Application Server ↔ Database Server.
- Three-tier architecture improves security and performance.

# 1.8 Database Users and Administrators

## Types of Users
- **Naive Users:** Interact through predefined interfaces.
- **Application Programmers:** Develop database applications.
- **Sophisticated Users:** Access databases using queries and analytical tools.

## Database Administrator (DBA)
- Defines schemas, storage structures and indexes.
- Manages permissions and schema modifications.
- Performs backups, monitors performance and manages disk space.


# 1.9 History of Database Systems

- **1900s:** Punched cards for data processing.
- **1950s–60s:** Magnetic tapes with sequential access.
- **1960s–70s:** Hard disks, hierarchical and network models.
- **1970:** Edgar Codd introduced the relational model.
- **1980s:** Relational databases became dominant.
- **1990s:** Web databases, parallel processing and high availability.
- **2000s:** NoSQL, graph databases, XML, JSON and column-stores.
- **2010s:** Cloud databases, SaaS, scalability and stronger consistency.

## Key Concepts
- **NoSQL:** Non-relational data management systems.
- **Eventual Consistency:** Distributed replicas eventually converge if updates stop.
- **Column-store:** Stores data by columns for efficient analytics.
- **SaaS:** Software hosted and maintained by a service provider.
- **Data Mining:** Discovering patterns and knowledge from large datasets.
```` DIL0
