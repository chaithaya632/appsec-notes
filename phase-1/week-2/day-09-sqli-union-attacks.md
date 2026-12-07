# Day 9: SQLi UNION Attacks, Full SQLAlchemy CRUD & Valid Palindrome

**Date:** December 7, 2026  
**Focus:** Exploiting SQL Injection `UNION` attacks in PortSwigger, completing the SQLAlchemy ORM CRUD migration with a Burp SQLi self-test, and solving Valid Palindrome ($O(n)$ time, $O(1)$ space).

---

## 1. SQL Injection UNION Attacks
**Root Cause:** When an application's SQL query returns results directly in the HTTP response, an attacker can use the `UNION SELECT` operator to append data from other database tables.

### Two Requirements for `UNION SELECT`
1. Both queries must return the **exact same number of columns**.
2. The **data types** in each corresponding column must be compatible.

### Labs Completed (PortSwigger Practitioner)
1. **SQL injection UNION attack, determining the number of columns returned by the query:**
   * Intercepted the category filter request in Burp Repeater and injected `' UNION SELECT NULL--`.
   * Incremented the `NULL` count (`' UNION SELECT NULL,NULL--`, etc.) until the `500` error disappeared and the page returned `200 OK`, revealing the column count.
2. **SQL injection UNION attack, finding a column containing text:**
   * Replaced each `NULL` one by one with the lab's target string (e.g., `' UNION SELECT 'abc',NULL,NULL--`) until the string rendered in the response, identifying which column accepts text data.

---

## 2. Remediation & Self-Test (`secure-task-api`)
* **Why Parameterized Queries Stop UNION Attacks:** With prepared statements / SQLAlchemy ORM, the database compiles the SQL structure before binding user input. Injected keywords like `UNION SELECT` or `ORDER BY` are treated strictly as literal string values.
* **Burp Repeater Self-Test Results:**
  * `GET /tasks/1' OR 1=1--` → Rejected with **`422 Unprocessable Entity`** by FastAPI/Pydantic integer path validation.
  * `POST /tasks` with `"title": "' UNION SELECT NULL--"` → Stored safely as literal text in SQLite without executing SQL.

---

## 3. Day 9 Progress
* Solved PortSwigger Practitioner Labs: *Determining the number of columns* and *Finding a column containing text*.
* Migrated `GET /tasks/{task_id}`, `PUT`/`PATCH /tasks/{task_id}`, and `DELETE /tasks/{task_id}` in `secure-task-api` to SQLAlchemy ORM and removed the in-memory dictionary.
* Verified SQLi resistance against `secure-task-api` in Burp Repeater.
* Solved **Valid Palindrome** (LeetCode 125) in Python using Two Pointers ($O(n)$ time, $O(1)$ space).
