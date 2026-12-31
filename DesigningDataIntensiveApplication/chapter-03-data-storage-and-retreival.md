# Chapter 3: Storage and Retrieval

## 1. Purpose of a Database

A database performs two fundamental operations:

- **Store:** Save the data provided by the application.
- **Retrieve:** Return the requested data efficiently.

## 2. Storage Engines

A storage engine manages how data is stored and retrieved internally.

### Two Major Types

- **Log-structured storage engines:** Store data by appending new records.
- **Page-oriented storage engines:** Organize data into pages using structures like B-trees.

Choosing the right storage engine depends on the application's workload.

---

## 3. Simplest Key-Value Database

```bash
db_set() {
    echo "$1,$2" >> database
}

db_get() {
    grep "^$1," database | sed -e "s/^$1,//" | tail -n 1
}
```

### How It Works

- `db_set`: Appends a key-value pair to the file.
- `db_get`: Searches for the key and returns its latest value.

### Example

```text
42,San Francisco
10,London
42,New York
```

```text
db_get 42 → New York
```

Old records are not overwritten. The latest record represents the current value.

---

## 4. Log-Structured Storage

A log is an append-only sequence of records.

### Advantages

- Fast writes.
- Simple implementation.
- No need to overwrite existing records.

### Disadvantages

- Slow reads without an index.
- Storage grows continuously.
- Requires cleanup of old records.
- Requires concurrency control and crash recovery.

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| Append | O(1) |
| Lookup without index | O(n) |

---

## 5. Indexing

An index is an additional data structure that helps locate data efficiently.

### Without Index

```text
Search → Scan entire file → Find record
```

### With Index

```text
Search → Index → Record location
```

An index acts like a signpost pointing toward the actual data.

### Key Characteristics

- Derived from the primary data.
- Can be created or removed without changing the logical data.
- Multiple indexes can support different query patterns.
- Improves read performance.
- Introduces additional write and storage overhead.

---

## 6. Read vs Write Trade-off

| Without Index | With Index |
|---------------|------------|
| Faster writes | Slower writes |
| Slower reads | Faster reads |
| Less storage | More storage |
| Less maintenance | More maintenance |

Every index must be maintained when relevant data changes.

**Therefore, indexing every column is not a good practice.**

---

## 7. Choosing Indexes

Create indexes based on frequently executed queries.

Example:

```sql
SELECT * FROM users WHERE email = 'test@example.com';
```

An index on `email` can improve lookup performance.

```sql
CREATE INDEX idx_users_email ON users(email);
```

Avoid unnecessary indexes because they increase write overhead.

---

## 8. Key Takeaways

- Databases fundamentally store and retrieve data.
- Append-only logs provide efficient writes.
- Full file scans have O(n) lookup complexity.
- Indexes improve retrieval performance.
- Indexes consume additional storage.
- Every index introduces write overhead.
- Index selection should depend on application query patterns.

## Revision Questions

1. What is a storage engine?
2. What is an append-only log?
3. Why are append operations efficient?
4. Why does a full scan have O(n) complexity?
5. What is an index?
6. Why do indexes slow down writes?
7. Why shouldn't we index every column?

---

**Source:** Designing Data-Intensive Applications (DDIA), Chapter 3 — Storage and Retrieval.
