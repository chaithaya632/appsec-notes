# Day 8: SQL Injection Basics, SQLite/SQLAlchemy & Longest Consecutive Sequence

**Date:** December 6, 2026  
**Focus:** Classic SQL Injection exploitation & parameterized query remediation, migrating `secure-task-api` to SQLite + SQLAlchemy, and solving Longest Consecutive Sequence ($O(n)$).

---

## 1. SQL Injection (SQLi)
**Root Cause:** User-controlled input is concatenated directly into a SQL query string. Attackers break out of string literals (`'`), inject boolean logic (`OR 1=1`), and comment out the rest of the query (`--`) to bypass filters or authentication.

### Labs Completed (PortSwigger Apprentice)
1. **SQL injection vulnerability in WHERE clause allowing retrieval of hidden data:**
   * Intercepted the category filter request in Burp Repeater and injected `' OR 1=1--` into the `category` parameter.
   * Bypassed the `AND released = 1` condition, returning all unreleased products.
2. **SQL injection vulnerability allowing login bypass:**
   * Intercepted the login `POST` request and injected `administrator'--` into the `username` field.
   * Commented out the password verification clause and logged in as `administrator` without a password.

---

## 2. Remediation in Python (`sqlite3` & SQLAlchemy)
Never build SQL queries with f-strings or `+` concatenation. Use parameterized queries (prepared statements) or ORM methods so user input is strictly treated as data, never executable SQL:

```python
import sqlite3

# VULNERABLE: string interpolation allows ' OR 1=1-- injection
cursor.execute(f"SELECT * FROM tasks WHERE title = '{title}'")

# SAFE: parameterized query binds user input safely
cursor.execute("SELECT * FROM tasks WHERE title = ?", (title,))
```
* **FastAPI + SQLAlchemy:** Using SQLAlchemy ORM queries (`db.query(Task).filter(Task.id == task_id).first()`) automatically parameterizes inputs under the hood.

---

## 3. FastAPI Database Migration (`secure-task-api`)
* Added `app/database.py` with SQLite engine (`sqlite:///./tasks.db`), `SessionLocal`, and a `get_db()` `yield` dependency for clean per-request session lifecycle management.
* Added `app/models/task.py` defining the `Task` ORM table (`id`, `title`, `description`, `completed`).
* Migrated `POST /tasks` and `GET /tasks` from the in-memory dictionary to persistent SQLAlchemy ORM queries.

---

## 4. Day 8 Progress
* Solved PortSwigger Apprentice Labs: *SQL injection vulnerability in WHERE clause allowing retrieval of hidden data* and *SQL injection vulnerability allowing login bypass*.
* Set up SQLite + SQLAlchemy in `secure-task-api` and migrated `POST`/`GET` endpoints to persistent storage.
* Solved **Longest Consecutive Sequence** (LeetCode 128) in Python using a Hash Set to detect sequence starts (`(n - 1) not in num_set`) in $O(n)$ time and $O(n)$ space.
