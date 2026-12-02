# Day 4: Path Traversal, Burp Repeater Tampering & Pydantic Validation

**Date:** December 2, 2026  
**Focus:** File Path Traversal exploitation & remediation, strict Pydantic schemas in FastAPI, and Group Anagrams ($O(m \cdot n)$).

---

## 1. Path Traversal (Directory Traversal)
**Root Cause:** User-controlled input (like a `filename` query parameter) is concatenated directly into a server-side filesystem path without canonicalization or boundary checks. An attacker uses dot-dot-slash sequences (`../`) to escape the intended directory and read arbitrary files on the server.

### Lab Completed: *File path traversal, simple case* (PortSwigger Apprentice)
1. Browsed the target application through Burp's built-in browser and enabled images in **Proxy > HTTP history**.
2. Located the image fetch request:
   ```http
   GET /image?filename=21.jpg HTTP/2
   ```
3. Sent the request to **Burp Repeater** (`Ctrl + R`) and replaced the `filename` parameter with a traversal payload:
   ```http
   GET /image?filename=../../../etc/passwd HTTP/2
   ```
4. The server returned `200 OK` with the contents of `/etc/passwd`, confirming arbitrary file read.

---

## 2. Remediation in Python (`pathlib`)
Never trust raw filenames or rely on simple string stripping (which can be bypassed with `....//` or URL encoding). Instead, resolve the canonical absolute path and verify it stays inside the intended base directory:

```python
from pathlib import Path

BASE_DIR = Path("/var/www/images").resolve()

def get_safe_file_path(filename: str) -> Path:
    target_path = (BASE_DIR / filename).resolve()
    if not target_path.is_relative_to(BASE_DIR):
        raise ValueError("Path traversal attempt detected")
    return target_path
```
* **Best Defense:** Avoid passing user-supplied filenames to the filesystem altogether—map files to random UUIDs or database IDs.

---

## 3. FastAPI AppSec Takeaway (Pydantic Schemas)
* **`TaskCreate` / `TaskUpdate` (`BaseModel` + `Field`):** Enforces strict types and length bounds (`min_length`, `max_length`), rejecting malformed or oversized payloads with `422 Unprocessable Entity` before business logic executes.
* **`response_model=TaskResponse`:** Explicitly filters outbound JSON fields, preventing **Excessive Data Exposure** (such as accidentally returning internal metadata or password hashes).

---

## 4. Day 4 Progress
* Solved PortSwigger Apprentice Lab: *File path traversal, simple case* via Burp Repeater.
* Added Pydantic `TaskCreate`, `TaskUpdate`, and `TaskResponse` schemas to `secure-task-api`.
* Solved **Group Anagrams** (LeetCode 49) in Python using a 26-character count tuple as a Hash Map key ($O(m \cdot n)$ time, $O(m \cdot n)$ space).
