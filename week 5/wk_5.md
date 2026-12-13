# TechBiz Ethical Hacking Internship — Week 5

> **Track:** Ethical Hacking | **Intern:** Ahmed | **Period:** Week 5

---

## Overview

Week 5 moves into hands-on exploitation of DVWA itself. Task 13 and Task 14 attack the two most common web injection classes — SQL Injection and Cross-Site Scripting — while Task 15 shifts from injection to authentication, brute-forcing real credentials with Hydra against both a network service and a web login form. Together the three tasks cover data extraction, client-side script execution, and credential attacks — the three attack paths the OWASP Top 10 research in Week 4 identified as most common in real breaches.

---

## Task 13 — SQL Injection (Hands-on with DVWA)

**Target:** DVWA on Metasploitable 2 — `192.168.56.107`

### What I Did

Exploited DVWA's SQL Injection module at Low security, moving from a basic authentication-bypass payload through to a full UNION-based data extraction of the application's user table and password hashes.

### Steps & Findings

| Step | Technique | Result |
|------|-----------|--------|
| 1 | Basic auth bypass (`' OR '1'='1`) | Confirmed the input field is directly concatenated into the SQL query — all 5 DVWA users dumped |
| 2 | Column-count discovery via `ORDER BY` | Established the query returns 2 columns (described in the report; not re-screenshotted) |
| 3 | UNION-based table/column discovery via `information_schema.columns` | Revealed the real schema: `user_id`, `first_name`, `last_name`, `user`, `password`, `avatar` |
| 4 | Full UNION dump of users + password hashes | Extracted all 5 accounts with their MD5 password hashes |

### Extracted Credentials

| User | Password Hash (MD5) |
|------|---------------------|
| admin | `5f4dcc3b5aa765d61d8327deb882cf99` (= "password") |
| gordonb | `e99a18c428cb38d5f260853678922e03` |
| 1337 | `8d3533d75ae2c3966d7e0d4fceb7b2cb` |
| pablo | `0d107d09f5bbe40cade3de5c71e9e9b7` |
| smithy | `5f4dcc3b5aa765d61d8327deb882cf99` (= "password", same as admin) |

Both `admin` and `smithy` share the identical hash, confirming they use the same weak password without ever needing to crack either hash — hash reuse itself is a direct signal of a shared weak password.

### Remediation

Parameterized queries / prepared statements, input validation, least-privilege database accounts, strong password hashing (bcrypt/argon2, not raw MD5), generic error messages, and a WAF as a defense-in-depth layer.

### TryHackMe Status

Two rooms (SQL Injection, SQLi Lab) at 100%

---

## Task 14 — Cross-Site Scripting (XSS) — DVWA

**Target:** DVWA on Metasploitable 2 — `192.168.56.107`

### What I Did

Exploited both Reflected and Stored XSS on DVWA at Low security, then demonstrated session-cookie theft as the real-world impact of an XSS finding rather than treating the alert box as the end goal.

### Reflected vs Stored XSS

| Type | Where | Proof |
|------|-------|-------|
| Reflected | GET `name` parameter, unescaped `echo` in DVWA's PHP source | Payload in the URL triggers an alert immediately; confirmed by viewing the vulnerable PHP source directly |
| Stored | Guestbook message field | Payload submitted once, then triggered again on two separate page reloads with **no new payload in the URL** — proof the script is persisted server-side, not just reflected |

### Impact — Session Hijacking

Used `document.cookie` inside the injected script to pull the live session cookie value (`security=low; PHPSESSID=...`). This is the practical consequence of XSS: an attacker doesn't need the alert box, they need the cookie, and once it's exfiltrated the attacker can impersonate the logged-in session.

### Remediation

| Control | Why it works |
|---|---|
| Output encoding / `htmlspecialchars` | Neutralizes `<script>` tags before they reach the browser as executable HTML |
| Input validation | Rejects obviously malicious input server-side before it's ever stored |
| Content Security Policy (CSP) | Blocks inline scripts from executing even if one slips through |
| `HttpOnly` cookie flag | Prevents JavaScript (including an injected XSS payload) from reading the session cookie at all |
| Framework auto-escaping | Modern frameworks escape output by default, closing this class of bug structurally |
| Sanitize on output, not just on input | Catches payloads that enter through other channels (API, import) before input validation ever saw them |

