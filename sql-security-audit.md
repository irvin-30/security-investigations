# SQL Security Auditing — Filtering Queries for Threat Investigation

**Author:** Irvin Matthew Oseo  
**Platform:** Google Cybersecurity Professional Certificate — Course 4 (Tools of the Trade: Linux and SQL)  
**Category:** Security Auditing · Database Analysis · SQL  
**Tools:** SQL · MariaDB · Linux Terminal  
**Status:** ✅ Completed  

---

## Scenario Overview

As a security analyst at an organization, I was tasked with querying an internal database to support several security operations:

- Identify all machines and their operating systems for asset inventory
- Locate machines running **OS 2** that require urgent security updates
- Retrieve employee data for departments receiving a **confidential data handling notice**
- Identify the employee assigned to a **compromised machine** and flag all machines in an affected building

This mirrors real SOC analyst work — pulling targeted data from a SIEM or asset database to support incident response and vulnerability management decisions.

---

## Database Structure

The `organization` database contains two key tables:

### `machines` table
| Column | Type | Description |
|--------|------|-------------|
| device_id | varchar | Unique machine identifier |
| operating_system | varchar | OS installed on the machine |
| email_client | varchar | Default email client |
| OS_patch_date | date | Last OS patch date |
| employee_id | int | Assigned employee |

### `employees` table
| Column | Type | Description |
|--------|------|-------------|
| employee_id | int | Unique employee ID |
| device_id | varchar | Assigned machine |
| username | varchar | Login username |
| department | varchar | Employee department |
| office | varchar | Office location |

---

## Task 1 — Asset Inventory: List All Machines

### Objective
Retrieve all organization machines and their operating systems for a full asset inventory.

### SQL Query
```sql
SELECT device_id, operating_system
FROM machines;
```

### Result
```
+--------------+------------------+
| device_id    | operating_system |
+--------------+------------------+
| a184b775c707 | OS 1             |
| a192b174c940 | OS 2             |
| a305b818c708 | OS 3             |
| a317b635c465 | OS 1             |
| a320b137c219 | OS 2             |
| a398b471c573 | OS 3             |
+--------------+------------------+
200 rows in set (0.028 sec)
```

### Analysis
- **200 machines** total in the organization's inventory
- Multiple OS versions detected — creates a mixed environment requiring version-specific patch management
- `SELECT` with specific columns used instead of `SELECT *` to avoid unnecessary data exposure — follows least privilege data access principles

---

## Task 2 — Vulnerability Management: Identify OS 2 Machines Needing Updates

### Objective
Locate all machines running **OS 2** that require an urgent security patch deployment.

### SQL Query
```sql
SELECT device_id, operating_system
FROM machines
WHERE operating_system = 'OS 2';
```

### Key SQL Concepts Applied
- `WHERE` clause filters results to return only records matching the condition
- String values wrapped in **single quotes** — SQL syntax requirement
- Column names written without quotes

### Result
```
+--------------+------------------+
| device_id    | operating_system |
+--------------+------------------+
| a192b174c940 | OS 2             |
| a320b137c219 | OS 2             |
| a821b452c176 | OS 2             |
| b157c491d493 | OS 2             |
| b264c773d977 | OS 2             |
+--------------+------------------+
80 rows in set (0.264 sec)
```

### Analysis
- **80 out of 200 machines (40%)** are running OS 2 and require immediate patching
- High percentage of affected machines indicates a critical vulnerability management gap
- These 80 device IDs should be passed to the IT team for patch deployment prioritization
- **SOC relevance:** Unpatched systems are prime targets for exploitation — this query directly supports vulnerability remediation workflow

---

## Task 3 — Access Control: Retrieve Employees by Department

### Objective
Identify employees in the **Finance** and **Sales** departments to post a confidential data handling notice to their offices.

### Query 3a — Finance Department
```sql
SELECT *
FROM employees
WHERE department = 'Finance';
```

