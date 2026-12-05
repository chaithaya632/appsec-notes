# Day 7: Broken Access Control, Modular FastAPI Refactor & Valid Sudoku

**Date:** December 5, 2026  
**Focus:** Vertical privilege escalation via unprotected admin URLs, refactoring `secure-task-api` into modular routers/schemas, and solving Valid Sudoku ($O(1)$ space/time).

---

## 1. Broken Access Control (OWASP #1)
**Root Cause:** Relying on "security by obscurity"—such as hiding admin endpoints in `robots.txt` or client-side JavaScript—instead of enforcing server-side authentication and authorization checks on every protected route.

### Labs Completed (PortSwigger Apprentice)
1. **Unprotected admin functionality:**
   * Requested `/robots.txt` and discovered a disallowed path: `/administrator-panel`.
   * Navigated directly to `/administrator-panel` without admin credentials and deleted user `carlos`.
2. **Unprotected admin functionality with unpredictable URL:**
   * Inspected the home page HTML/JavaScript source in Burp's **Proxy > HTTP history**.
   * Found the hardcoded admin path inside an inline `<script>` block, accessed it directly, and deleted user `carlos`.

---

## 2. Remediation & AppSec Rules
* **Deny by Default:** Every sensitive route must explicitly verify both **authentication** (who the user is) and **authorization** (whether their role/ownership allows the action) on the server.
* **Never Trust Client-Side Hiding:** `robots.txt`, hidden UI buttons, and obfuscated URLs are trivial to discover and provide zero security.
* **Centralized Auth Middleware / Dependencies:** In FastAPI, enforce role checks via reusable `Depends(...)` dependencies attached at the router or endpoint level so no admin route is left unprotected.

---

## 3. FastAPI Modular Refactor (`secure-task-api`)
Split the single-file prototype into a scalable package layout ahead of Week 2 (SQLAlchemy) and Week 3 (JWT Auth):
```text
secure-task-api/
└── app/
    ├── __init__.py
    ├── main.py          # FastAPI app, global 500 exception handler, include_router()
    ├── routers/
    │   ├── __init__.py
    │   └── tasks.py     # APIRouter(prefix="/tasks", tags=["tasks"]) with CRUD routes
    └── schemas/
        ├── __init__.py
        └── task.py      # TaskCreate, TaskUpdate, TaskResponse Pydantic models
```

---

## 4. Day 7 & Week 1 Wrap-Up
* Solved PortSwigger Apprentice Labs: *Unprotected admin functionality* and *Unprotected admin functionality with unpredictable URL*.
* Refactored `secure-task-api` into modular `app/routers/` and `app/schemas/` packages and regression-tested all CRUD routes and error handlers via `fastapi dev app/main.py`.
* Solved **Valid Sudoku** (LeetCode 36) in Python using `collections.defaultdict(set)` and `(r // 3, c // 3)` sub-box coordinate mapping.
