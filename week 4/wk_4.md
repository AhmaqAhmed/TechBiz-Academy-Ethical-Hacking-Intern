# TechBiz Ethical Hacking Internship — Week 4

> **Track:** Ethical Hacking | **Intern:** Ahmed | **Period:** Week 4

---

## Overview

Week 4 moves from scanning/enumeration into understanding the web application layer itself and the tooling used to attack it. Task 11 builds the HTTP foundation and introduces Burp Suite as the core interception proxy used for the rest of the internship. Task 12 steps back to frame the vulnerability landscape with the OWASP Top 10, mapping each category to real breaches and to what was actually observed in the lab. Task 10 returns to the host level with a full Nmap vulnerability scan, turning the open ports mapped in Week 3 into confirmed, CVE-backed findings.

---

## Task 10 — Vulnerability Scanning Basics

**Target:** Metasploitable 2 — `192.168.56.107`

### What I Did

Ran Nmap's NSE `--script vuln` category against the full target host to move from "what ports are open" to "what is actually exploitable." The scan took about 7.5 minutes across 24 open ports, with long silent gaps that are expected behavior for this script category (most NSE vuln scripts only print once a check finishes), not a freeze.

```bash
nmap --script vuln 192.168.56.107 | tee /tmp/vuln_scan.txt
```

### Key Findings

| Finding | CVE | Severity |
|---------|-----|----------|
| vsFTPd 2.3.4 backdoor — scan itself triggered a remote shell returning `uid=0(root)` | CVE-2011-2523 | **Critical** — unauthenticated remote root |
| RMI registry default config allows remote class loading | — | High — remote code execution |
| SSL POODLE | CVE-2014-3566 | High — MITM traffic decryption |
| Anonymous Diffie-Hellman key exchange | — | High — no server auth in key exchange |
| DHE_EXPORT downgrade (Logjam) | CVE-2015-4000 | High — forces 512-bit breakable crypto |
| Weak DH group strength | — | Medium — passive eavesdropping risk |
| http-slowloris-check | CVE-2007-6750 | Medium — low-bandwidth DoS |
| CSRF on DVWA login.php and TWiki pages | — | Medium — no anti-CSRF token |
| TRACE method enabled | — | Medium — cross-site tracing (XST) |
| http-enum: phpMyAdmin, TWiki, ~20 guessed /admin paths | — | Low/informational |
| JSESSIONID issued without httponly flag | — | Low — cookie theft via XSS if combined |

### Why Severity Matters, Not Just Presence

A scan like this returns 15+ "VULNERABLE" lines, but they are not equally urgent. The vsFTPd backdoor alone — unauthenticated, zero user interaction, direct root — outweighs every other finding combined. Prioritization was done by actual impact (critical → high → medium → informational) rather than by scan order.

### TryHackMe Room

| Room | Status |
|------|--------|
| Vulnerabilities 101 | Completed, 100% (Tasks 1–3 completed) |

---

## Task 11 — How the Web Works + Burp Suite Intro

**Target:** DVWA on Metasploitable 2 — `192.168.56.107`

### What I Did

Covered core HTTP concepts (request/response structure, GET vs POST, status codes, cookies/sessions) then set up Burp Suite Community Edition as an intercepting proxy in front of DVWA. Captured and manually replayed real login requests through Burp's Proxy and Repeater tools.

### Tools & Concepts

| Tool / Concept | What It Showed |
|---|---|
| Burp Proxy (intercept) | Raw HTTP request as the browser sends it, before the server sees it |
| Burp Repeater | Manually edit and resend a captured request to observe how the server reacts to changes |
| HTTP history / Inspector | Full header and cookie breakdown of each request/response pair |
| Status codes observed | 200 (OK), 302 (redirect on bad login) |
| Session mechanics | `PHPSESSID` and DVWA's `security` cookie tracked across requests |

### Key Findings

- Captured a DVWA login POST in Burp Proxy, then edited and resent it via Repeater — an intentionally wrong password still returned a 302 redirect, confirming the server-side auth check.
- Intercepted a GET request to DVWA's SQL Injection page and inspected the cookies being sent — `security=low` and a live `PHPSESSID`, confirming session state travels in plain cookies with no additional protection at this security level.
- Resent an existing request with a modified `id` parameter via Repeater to observe how DVWA's backend responds to parameter changes — the first hands-on parameter manipulation of the internship.

