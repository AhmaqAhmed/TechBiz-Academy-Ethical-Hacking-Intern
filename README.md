# TechBiz Ethical Hacking Internship

> **Intern:** Ahmed | **Track:** Ethical Hacking | **Duration:** 6 Weeks | **Status:** Completed

A full, hands-on ethical hacking internship built around a self-contained virtual lab — Kali Linux as the attacker, Metasploitable 2 as the primary target — progressing from reconnaissance fundamentals through web application exploitation, service-level exploitation with Metasploit, and a final capstone penetration test report.

---

## Lab Environment

| Component | Detail |
|---|---|
| Attacker | Kali Linux — `192.168.56.106` |
| Primary target | Metasploitable 2 — `192.168.56.107` (also hosts DVWA) |
| Secondary targets | TryHackMe rooms (Vulnversity, Kenobi, Metasploit: Introduction, Crack the Hash, etc.) |
| Network | Isolated VirtualBox host-only network (`192.168.56.0/24`), no internet exposure on the target |

---

## Repo Structure

```
├── week 1/
│   ├── task 1/   (thm/, report 1.pdf)
│   ├── task 2/   (thm/, report 2.pdf)
│   ├── task 3/   (kali linux/, thm/, report 3.pdf)
│   └── wk_1.md
├── week 2/
│   ├── task 4/   (linux/, thm/, report 1.pdf)
│   ├── task 5/   (linux/, thm/, report 2.pdf)
│   ├── task 6/   (kali/, thm/, report 3.pdf)
│   └── wk_2.md
├── week 3/
│   ├── task 7/   (kali/, thm/, report 1.pdf)
│   ├── task 8/   (linux/, thm/, report 2.pdf)
│   ├── task 9/   (linux/, thm/, report 3.pdf)
│   └── wk_3.md
├── week 4/
│   ├── task 10/  (linux/, thm/, report 1.pdf)
│   ├── task 11/  (kali/, thm/, report 2.pdf)
│   ├── task 12/  (report 3.pdf)
│   └── wk_4.md
├── week 5/
│   ├── task 13/  (kali/, thm/, report 1.pdf)
│   ├── task 14/  (kali/, thm/, report 2.pdf)
│   ├── task 15/  (kali/, thm/, report 3.pdf)
│   └── wk_5.md
└── week 6/
    ├── task 16/  (kali/, thm/, report 1.pdf)
    ├── task 17/  (kali/, thm/, report 2.pdf)
    ├── task 18/  (report 3.pdf)
    └── wk_6.md
```

Each `wk_N.md` gives the full technical write-up for that week's tasks. Each `task N/` folder holds the task's standalone PDF report plus its supporting evidence — `kali/` or `linux/` for terminal/attack screenshots, `thm/` for TryHackMe room screenshots (organized by room name where multiple rooms were assigned).

---

## Timeline — All 18 Tasks

| Week | Task | Title | Focus | Path |
|------|------|-------|-------|------|
| 1 | 1 | Introduction to Ethical Hacking | Terminology, legal/ethical framework, kill chain basics | `week 1/task 1/` |
| 1 | 2 | Linux Fundamentals | Core CLI navigation, file permissions, process management | `week 1/task 2/` |
| 1 | 3 | Networking Basics | OSI/TCP-IP model, IP addressing, common protocols | `week 1/task 3/` |
| 2 | 4 | Reconnaissance & Information Gathering | whois, nmap, theHarvester, Shodan, Maltego, Recon-ng | `week 2/task 4/` |
| 2 | 5 | Networking Tools & Subnetting | ping, traceroute, nslookup, dig, netstat, CIDR subnetting | `week 2/task 5/` |
| 2 | 6 | Vulnerable Lab Setup | Kali + Metasploitable 2 VirtualBox lab, dual-NIC networking, DVWA file upload bypass | `week 2/task 6/` |
| 3 | 7 | Footprinting & OSINT (Passive Recon) | WHOIS, Google dorking, theHarvester, crt.sh, DNSDumpster, Shodan | `week 3/task 7/` |
| 3 | 8 | Network Scanning with Nmap | Host discovery, service/version detection, OS fingerprinting, 23 open ports mapped | `week 3/task 8/` |
| 3 | 9 | Enumeration | Banner grabbing, SMB null sessions, enum4linux (35 users, password policy) | `week 3/task 9/` |
| 4 | 10 | Vulnerability Scanning Basics | Nmap `--script vuln`, vsFTPd backdoor (CVE-2011-2523), TLS/SSL weaknesses | `week 4/task 10/` |
| 4 | 11 | How the Web Works + Burp Suite Intro | HTTP fundamentals, Burp Proxy/Repeater, DVWA login capture and replay | `week 4/task 11/` |
| 4 | 12 | OWASP Top 10 Overview | 2021 vs. 2025 categories, real breach mapping, DVWA module mapping | `week 4/task 12/` |
| 5 | 13 | SQL Injection (DVWA) | Auth bypass, UNION-based schema discovery, full credential/hash dump | `week 5/task 13/` |
| 5 | 14 | Cross-Site Scripting (XSS) | Reflected vs. Stored XSS, session-cookie theft via `document.cookie` | `week 5/task 14/` |
| 5 | 15 | Brute Force & Authentication Attacks | Hydra against FTP and DVWA login form, rockyou.txt, no-lockout finding | `week 5/task 15/` |
| 6 | 16 | Metasploit: Exploit a Vulnerable Machine | Live exploitation of the vsFTPd backdoor, root shell via Meterpreter | `week 6/task 16/` |
| 6 | 17 | Password Cracking (Hashes) | MD5/SHA1/SHA256/bcrypt comparison, John the Ripper wordlist attack | `week 6/task 17/` |
| 6 | 18 | Capstone — Full Pentest + Professional Report | End-to-end pentest report consolidating all prior findings, severity-ranked | `week 6/task 18/` |