### TryHackMe Status

XSS room 100%.

---

## Task 15 — Brute Force & Authentication Attacks (Hydra)

**Targets:** FTP (port 21) and DVWA Brute Force page — `192.168.56.107`

### What I Did

Brute-forced two different login surfaces with Hydra: a network service (FTP) and a web login form (DVWA's Brute Force page), including the real experience of running the full 14-million-entry `rockyou.txt` wordlist unscoped before correcting the approach.

### First Attempt — Full rockyou.txt Against FTP

```bash
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt 192.168.56.107 ftp -t 4
```

Hydra reported **57,377,596 total login tries** (4 usernames × ~14.3M passwords). Left running for about an hour with no result — not a tool failure, simply the real arithmetic of an unscoped wordlist attack.

### Second Attempt — Corrected, Targeted Approach

```bash
head -n 100 rockyou.txt > sample.txt
echo msfadmin >> sample.txt
hydra -l msfadmin -P sample.txt 192.168.56.107 ftp -t 4 -f
```

Finished in under 2 minutes: **`msfadmin : msfadmin`** valid on FTP. The `-f` flag (stop on first success) and scoping to one known username turned an impractical attack into a fast one.

### DVWA Brute Force Page (`http-get-form`)

Tested 5 common passwords against the `admin` account on DVWA's login form. Hydra did not stop at the first hit — it tested all 5 and reported **every single one as valid** (`password123`, `password`, `123456`, `letmein`, `admin`), proving DVWA's Brute Force page at Low security has **no account lockout** at all.

### Defense / Password Policy

| Control | Why it works |
|---|---|
| Account lockout after N failed attempts | Turns an unlimited attack into a handful of guesses |
| Rate limiting / progressive delay | Makes a 14M-entry wordlist attack take years instead of minutes |
| Strong, unique passwords (not in rockyou.txt) | Anything in a known leaked list is crackable almost instantly |
| Multi-factor authentication (MFA) | Neutralizes brute force even against a correctly guessed password |
| CAPTCHA on login forms | Blocks automated tools like Hydra from submitting at all |
| Monitoring and alerting on failed logins | Turns a silent attack into a visible, responsible one |

### TryHackMe Status

Hydra room at 100%, Brute It room at 100%

---

## What I Learned — Week 5 Summary

| Task | Key Takeaway |
|------|---------------|
| Task 13 | Two accounts sharing the same password hash is itself proof of a shared weak password — no cracking required to draw that conclusion |
| Task 13 | UNION-based injection via `information_schema.columns` is how an attacker maps an unknown database schema before extracting anything |
| Task 14 | Reflected vs Stored XSS is proven by behavior, not code — triggering the payload again after a reload with no new URL parameter is the real test for Stored |
| Task 14 | XSS's real danger is cookie theft, not the alert box — `document.cookie` turns a script-injection bug into session hijacking |
| Task 14 | `HttpOnly` on the session cookie is the single control that would have stopped the cookie-theft demo outright |
| Task 15 | Hydra's own `[DATA]` line (total attempt count) tells you whether a run is even feasible before you commit to waiting on it |
| Task 15 | The `-f` flag matters — without it, Hydra keeps testing every password even after a valid one is found, which is exactly how DVWA's lack of lockout was confirmed |
| Task 15 | Metasploitable's default `msfadmin:msfadmin` credential is a textbook case of a weak, well-known password surviving in a live (if deliberately vulnerable) system |

---

## Deliverables

| Task | Report File | Status |
|------|------------|--------|
| Task 13 | `report 1.pdf` | Submitted |
| Task 14 | `report 2.pdf` | Submitted |
| Task 15 | `report 3.pdf` | Submitted |

---

*Ahmed · TechBiz Internship — Ethical Hacking · Week 5*
