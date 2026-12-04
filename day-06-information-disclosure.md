# Day 6: Information Disclosure, Safe Error Handling & Prefix/Postfix Products

**Date:** December 4, 2026  
**Focus:** Exploiting verbose error messages and debug pages in PortSwigger, hardening FastAPI with custom `HTTPException` and global exception handlers, and solving Product of Array Except Self ($O(n)$).

---

## 1. Information Disclosure
**Root Cause:** Applications leak sensitive technical details—such as stack traces, framework versions, environment variables, or backup files—through unhandled exceptions, forgotten debug endpoints, or HTML comments. Attackers use these leaks to map out the tech stack and chain into targeted exploits.

### Labs Completed (PortSwigger Apprentice)
1. **Information disclosure in error messages:**
   * Captured `GET /product?productId=1` in Burp Repeater and replaced `1` with a non-integer string (`"example"`).
   * Triggered a verbose stack trace that exposed the underlying Apache Struts version.
2. **Information disclosure on debug page:**
   * Inspected the HTML source in Burp HTTP history and found an HTML comment pointing to `/cgi-bin/phpinfo.php`.
   * Requested the debug endpoint in Repeater and extracted the `SECRET_KEY` environment variable.

---

## 2. Remediation in FastAPI (`HTTPException` + Global Handler)
Never expose raw Python tracebacks to API clients. Return structured `404` responses for missing resources and catch unexpected `500` errors globally while logging full details server-side:

```python
import logging
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse

logger = logging.getLogger(__name__)
app = FastAPI()

@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500, content={"detail": "Internal server error"})
```
* **Defense in Depth:** Disable debug mode in production, strip HTML comments/debug routes before deployment, and use `HTTPException(status_code=404, detail="Task not found")` for missing IDs.

---

## 3. Day 6 Progress
* Solved PortSwigger Apprentice Labs: *Information disclosure in error messages* and *Information disclosure on debug page*.
* Hardened `secure-task-api` with `HTTPException` (`404`) and a global `500` exception handler with server-side `logging`, verified in Burp Repeater.
* Solved **Product of Array Except Self** (LeetCode 238) in Python using Prefix/Postfix products ($O(n)$ time, $O(1)$ extra space).
