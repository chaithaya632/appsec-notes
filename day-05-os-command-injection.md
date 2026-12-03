# Day 5: OS Command Injection, FastAPI CRUD & Bucket Sort

**Date:** December 3, 2026  
**Focus:** OS Command Injection exploitation & remediation, in-memory CRUD endpoints in FastAPI, and Top K Frequent Elements ($O(n)$ Bucket Sort).

---

## 1. OS Command Injection
**Root Cause:** User-controlled input is concatenated directly into a system shell command without parameterization or strict validation. An attacker injects shell metacharacters (`;`, `|`, `&&`, `||`, `$(...)`) to break out of the intended command and execute arbitrary OS commands on the server.

### Lab Completed: *OS command injection, simple case* (PortSwigger Apprentice)
1. Browsed a product page in Burp's built-in browser and clicked **Check stock**.
2. Captured the `POST /product/stock` request in **Proxy > HTTP history** and sent it to **Burp Repeater** (`Ctrl + R`).
3. Modified the `storeId` parameter in the request body to inject `whoami`:
   ```http
   productId=1&storeId=1|whoami
   ```
4. The server executed `whoami` and returned the current OS user in the response, confirming Remote Code Execution (RCE).

---

## 2. Remediation in Python (`subprocess`)
Never pass user input into a shell string with `shell=True`. Pass arguments as a list with `shell=False` and validate input types strictly:

```python
import subprocess

# VULNERABLE: shell=True allows | ; && to execute arbitrary commands
subprocess.run(f"stockreport.sh {product_id} {store_id}", shell=True)

# SAFE: parameterized list with shell=False (metacharacters are treated as literal strings)
subprocess.run(
    ["/usr/local/bin/stockreport.sh", str(product_id), str(store_id)],
    shell=False,
    check=True,
)
```
* **Defense in Depth:** Enforce strict allowlists or integer type validation (e.g., Pydantic `int` fields) before passing values to any OS-level API.

---

## 3. FastAPI AppSec Takeaway (In-Memory CRUD)
* Wired up `POST /tasks` (`201 Created`), `GET /tasks`, `GET /tasks/{task_id}`, `PUT`/`PATCH /tasks/{task_id}`, and `DELETE /tasks/{task_id}`.
* Used `.model_dump(exclude_unset=True)` on partial updates so clients can only modify explicitly allowed fields defined in `TaskUpdate`, preventing mass assignment.
* Proxied `curl` requests through Burp (`curl -x http://127.0.0.1:8080 ...`) to inspect raw API traffic and status codes.

---

## 4. Day 5 Progress
* Solved PortSwigger Apprentice Lab: *OS command injection, simple case* via Burp Repeater.
* Implemented full in-memory CRUD endpoints in `secure-task-api` and verified them with `curl` and Burp Suite.
* Solved **Top K Frequent Elements** (LeetCode 347) in Python using Bucket Sort ($O(n)$ time, $O(n)$ space).
