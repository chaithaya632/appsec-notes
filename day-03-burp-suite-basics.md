# Day 3: Burp Suite Setup, Proxy Interception & Repeater

**Date:** December 1, 2026  
**Focus:** Intercepting and modifying live HTTP traffic with Burp Suite Community Edition, launching the initial FastAPI server, and solving Two Sum.

---

## 1. Burp Suite Core Workflow
* **Proxy > Intercept:** Acts as a local Man-in-the-Middle (MITM) proxy (default `127.0.0.1:8080`). Allows pausing outbound requests and inbound responses to inspect, edit, forward, or drop them in real time.
* **Proxy > HTTP History:** Logs every request/response made through Burp's built-in Chromium browser (including background API calls, redirects, and hidden parameters).
* **Repeater (`Ctrl + R`):** Sends a captured request into an isolated tab to replay and tamper with it repeatedly without re-clicking through the UI.

---

## 2. What to Test First in Burp Repeater
When auditing an endpoint in Repeater, systematically tamper with:
1. **Query & Path Parameters:** Change integers to strings, negative numbers, or special characters (`'`, `"`, `../`) to test type validation and trigger verbose error messages.
2. **HTTP Methods:** Swap `GET` $\leftrightarrow$ `POST` $\leftrightarrow$ `PUT` to check for method-based access control flaws.
3. **Headers:** Inspect `Host`, `Origin`, `Referer`, `Cookie`, and `Authorization` headers to see how the server handles unexpected or missing values.
4. **Response Inspection:** Watch status code changes (`200` vs `403` vs `422` vs `500`), response length differences, and leaked stack traces or server banners.

---

## 3. FastAPI Validation Takeaway (AppSec View)
Built the initial `secure-task-api` skeleton with Python type hints (`task_id: int`, `skip: int = 0`, `limit: int = 10`):
* FastAPI automatically validates path and query parameters before the route handler runs.
* Passing invalid types (e.g., `/tasks/abc`) returns a structured `422 Unprocessable Entity` instead of crashing with a `500` or leaking a raw traceback.

---

## 4. Day 3 Progress
* Launched Burp Suite Community Edition, intercepted live traffic, and practiced modifying requests in Burp Repeater.
* Initialized FastAPI (`main.py`), tested path/query validation via `/docs`, and froze dependencies in `requirements.txt`.
* Solved **Two Sum** (LeetCode 1) in Python using a one-pass Hash Map ($O(n)$ time, $O(n)$ space).
