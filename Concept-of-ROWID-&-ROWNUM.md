# Introduction

In Oracle, `ROWID` and `ROWNUM` are pseudo-columns used to identify and limit rows. They are not physically stored in the table but are generated automatically by Oracle.

# What is ROWID?

ROWID is the **unique physical address of a row** in a table.

It tells Oracle exactly:

* Which datafile
* Which block
* Which row

## ROWID Structure (Diagram)

<img width="765" height="720" alt="mermaid-diagram (8)" src="https://github.com/user-attachments/assets/ee2e5299-821c-4e77-bc43-0b9e2a1de2dd" />

# Features of ROWID

* Unique for each row
* Fastest way to access a row
* Automatically generated
* Changes when row is moved (e.g., table reorganization)

# Example of ROWID

```sql
SELECT ROWID, empno, ename
FROM emp;
```

Output will include something like:

```sql
AAAPz9AAEAAAACXAAA
```

# Use Cases of ROWID

<img width="1321" height="326" alt="mermaid-diagram (9)" src="https://github.com/user-attachments/assets/feafa44d-a066-43a5-bdf0-4cd5dff534e7" />

## Delete Duplicate Rows using ROWID

```sql
DELETE FROM emp
WHERE ROWID NOT IN (
    SELECT MIN(ROWID)
    FROM emp
    GROUP BY empno
);
```

# What is ROWNUM?

`ROWNUM` is a **pseudo-column used to assign sequential numbers** to rows returned by a query.

Key point:

* Assigned **before ORDER BY**

## ROWNUM Working (Diagram)

<img width="1816" height="129" alt="mermaid-diagram (10)" src="https://github.com/user-attachments/assets/3eb560d6-df5a-43e3-87d4-611c8b65afb5" />

# Example of ROWNUM

```sql
SELECT ROWNUM, empno, ename
FROM emp;
```

# Limiting Rows using ROWNUM

## Get Top 5 Rows

```sql
SELECT * FROM emp
WHERE ROWNUM <= 5;
```

# ROWNUM with ORDER BY

Incorrect:

```sql
SELECT * FROM emp
WHERE ROWNUM <= 5
ORDER BY sal DESC;
```

Problem: ROWNUM is assigned **before sorting**

## Correct Way:

```sql
SELECT *
FROM (
    SELECT * FROM emp ORDER BY sal DESC
)
WHERE ROWNUM <= 5;
```

## Correct Flow (Diagram)

<img width="485" height="720" alt="mermaid-diagram (11)" src="https://github.com/user-attachments/assets/ce67d0c1-95d7-4491-b529-4a2c00d85d61" />

# Difference Between ROWID and ROWNUM

## ROWID vs ROWNUM

| Feature     | ROWID                             | ROWNUM               |
|-------------|-----------------------------------|----------------------|
| Type        | Physical Address                  | Logical Sequence     |
| Uniqueness  | Unique per row                    | Not unique           |
| Persistence | Stored (pseudo but fixed per row) | Generated at runtime |
| Usage       | Fast access                       | Row limiting         |

# Real-Time Scenario

<img width="532" height="720" alt="mermaid-diagram (12)" src="https://github.com/user-attachments/assets/1bbc46a8-33b7-4553-a717-80146aa2487a" />

```sql
SELECT *
FROM (
    SELECT * FROM emp ORDER BY sal DESC
)
WHERE ROWNUM <= 10;
```

# Important Points

* ROWID is fastest way to access a row
* ROWID changes if row is moved
* ROWNUM is assigned before ORDER BY
* Always use subquery when combining ROWNUM with ORDER BY