---

## Weekly Summaries

### [Week 1](./week%201/wk_1.md) — Foundations
Ethical hacking terminology and legal boundaries, Linux command-line fundamentals, and core networking concepts (OSI model, TCP/IP, protocols) — the prerequisite knowledge for every task that follows.

### [Week 2](./week%202/wk_2.md) — Recon Tooling & Lab Setup
Practical reconnaissance tooling (nmap, theHarvester, Shodan), networking diagnostics and subnetting, and standing up the actual vulnerable lab (Kali + Metasploitable 2) used for the rest of the internship — including a first hands-on DVWA file upload bypass.

### [Week 3](./week%203/wk_3.md) — Deep Reconnaissance
Passive OSINT against a real public domain, a full Nmap scan of Metasploitable 2 (23 open ports, several critical services identified), and deep service enumeration via enum4linux — 35 user accounts and a completely absent password policy discovered with zero credentials.

### [Week 4](./week%204/wk_4.md) — Web Layer & Vulnerability Framework
A full Nmap NSE vulnerability scan turning open ports into CVE-backed findings (including the critical vsFTPd backdoor), HTTP fundamentals with Burp Suite as the core interception tool, and the OWASP Top 10 as the framework for classifying every vulnerability found since.

### [Week 5](./week%205/wk_5.md) — Web Application Exploitation
Hands-on exploitation of DVWA: SQL Injection to the point of full credential extraction, Reflected and Stored XSS through to live session-cookie theft, and Hydra-driven brute force proving DVWA's login form has no account lockout at all.

### [Week 6](./week%206/wk_6.md) — Automated Exploitation & Capstone
Metasploit used to turn the Week 4 vsFTPd finding into an actual root shell, a password-hashing deep dive contrasting fast hashes against bcrypt, and a capstone report synthesizing every prior week into one professional, severity-ranked penetration test deliverable.

---

## Overall Findings — Cross-Internship View

| Severity | Finding | First Identified | Confirmed/Exploited |
|----------|---------|-------------------|----------------------|
| **Critical** | Unauthenticated remote root via vsFTPd 2.3.4 backdoor | Week 4, Task 10 (Nmap NSE) | Week 6, Task 16 (Metasploit) |
| High | SQL Injection — full DVWA database extraction | Week 5, Task 13 | — |
| High | Stored XSS — session-cookie theft | Week 5, Task 14 | — |
| High | No account lockout on DVWA login | Week 5, Task 15 | — |
| High | RMI registry default config (RCE) | Week 4, Task 10 | — |
| Medium | Anonymous SMB null sessions — 35 users exposed | Week 3, Task 9 | — |
| Medium | Weak TLS (POODLE, Logjam, anonymous DH) | Week 4, Task 10 | — |
| Medium | CSRF on login/admin forms | Week 4, Task 10 | — |
| Low | Directory listing / missing httponly cookie flag | Week 4, Task 10 | — |

Full detail, evidence, and remediation for each of these is in the Week 6 capstone report (`week 6/task 18/report 3.pdf`).

---

## Tools Used Across the Internship

| Category | Tools |
|---|---|
| Reconnaissance | whois, theHarvester, Shodan, crt.sh, DNSDumpster, Google dorking, Maltego, Recon-ng |
| Scanning | Nmap (service/version/OS detection, NSE scripts including `--script vuln`) |
| Enumeration | netcat, smbclient, enum4linux |
| Web Application Testing | Burp Suite (Proxy, Repeater), DVWA (manual testing) |
| Exploitation | Metasploit Framework (msfconsole, Meterpreter) |
| Password Attacks | Hydra, John the Ripper, rockyou.txt |
| Reporting | ReportLab-based PDF generation for every task deliverable |

---

## What I Learned — Internship-Wide

- **Enumeration drives exploitation.** Every successful exploit in this internship traces back to a specific enumeration finding — a banner, a username list, an open port's exact version.
- **Severity isn't uniform.** A single critical, pre-authentication vulnerability (the vsFTPd backdoor) made several other real findings secondary from a worst-case standpoint — prioritization matters as much as discovery.
- **Scanners describe, exploitation proves.** The same vsFTPd finding appeared first as an Nmap NSE result in Week 4 and was independently confirmed by actually gaining a root shell with Metasploit in Week 6 — two tools, one ground truth.
- **Weak configuration is as dangerous as weak code.** Anonymous SMB sessions, missing account lockout, and permissive password policies were exploited just as effectively as actual injection vulnerabilities.
- **Hashing and encryption are not interchangeable concepts** — and the practical difference (crackable in under a second vs. resistant by design) is measurable directly from a tool's own reported attack rate.
- **A professional report is its own skill.** Writing up a single finding is different from synthesizing six weeks of work into one coherent, severity-ranked narrative a reader can act on.

---

*Ahmed · TechBiz Internship — Ethical Hacking Track · Weeks 1–6*