### Result
- First employee returned: **employee_id 1003**
- Finance department employees identified for notice distribution

### Query 3b — Sales Department
```sql
SELECT *
FROM employees
WHERE department = 'Sales';
```

### Result
- **33 employees** work in the Sales department
- Full employee list retrieved for notice distribution

### Analysis
- `WHERE department =` filter isolates specific organizational units — critical for targeted security communications
- **SOC relevance:** Department-level filtering mirrors real SIEM queries when scoping blast radius of a phishing campaign or insider threat investigation — e.g., "which employees in Finance clicked this malicious link?"

---

## Task 4 — Incident Response: Identify Compromised Machine Owner

### Objective
A machine in office **South-109** has been flagged with a security issue. Identify the assigned employee to send an alert, then expand the scope to all machines in the South building.

### Query 4a — Single Machine Investigation
```sql
SELECT *
FROM employees
WHERE office = 'South-109';
```

### Result
- **Employee identified:** `jlansky`
- Alert sent to jlansky regarding the compromised machine
- **SOC relevance:** This is alert triage — an endpoint detection alert fires, you query the asset database to find the owner, then notify and begin containment

### Query 4b — Building-Wide Scope Expansion
```sql
SELECT *
FROM employees
WHERE office LIKE 'South%';
```

### Key SQL Concepts Applied
| Pattern | Behavior | Example Match |
|---------|----------|--------------|
| `'South%'` | Starts with "South" | South-109, South-210 |
| `'%South'` | Ends with "South" | Building-South |
| `'%South%'` | Contains "South" anywhere | Old-South-Wing |

### Result
- All employees in the South building retrieved
- **First employee on list:** Works in the **Finance department**
- Full scope of potentially affected machines identified

### Analysis
- `LIKE` with `%` wildcard is essential for partial matching — critical when you don't know the exact value
- **SOC relevance:** Mirrors real incident response scope expansion — "one machine is compromised, now find ALL machines in that network segment/building/department" — exactly what Tier 1 analysts do when escalating from a single alert to a potential breach

---

## SOC Applications — How This Maps to Real Analyst Work

| Lab Task | Real SOC Equivalent |
|----------|-------------------|
| List all machines | Asset inventory query in SIEM |
| Filter by OS version | Vulnerability scope assessment |
| Filter by department | Phishing campaign blast radius analysis |
| Identify machine owner | Alert triage — who owns this endpoint? |
| LIKE wildcard scope expansion | Lateral movement scope — how far did it spread? |

---

## Key SQL Commands Reference

```sql
-- Retrieve specific columns
SELECT column1, column2 FROM table_name;

-- Filter exact match
SELECT * FROM table_name WHERE column = 'value';

-- Filter pattern match (partial string)
SELECT * FROM table_name WHERE column LIKE 'value%';

-- Describe table structure
DESCRIBE table_name;
```

---

## Skills Demonstrated

- ✅ SQL query construction and syntax
- ✅ `WHERE` clause filtering for targeted data retrieval
- ✅ `LIKE` operator with `%` wildcard for pattern matching
- ✅ Database schema inspection with `DESCRIBE`
- ✅ Asset inventory and vulnerability scoping
- ✅ Incident response database queries
- ✅ Security-context thinking applied to data retrieval

---

## Lessons Learned

1. **Precision matters in SQL** — a missing semicolon or wrong quote type breaks the query entirely, just like a malformed SIEM search returns no results
2. **Least privilege applies to queries too** — `SELECT device_id, operating_system` instead of `SELECT *` limits unnecessary data exposure
3. **Wildcard filtering is powerful for scoping** — the `LIKE 'South%'` pattern is directly equivalent to searching for all IPs in a subnet during an investigation
4. **40% of machines unpatched** is a critical finding — in a real environment this would trigger an immediate vulnerability management ticket

---

*Part of the [Security Investigations Portfolio](../README.md) — Irvin Matthew Oseo*
