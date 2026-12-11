# Day 13: Time-Based Blind SQLi, Request Latency Middleware & Trapping Rain Water

**Date:** December 11, 2026  
**Focus:** Exploiting time-based Blind SQL Injection in PortSwigger, adding request-latency logging middleware and strict DB column constraints to `secure-task-api`, and solving Trapping Rain Water ($O(n)$ time, $O(1)$ space).

---

## 1. Time-Based Blind SQL Injection
**Root Cause:** When an application returns identical HTTP responses and status codes regardless of query results or errors, attackers can still infer data by injecting conditional database sleep functions and measuring response latency.

| Database Engine | Time Delay Function (10s) |
| :--- | :--- |
| PostgreSQL | `pg_sleep(10)` |
| MySQL | `SLEEP(10)` |
| Microsoft SQL Server | `WAITFOR DELAY '0:0:10'` |
| Oracle | `dbms_pipe.receive_message(('a'),10)` |

### Labs Completed (PortSwigger Practitioner)
1. **Blind SQL injection with time delays:**
   * Intercepted the request containing the `TrackingId` cookie in Burp Repeater and injected `'||pg_sleep(10)--`.
   * Confirmed blind SQLi by observing the 10-second delay in the server's HTTP response.
2. **Blind SQL injection with time delays and information retrieval:**
   * Injected conditional PostgreSQL delays (`'%3BSELECT+CASE+WHEN+(username='administrator'+AND+SUBSTRING(password,1,1)='a')+THEN+pg_sleep(10)+ELSE+pg_sleep(0)+END+FROM+users--`) into `TrackingId`.
   * Automated character-by-character extraction using Python (`time.perf_counter()`) to detect delayed responses and retrieve the `administrator` password.

---

## 2. Remediation & Hardening (`secure-task-api`)
* **Parameterized Queries:** Prepared statements / SQLAlchemy ORM completely eliminate time-based SQLi. Query timeouts only slow down attackers as a secondary defense-in-depth control.
* **Request-Latency Logging Middleware (`app/main.py`):** Added `@app.middleware("http")` using `time.perf_counter()` to log HTTP method, path, client IP, status code, and response duration (ms) for every request—helping detect slow-query probing and blind SQLi attempts.
* **Database-Level Constraints & Audit Timestamps (`app/models/task.py`):** Enforced strict column constraints (`String(100)`, `nullable=False` on `title`, `default=False` on `completed`) and added server-managed UTC timestamps (`created_at`, `updated_at`), exposed in `TaskResponse` and verified via `pytest`.

---

## 3. Day 13 Progress
* Solved PortSwigger Practitioner Labs: *Blind SQL injection with time delays* and *Blind SQL injection with time delays and information retrieval*.
* Added HTTP request-latency logging middleware, hardened `Task` ORM column constraints/timestamps, and expanded `pytest` coverage in `secure-task-api`.
* Solved **Trapping Rain Water** (LeetCode 42) in Python using Two Pointers ($O(n)$ time, $O(1)$ space).
