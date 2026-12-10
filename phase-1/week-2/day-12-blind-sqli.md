# Day 12: Blind SQL Injection, Allowlisted Sorting & Container With Most Water

**Date:** December 10, 2026  
**Focus:** Extracting credentials via Boolean-based and Error-based Blind SQLi in PortSwigger, hardening `ORDER BY` and pagination bounds in `secure-task-api`, and solving Container With Most Water ($O(n)$).

---

## 1. Blind SQL Injection
**Root Cause:** Even when an application does not return SQL query results in the HTTP response, attackers can still infer data one character at a time by observing subtle behavioral differences (boolean responses) or intentionally triggering database errors (`500` vs. `200`).

### Labs Completed (PortSwigger Practitioner)
1. **Blind SQL injection with conditional responses:**
   * Injected boolean conditions into the `TrackingId` cookie (`' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)>19)='a`) and observed the `"Welcome back!"` banner to determine password length and extract each character.
2. **Blind SQL injection with conditional errors:**
   * Injected an Oracle conditional divide-by-zero (`' || (SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END FROM dual) || '`) into `TrackingId` so true conditions returned `500 Internal Server Error` and false conditions returned `200 OK`, enabling character-by-character password extraction.

---

## 2. Remediation & Hardening (`secure-task-api`)
* **Parameterized Queries:** Prepared statements / SQLAlchemy ORM stop Blind SQLi completely. Simply hiding stack traces does not prevent error-based extraction if HTTP status codes still differ.
* **Allowlisted Dynamic Sorting (`ORDER BY`):** Parameterized queries only protect *values*, not SQL column identifiers. Mapped `sort_by: Literal["id", "title", "completed"]` through an explicit `ALLOWED_SORT_FIELDS` dictionary and `asc()`/`desc()` instead of raw strings.
* **Pagination DoS Prevention:** Enforced `Query(default=0, ge=0)` on `skip` and `Query(default=20, ge=1, le=100)` on `limit` to block resource-exhaustion requests (`?limit=10000000`).
* **Automated `pytest` Coverage:** Added regression tests verifying valid sorting, `422` rejection on injected `sort_by` values, and `422` rejection on out-of-bounds `skip`/`limit`.

---

## 3. Day 12 Progress
* Solved PortSwigger Practitioner Labs: *Blind SQL injection with conditional responses* and *Blind SQL injection with conditional errors*.
* Hardened `GET /tasks` in `secure-task-api` with allowlisted sorting (`sort_by`, `order`), bounded pagination (`Query`), and `pytest` coverage.
* Solved **Container With Most Water** (LeetCode 11) in Python using greedy Two Pointers ($O(n)$ time, $O(1)$ space).
