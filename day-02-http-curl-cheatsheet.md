# Day 2: HTTP Methods, Status Codes, Cookies & `curl` Cheatsheet

**Date:** November 30, 2026  
**Focus:** HTTP state management, cookie security attributes, status codes, Git branching, and Python `venv` setup.

---

## 1. HTTP Methods & Safety/Idempotency
| Method | Purpose | Safe? | Idempotent? | AppSec Relevance |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | Retrieve data | Yes | Yes | Never pass secrets/tokens in URLs (leaks in logs/history); check for IDOR |
| `POST` | Create resource / submit data | No | No | Primary target for SQLi, CSRF, mass assignment, and auth bypass |
| `PUT` | Replace entire resource | No | Yes | Check for unauthorized overwrites and missing object ownership checks |
| `PATCH` | Partially update resource | No | No | Watch for mass assignment (e.g., modifying `role` or `is_admin`) |
| `DELETE` | Remove resource | No | Yes | High-impact target for broken access control (IDOR/BOLA) |
| `OPTIONS` | Inspect allowed methods / CORS preflight | Yes | Yes | Reveals supported HTTP methods and CORS policy |

---

## 2. Key HTTP Status Codes
* **`200 OK` / `201 Created` / `204 No Content`:** Request succeeded.
* **`301 Moved Permanently` / `302 Found` / `307 Temporary Redirect`:** Redirects — check `Location` header for Open Redirects.
* **`400 Bad Request`:** Malformed syntax or failed input validation.
* **`401 Unauthorized`:** Missing or invalid authentication (who are you?).
* **`403 Forbidden`:** Authenticated, but lacks permission (you aren't allowed here).
* **`404 Not Found`:** Resource doesn't exist (sometimes returned instead of `403` to prevent resource enumeration).
* **`422 Unprocessable Entity`:** Valid JSON syntax, but failed schema/type validation (FastAPI default).
* **`429 Too Many Requests`:** Rate limiting triggered.
* **`500 Internal Server Error`:** Unhandled server exception — often hints at injection or logic flaws.

---

## 3. Cookie Security Flags
HTTP is stateless; servers track sessions using `Set-Cookie` (response) and `Cookie` (request):
* **`HttpOnly`:** Blocks client-side JavaScript (`document.cookie`) from reading the cookie — mitigates session hijacking via XSS.
* **`Secure`:** Restricts the browser to sending the cookie only over HTTPS.
* **`SameSite`:** Controls cross-site cookie transmission to mitigate CSRF:
  * `Strict` — never sent on cross-site requests.
  * `Lax` — sent on top-level cross-site `GET` navigations, blocked on cross-site `POST`.
  * `None` — sent everywhere (requires `Secure`).

---

## 4. AppSec `curl` Cheatsheet
```bash
# Verbose DNS, TLS, request & response headers
curl -v https://example.com

# Fetch response headers only
curl -I https://example.com

# Follow redirects automatically
curl -L https://google.com

# Send a JSON POST request with custom headers
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Test task"}'

# Save cookies to a file (-c) and send them on the next request (-b)
curl -c cookies.txt -X POST https://example.com/login -d "user=test&pass=123"
curl -b cookies.txt https://example.com/dashboard
```

---

## 5. Day 2 Progress
* Configured `.venv` and `.gitignore` in `secure-task-api` using a Git feature branch.
* Solved **Valid Anagram** (LeetCode 242) in Python using a frequency Hash Map ($O(n + m)$ time).
