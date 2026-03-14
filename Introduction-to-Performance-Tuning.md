# Introduction

Performance tuning in Oracle Database refers to the process of **monitoring, analyzing, and optimizing the performance of a database system** to ensure that it runs efficiently and responds quickly to user requests.

In enterprise environments, databases support thousands of users and millions of transactions. If the database is not properly tuned, users may experience:

* Slow queries
* High CPU utilization
* Excessive disk I/O
* Locking issues
* Long response times

The primary goal of performance tuning is to **identify bottlenecks and optimize system resources such as CPU, memory, disk I/O, and SQL execution.**

# Key Components Affecting Performance

Oracle database performance mainly depends on four major components:

* CPU
* Memory
* Disk I/O
* SQL Query Efficiency

If any of these resources become overloaded, database performance will degrade.

### Example

If a poorly written SQL query scans a table containing millions of rows, it may cause excessive **CPU usage and disk reads.**

# Monitoring Database Performance

Before tuning, a DBA must first **monitor database performance** to identify bottlenecks.

Oracle provides several **Dynamic Performance Views (V$ views)** that help monitor database activity.

## Checking Active Sessions

To check active sessions in the database:

```bash
SELECT sid, serial#, username, status, event
FROM v$session
WHERE status='ACTIVE';
```
### Explanation
| Column   | Meaning            |
|----------|--------------------|
| SID      | Session ID         |
| SERIAL#  | Session Identifier |
| USERNAME | Connected user     |
| STATUS   | ACTIVE or INACTIVE |
| EVENT    | Current wait event |


### Example Output
| SID | USERNAME | STATUS | EVENT                   |
|-----|----------|--------|-------------------------|
| 45  | APPUSER  | ACTIVE | db file sequential read |
| 50  | APPUSER  | ACTIVE | row lock contention     |

This helps identify sessions causing performance issues.

# Checking Top Wait Events

Wait events show where the database spends most of its time waiting.

```bash
SELECT event, total_waits, time_waited
FROM v$system_event
ORDER BY time_waited DESC;
```

### Example Output
| Event                   | Total Waits |
|-------------------------|-------------|
| db file sequential read | 12000       |
| log file sync           | 9000        |
| row lock contention     | 700         |

### Meaning
| Wait Event              | Meaning                 |
|-------------------------|-------------------------|
| db file sequential read | Disk I/O for index read |
| log file sync           | Slow redo log writes    |
| row lock contention     | Locking issue           |

# Checking Long Running Queries

To identify long-running operations:

```bash
SELECT sid, opname, sofar, totalwork
FROM v$session_longops
WHERE sofar <> totalwork;
```
### Example Output
| SID | Operation  | Progress     |
|-----|------------|--------------|
| 62  | Table Scan | 40% complete |

This indicates that a query is still running and consuming resources.

# Checking Blocking Sessions

Blocking sessions can cause transactions to hang.

```bash
SELECT blocking_session, sid, serial#
FROM v$session
WHERE blocking_session IS NOT NULL;
```

### Example
| SID | Blocking Session |
|-----|------------------|
| 51  | 45               |

This means **session 45 is blocking session 51.**

To terminate the blocking session:

```bash
ALTER SYSTEM KILL SESSION '45,1234';
```

# SQL Query Performance Tuning

SQL statements are the largest consumers of database resources.

Poorly written queries can significantly impact performance.

### Example of Inefficient Query

```bash
SELECT * FROM employees WHERE department_id = 10;
```

If the table has millions of rows and no index exists, Oracle performs a **Full Table Scan.**

### Solution

Create an index.

```bash
CREATE INDEX emp_dept_idx
ON employees(department_id);
```

Now Oracle can perform an **Index Scan**, which is much faster.

# Checking Top SQL Statements

To identify SQL statements consuming the most CPU resources:

```bash
SELECT sql_id, executions, cpu_time
FROM v$sql
ORDER BY cpu_time DESC;
```

To view the SQL query:

```bash
SELECT sql_text
FROM v$sql
WHERE sql_id='&sql_id';
```

# Monitoring Tablespace Usage

Tablespace issues can also affect database performance.

```bash
SELECT tablespace_name, used_percent
FROM dba_tablespace_usage_metrics;
```

Example Output
| Tablespace | Used % |
|------------|--------|
| USERS      | 95     |

If the tablespace is nearly full, add a new datafile.

```bash
ALTER TABLESPACE users
ADD DATAFILE '/u01/users02.dbf'
SIZE 1G;
```

# Monitoring CPU and Disk Usage

Sometimes performance issues are related to server resources rather than the database.

### Check CPU Usage

```bash
top
```

### Check Disk I/O

```bash
iostat -x
```

### Check Memory Usage

```bash
vmstat
```

These tools help determine whether the system is experiencing **CPU, memory, or disk bottlenecks.**


# Oracle Performance Diagnostic Tools

Oracle provides several advanced tools for performance analysis.

## AWR (Automatic Workload Repository)

AWR collects database performance statistics.

Generate an AWR report:

```bash
@?/rdbms/admin/awrrpt.sql
```

The report includes:

* Top SQL statements
* Wait events
* CPU usage
* Memory usage

## ASH (Active Session History)

Used to monitor active session activity.

```bash
SELECT session_id, event
FROM v$active_session_history;
```

## ADDM (Automatic Database Diagnostic Monitor)

ADDM analyzes AWR data and provides **automatic performance tuning recommendations.**

# Performance Tuning Process

Typical steps followed by DBAs:

* Identify performance issues
* Collect performance statistics
* Analyze wait events and resource usage
* Identify the root cause
* Implement tuning solutions
* Monitor system performance after changes

### Example Scenario

Application reports slow performance.

DBA actions:

* Check active sessions
* Identify top wait events
* Analyze SQL queries
* Optimize indexes or database configuration