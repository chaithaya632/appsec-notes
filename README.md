# Day 1: Web Fundamentals, DNS Resolution & Raw HTTP Anatomy

**Date:** November 29, 2026  
**Focus:** TCP/IP, DNS lookup chain, HTTP/1.1 vs. HTTP/2, Linux networking basics, and dissecting a live HTTPS request via `curl -v`.

---

## 1. TCP/IP & Common Ports

Before any HTTP data moves, the client and server establish a reliable connection using the **TCP 3-Way Handshake**:
1. **SYN:** Client sends a synchronize packet to the server's port.
2. **SYN-ACK:** Server acknowledges and responds with its own synchronize packet.
3. **ACK:** Client acknowledges, and the TCP connection is established.

### Common Ports to Know
| Port | Protocol / Service | Security Relevance |
| :--- | :--- | :--- |
| `22` | SSH | Remote server administration; target for brute-force / key auth |
| `53` | DNS (TCP/UDP) | Domain resolution; zone transfers, DNS tunneling |
| `80` | HTTP | Unencrypted web traffic; susceptible to MITM |
| `443` | HTTPS (HTTP over TLS) | Encrypted web traffic |
| `3306` | MySQL | Database service (should never be exposed publicly) |
| `5432` | PostgreSQL | Database service (should never be exposed publicly) |
| `8000` / `8080` | Dev / Proxy Servers | Common FastAPI/uvicorn and Burp Suite proxy ports |

---

## 2. DNS Resolution Flow

When requesting `https://google.com`, the domain name is resolved to an IP address in this order:

1. **Browser Cache:** Checks if the browser recently resolved `google.com`.
2. **OS Cache & `/etc/hosts`:** Checks the local operating system cache and static host overrides.
3. **Recursive Resolver (ISP / `8.8.8.8` / `1.1.1.1`):** Queries the DNS hierarchy on the client's behalf if not cached.
4. **Root Nameserver (`.`):** Directs the resolver to the `.com` TLD nameserver.
5. **TLD Nameserver (`.com`):** Directs the resolver to Google's authoritative nameservers.
6. **Authoritative Nameserver:** Returns the final `A` (IPv4) and `AAAA` (IPv6) records.

---

## 3. Raw HTTP Anatomy (HTTP/1.1 vs. HTTP/2)

### HTTP/1.1 Request Structure (Plain Text)
```http
GET /search?q=appsec HTTP/1.1
Host: google.com
User-Agent: curl/8.22.0
Accept: */*

```
* **Request Line:** Method (`GET`), Path (`/search?q=appsec`), Version (`HTTP/1.1`).
* **Headers:** Key-value metadata (`Host` is mandatory in HTTP/1.1 for virtual hosting).
* **Blank Line (`\r\n`):** Separates headers from the optional request body.

### HTTP/1.1 vs. HTTP/2
* **HTTP/1.1:** Plain-text protocol; processes one request/response per TCP connection at a time (head-of-line blocking).
* **HTTP/2 (`h2`):** Binary framing, header compression (HPACK), and **multiplexing** (multiple concurrent streams over a single TCP connection). Uses pseudo-headers (`:method`, `:scheme`, `:authority`, `:path`).

---

## 4. Annotated `curl -v https://google.com` Output

### Phase A: DNS Resolution & IPv6-to-IPv4 Fallback
```text
* Host google.com:443 was resolved.
* IPv6: 2404:6800:4007:835::200e
* IPv4: 142.251.222.206
*   Trying [2404:6800:4007:835::200e]:443...
* Immediate connect fail for 2404:6800:4007:835::200e: Network is unreachable
*   Trying 142.251.222.206:443...
```
* **What happened:** DNS returned both IPv6 (`AAAA`) and IPv4 (`A`) records. `curl` attempted IPv6 first, hit `Network is unreachable`, and automatically fell back to IPv4 (`142.251.222.206:443`) to complete the TCP 3-way handshake.

### Phase B: TLS 1.3 Handshake & ALPN Negotiation
```text
* ALPN: curl offers h2,http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* SSL Trust Anchors:
*   CAfile: /etc/ssl/certs/ca-certificates.crt
*   CApath: /etc/ssl/certs
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768 / id-ecPublicKey
* ALPN: server accepted h2
```
* **ALPN:** `curl` offered HTTP/2 (`h2`) and HTTP/1.1; the server selected `h2`.
* **Cryptography:** Negotiated **TLS 1.3** with `TLS_AES_256_GCM_SHA384` and **`X25519MLKEM768`** (a hybrid post-quantum key exchange combining classical X25519 with ML-KEM-768).

### Phase C: Server Certificate Verification
```text
* Server certificate:
*  subject: CN=*.google.com
*  start date: Nov  3 08:26:50 2026 GMT
*  expire date: Jan 26 08:26:49 2027 GMT
*  issuer: C=US; O=Google Trust Services; CN=WE2
*  subjectAltName: "google.com" matches cert's "google.com"
* OpenSSL verify result: 0
* SSL certificate verified via OpenSSL.
```
* **AppSec Takeaway:** OpenSSL validated the certificate chain against `/etc/ssl/certs/ca-certificates.crt`, checked validity dates, and confirmed `google.com` matches `subjectAltName` to prevent MITM impersonation.

### Phase D: HTTP/2 Request (`>`)
```text
* [HTTP/2] [1] OPENED stream for https://google.com/
> GET / HTTP/2
> Host: google.com
> User-Agent: curl/8.22.0
> Accept: */*
```
* `>` shows outbound data from client to server. `curl` opened HTTP/2 stream `[1]` for `GET /`.

### Phase E: HTTP/2 Response (`<`) & Security Headers
```text
< HTTP/2 301
< location: https://www.google.com/
< content-type: text/html; charset=UTF-8
< content-security-policy-report-only: object-src 'none';base-uri 'self';script-src 'nonce-02fBRY-ne9GVLtOvafYHOg' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp
< date: Sun, 29 Nov 2026 14:58:23 GMT
< expires: Tue, 29 Dec 2026 14:58:23 GMT
< cache-control: public, max-age=2592000
< server: gws
< content-length: 220
< x-xss-protection: 0
```
* **`HTTP/2 301` + `location`:** Permanent redirect to `https://www.google.com/` (`curl` requires `-L` to follow redirects).
* **`content-security-policy-report-only`:** Monitors XSS policy violations using a cryptographic `nonce` and `'strict-dynamic'` without breaking page execution.
* **`server: gws`:** Minimal server banner (Google Web Server) that avoids leaking exact software version numbers.
* **`x-xss-protection: 0`:** Explicitly disables the deprecated browser XSS auditor in favor of CSP.

---

## 5. Day 1 CLI Commands Practiced
* `curl -v https://google.com` — Verbose DNS, TCP, TLS, and HTTP inspection.
* `ss -tulpn` — View active listening TCP/UDP sockets and processes.
* `grep -rn "keyword" .` — Recursive text search with line numbers.
* `chmod 600 <file>` / `chmod 755 <script>` — Enforce least-privilege file permissions.
* `ssh-keygen -t ed25519` — Generate SSH keys for GitHub authentication.
