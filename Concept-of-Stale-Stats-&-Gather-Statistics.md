# Introduction

Optimizer statistics are crucial for Oracle database performance. They help the Cost-Based Optimizer (CBO) generate efficient execution plans. Without accurate statistics, queries may perform poorly.

## How Optimizer Works (Flow Diagram)

<img width="2417" height="129" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/cd44a683-3e27-4d84-942e-9644c520bdaa" />

# What are Optimizer Statistics?

Optimizer Statistics are metadata about database objects (tables, indexes, columns) used by Oracle to determine the most efficient way to execute SQL queries.

## Types of Statistics

### Table Statistics
* Number of rows
* Number of blocks
* Average row length

### Column Statistics
* Number of distinct values (NDV)
* Number of NULLs
* Data distribution (Histograms)

### Index Statistics
* Index height
* Leaf blocks
* Clustering factor

# Why are Optimizer Statistics Important?

<img width="1105" height="523" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/1865c8f6-bd14-4939-823a-3cd6ed7f9e1a" />

* Helps Oracle choose the best execution plan
* Improves query performance
* Reduces CPU and I/O usage

# What are Stale Statistics?

Stale statistics are outdated statistics caused by changes in table data.

<img width="1946" height="129" alt="mermaid-diagram (2)" src="https://github.com/user-attachments/assets/809e3217-4d66-453e-b940-86ca84cf4b83" />

## Check Stale Statistics

```sql
SELECT table_name, stale_stats
FROM dba_tab_statistics
WHERE owner = 'SCOTT';
```

# How Oracle Tracks Changes

<img width="1355" height="523" alt="mermaid-diagram (3)" src="https://github.com/user-attachments/assets/e60629a4-f29e-44d3-bb6d-9f14e366b953" />

```sql
SELECT * FROM DBA_TAB_MODIFICATIONS;
```

# What is Gather Statistics?

Gathering statistics means collecting fresh metadata so the optimizer can generate better execution plans.

<img width="2172" height="129" alt="mermaid-diagram (4)" src="https://github.com/user-attachments/assets/6d26f251-754e-4da1-8882-d7cbe6451841" />

# Types of Gather Statistics

## Table Level

```sql
EXEC DBMS_STATS.GATHER_TABLE_STATS('SCOTT','EMP');
```

## Schema Level

```sql
EXEC DBMS_STATS.GATHER_SCHEMA_STATS('SCOTT');
```

## Database Level

```sql
EXEC DBMS_STATS.GATHER_DATABASE_STATS;
```

## Index Level

```sql
EXEC DBMS_STATS.GATHER_INDEX_STATS('SCOTT','EMP_IDX');
```

# Important Parameters

```sql
EXEC DBMS_STATS.GATHER_TABLE_STATS(
    ownname => 'SCOTT',
    tabname => 'EMP',
    estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
    method_opt => 'FOR ALL COLUMNS SIZE AUTO',
    cascade => TRUE
);
```

<img width="1163" height="523" alt="mermaid-diagram (5)" src="https://github.com/user-attachments/assets/e002be88-19b2-44c5-af25-dce2be74af91" />

# Auto Statistics Gathering Job

<img width="1924" height="129" alt="mermaid-diagram (6)" src="https://github.com/user-attachments/assets/b250319e-0b11-4b23-aa77-b1dd2d6e1333" />

```sql
SELECT client_name, status
FROM dba_autotask_client;
```

# Real-Time Scenario

<img width="478" height="1113" alt="mermaid-diagram (7)" src="https://github.com/user-attachments/assets/6ba5d5f5-bb84-40a1-8572-f14991bb2f02" />

## Solution

```sql
-- Check stale stats
SELECT stale_stats FROM dba_tab_statistics;

-- Gather stats
EXEC DBMS_STATS.GATHER_TABLE_STATS('SCOTT','EMP');
```

# Summary Table

## Optimizer Statistics Concepts

| Concept         | Description                          |
|-----------------|--------------------------------------|
| Optimizer Stats | Metadata used for query optimization |
| Stale Stats     | Outdated statistics                  |
| Gather Stats    | Refreshing statistics                |