### TryHackMe Status

| Burp Suite: Repeater | Completed, 100% |
| Web Application Basics | Completed, 100% |

---

## Task 12 — OWASP Top 10: Web Vulnerabilities Overview

### What I Did

Researched the OWASP Top 10 (2021 list, the task's nominal scope) and cross-checked it against the 2025 revision, since the assigned TryHackMe rooms are built around the newer list. Went deep on the top 3 categories with attack/prevention breakdowns, tied one real-world breach to each of the 10 categories, and mapped DVWA's own modules back to the categories they represent.

### OWASP Top 10 (2021)

| Rank | Category | Real Breach Example |
|------|----------|---------------------|
| A01 | Broken Access Control | First American Financial (65M documents exposed via IDOR) |
| A02 | Cryptographic Failures | LinkedIn (unsalted SHA-1 password hashes leaked) |
| A03 | Injection | Heartland Payment Systems (SQLi, 130M+ cards) |
| A04 | Insecure Design | Zoom (2020 design flaws enabling meeting hijacking) |
| A05 | Security Misconfiguration | Accenture (unsecured S3 buckets) |
| A06 | Vulnerable & Outdated Components | Equifax (unpatched Apache Struts, 147M records) |
| A07 | Identification & Authentication Failures | 23andMe (credential stuffing, 2023) |
| A08 | Software & Data Integrity Failures | SolarWinds (supply-chain compromise) |
| A09 | Security Logging & Monitoring Failures | Target (2013 breach — alerts were raised but ignored) |
| A10 | Server-Side Request Forgery (SSRF) | Capital One (SSRF against AWS metadata endpoint) |

### 2021 → 2025 Changes

The 2025 list keeps Broken Access Control at #1 but merges SSRF into it, moves Security Misconfiguration up, renames A07/A09, and introduces two new categories: **Software Supply Chain Failures** and **Mishandling of Exceptional Conditions**.

### DVWA Module → OWASP Mapping

| DVWA Module | OWASP Category |
|---|---|
| SQL Injection | A03 — Injection |
| XSS (Reflected/Stored) | A03 — Injection |
| Brute Force | A07 — Authentication Failures |
| CSRF | A01 — Broken Access Control |
| File Inclusion | A05 — Security Misconfiguration |
| Command Injection | A03 — Injection |

### What Was Observed in My Own Lab

Burp captures from Task 11 (plain-cookie sessions, unencrypted login POST) were used as a concrete A02/A07 example rather than a textbook description — tying the OWASP framework directly to the DVWA target rather than treating it as an abstract list.

### TryHackMe Status

| OWASP Top 10 2025: IAAA Failures | Completed, 100% |
| OWASP Top 10 2025: Application Design Flaws | Completed, 100% |
| OWASP Top 10 2025: Insecure Data Handling | Completed, 100% |

---

## What I Learned — Week 4 Summary

| Task | Key Takeaway |
|------|---------------|
| Task 10 | `--script vuln` going silent for minutes on a 24-port host is normal — checking `ps aux` or scoping the port list beats assuming it's frozen |
| Task 10 | Not every "VULNERABLE" result is equally dangerous; severity depends on what access it grants, not just whether the scanner flagged it |
| Task 10 | A single outdated package (vsFTPd 2.3.4) can turn an open port into unauthenticated remote root — version-checking is not optional |
| Task 11 | Burp Suite sits between browser and server, so every request can be inspected and replayed before deciding it's "done" |
| Task 11 | A 302 redirect on a failed login is the server-side proof that auth checks happen regardless of what the browser displays |
| Task 11 | Session state in DVWA travels entirely in plain cookies — no extra binding to IP or device at Low security |
| Task 12 | OWASP's list isn't static — 2021 and 2025 differ in real ways (SSRF folded into Broken Access Control, two new categories) |
| Task 12 | Every category maps to an actual large-scale breach — these aren't theoretical risks, they're the root cause of real incidents |
| Task 12 | DVWA's modules map cleanly onto OWASP categories, so lab practice and the framework reinforce each other directly |

---

## Deliverables

| Task | Report File | Status |
|------|------------|--------|
| Task 10 | `report 1.pdf` | Submitted |
| Task 11 | `report 2.pdf` | Submitted |
| Task 12 | `report 3.pdf` | Submitted |

---

*Ahmed · TechBiz Internship — Ethical Hacking · Week 4*
