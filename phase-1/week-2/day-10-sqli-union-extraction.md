# Day 10: SQLi UNION Data Extraction, Automated `pytest` Suite & Two Sum II

**Date:** December 8, 2026  
**Focus:** Extracting credentials from other tables via `UNION SELECT` in PortSwigger, building an isolated `pytest` + `TestClient` suite for `secure-task-api`, and solving Two Sum II ($O(n)$ time, $O(1)$ space).

---

## 1. SQL Injection UNION Data Extraction
Once the column count and text-compatible columns are known, attackers can query sensitive tables (such as `users`) and pull credentials directly into the HTTP response. When only one text column is available, multiple columns can be concatenated into a single string:

| Database Engine | String Concatenation Syntax |
| :--- | :--- |
| PostgreSQL / Oracle / SQLite | `username \|\| '~' \|\| password` |
| MySQL | `CONCAT(username, '~', password)` |
| Microsoft SQL Server | `username + '~' + password` |

### Labs Completed (PortSwigger Practitioner)
1. **SQL injection UNION attack, retrieving data from other tables:**
   * Confirmed 2 text-compatible columns on the category filter in Burp Repeater.
   * Injected `' UNION SELECT username, password FROM users--`, extracted the `administrator` password, and logged in.
2. **SQL injection UNION attack, retrieving multiple values in a single column:**
   * Identified a single text-compatible column (column 2).
   * Injected `' UNION SELECT NULL, username || '~' || password FROM users--`, extracted the `administrator` credentials, and logged in.

---

## 2. Remediation & Defense in Depth
* **Primary Defense:** Parameterized queries / ORM bindings prevent `UNION SELECT` injection altogether.
* **Database Least Privilege:** Restrict the application's database user so it can only access the specific tables and operations required.
* **Password Hashing:** Never store plaintext passwords—use Argon2 or bcrypt so even a full table dump cannot yield immediately usable credentials.

---

## 3. Automated Testing (`secure-task-api`)
* Configured `pytest` + `httpx` (`TestClient`) in `tests/test_tasks.py` using `app.dependency_overrides[get_db]` with an isolated SQLite test database so test runs never touch `tasks.db`.
* Verified automated functional and security regression tests:
  * CRUD lifecycle (`POST` `201`, `GET`, `PUT`/`PATCH`, `DELETE`).
  * Error handling (`404 Not Found` on missing IDs, `422 Unprocessable Entity` on invalid path types).
  * **SQLi Regression Test:** `POST /tasks` with `"title": "' UNION SELECT NULL--"` stores the payload safely as literal text.

---

## 4. Day 10 Progress
* Solved PortSwigger Practitioner Labs: *Retrieving data from other tables* and *Retrieving multiple values in a single column*.
* Built and passed the `pytest -v` test suite with an isolated test database in `secure-task-api`.
* Solved **Two Sum II — Input Array Is Sorted** (LeetCode 167) in Python using converging Two Pointers ($O(n)$ time, $O(1)$ space).
