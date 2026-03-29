# Introduction

Row Chaining and Row Migration are **storage-related concepts in Oracle** that impact query performance. They occur when a row cannot be stored efficiently within a single data block.

# What is Row Chaining?

Row Chaining occurs when a **single row is too large to fit into one data block**, so Oracle splits the row across multiple blocks.

Common in:

* Tables with large columns (CLOB, BLOB, VARCHAR2 large size)

## Row Chaining (Diagram)

<img width="1047" height="326" alt="mermaid-diagram (13)" src="https://github.com/user-attachments/assets/c08dbbc3-077f-4245-b9c0-bc8087bc48fa" />

# Causes of Row Chaining

* Row size > block size
* Large column values
* Improper table design

# What is Row Migration?

Row Migration occurs when:

* A row initially fits in a block
* Later updated → becomes larger
* No free space in original block → moved to another block

Original block keeps a **pointer **to new location

## Row Migration (Diagram)

<img width="1984" height="326" alt="mermaid-diagram (14)" src="https://github.com/user-attachments/assets/a0fc8de4-dfd9-45c0-92c6-2f5282b9a814" />


# Key Difference Between Chaining & Migration

<img width="765" height="635" alt="mermaid-diagram (15)" src="https://github.com/user-attachments/assets/f29de529-30af-4a7a-a6b0-3b5ba66a241e" />

## Row Chaining vs Row Migration

| Feature         | Row Chaining    | Row Migration          |
|-----------------|----------------|------------------------|
| When it occurs  | Insert time    | Update time            |
| Reason          | Row too large  | Row grows after update |
| Blocks involved | Multiple blocks| Moves to another block |
| Pointer used    | No             | Yes                    |

# Impact on Performance

<img width="494" height="720" alt="mermaid-diagram (16)" src="https://github.com/user-attachments/assets/566dd110-6265-4f5a-b171-87af735ca954" />

* Multiple block access required
* Increased I/O
* Slower query performance

# How to Identify Row Chaining/Migration

## Analyze Table

```sql
ANALYZE TABLE emp LIST CHAINED ROWS;
```

Results stored in:

```sql
CHAINED_ROWS table
```

## Using Data Dictionary

```sql
SELECT table_name, chain_cnt
FROM dba_tables
WHERE owner = 'SCOTT';
```

# How to Fix Row Migration

<img width="495" height="720" alt="mermaid-diagram (17)" src="https://github.com/user-attachments/assets/b873c6b8-161a-47ed-9662-07d5ba44d311" />

## Methods:

### 1. Move Table

```sql
ALTER TABLE emp MOVE;
```

### 2. Rebuild Index

```sql
ALTER INDEX emp_idx REBUILD;
```

### 3. Increase PCTFREE

```sql
ALTER TABLE emp PCTFREE 20;
```

# How to Prevent

* Use proper table design
* Avoid very large rows
* Set appropriate `PCTFREE`
* Use normalization

# Real-Time Scenario

<img width="478" height="916" alt="mermaid-diagram (18)" src="https://github.com/user-attachments/assets/94374d21-ae79-43eb-b74a-f19e501c4d56" />

## Example Steps

```sql
-- Check chaining
SELECT table_name, chain_cnt FROM dba_tables;

-- Fix
ALTER TABLE emp MOVE;
ALTER INDEX emp_idx REBUILD;

```

# Important Points

* Row Chaining happens during INSERT
* Row Migration happens during UPDATE
* Migration uses pointer → extra I/O
* Both impact performance negatively