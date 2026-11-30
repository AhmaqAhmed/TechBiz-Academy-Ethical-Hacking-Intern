# TechBiz Ethical Hacking Internship — Week 3

> **Track:** Ethical Hacking | **Intern:** Ahmed | **Period:** Week 3

---

## Overview

Week 3 moves from lab setup into active intelligence gathering and service analysis. The three tasks build on each other: passive OSINT (Task 7) establishes what a target exposes publicly, network scanning (Task 8) maps the attack surface at the port and service level, and enumeration (Task 9) digs into individual services to extract users, shares, version strings, and policy details — the information that feeds directly into exploitation.

---

## Task 7 — Footprinting & OSINT (Passive Reconnaissance)

**Deadline:** Nov 26, 2026 · 10:00 PM PKT

### What I Did

Performed passive reconnaissance against **tryhackme.com** using WHOIS, Google dorking, theHarvester, crt.sh, DNSDumpster, and Shodan. No packets were sent to the target — all information came from publicly available sources.

### Tools & Techniques

| Tool / Technique | Category | What It Reveals |
|-----------------|----------|-----------------|
| `whois` | Domain Intelligence | Registrar, name servers, creation/expiry dates, domain status |
| Google Dorking | OSINT | Exposed files, login pages, sensitive directories indexed by Google |
| `theHarvester` | OSINT Automation | Emails, subdomains, IPs from public data sources |
| crt.sh | Certificate Transparency | All SSL/TLS certificates issued — enumerates subdomains |
| DNSDumpster | DNS Recon | A, MX, NS, TXT records and a visual DNS infrastructure map |
| Shodan | Internet Scanning | Internet-exposed services, open ports, banners, CVEs |

### Key Findings — tryhackme.com

**WHOIS:**
- Registrar: NameCheap, Inc. — domain registered since 2018-07-05
- Name servers: KIP.NS.CLOUDFLARE.COM / UMA.NS.CLOUDFLARE.COM — behind Cloudflare CDN, real origin IP hidden
- Domain status: clientTransferProhibited — transfer lock enabled
- DNSSEC: unsigned

**Google Dorks Used:**

| Dork | Result |
|------|--------|
| `site:tryhackme.com filetype:pdf` | Revealed publicly indexed PDF documents on assets.tryhackme.com |
| `inurl:login site:tryhackme.com` | Confirmed /login, /admin, and room-specific auth endpoints |
| `intitle:"index of" site:tryhackme.com` | No results — directory listing properly disabled |

**theHarvester:**
- Command: `theHarvester -d tryhackme.com -b google,bing,crtsh`
- google and bing sources were removed in v4.10.1 due to API deprecation — real-world example of tools requiring updates

**Key Insight — Cloudflare as a Defensive Layer:**
Both Shodan and DNS recon return Cloudflare edge IPs rather than origin server IPs for TryHackMe. This demonstrates how a CDN effectively shields a target from passive IP-based reconnaissance.

### TryHackMe Rooms Completed

| Room | Focus |
|------|-------|
| Passive Reconnaissance | whois, nslookup, dig, DNSDumpster, Shodan |
| Google Dorking | Advanced search operators for OSINT |
| OhSINT | OSINT challenge — image metadata, Wi-Fi geolocation |
| Shodan.io | Shodan filters, CVE lookup, exposed service analysis |

---

## Task 8 — Network Scanning with Nmap

**Deadline:** Nov 28, 2026 · 10:00 PM PKT  
**Target:** Metasploitable 2 — `192.168.56.107`  
**Attacker:** Kali Linux — `192.168.56.106`

### What I Did

Used Nmap to scan Metasploitable 2 across three phases: host discovery, service version detection, and an aggressive scan combining OS fingerprinting, NSE scripts, and traceroute. Discovered 23 open TCP ports with a range of critically vulnerable services.

### Nmap Flags Used

| Flag | Purpose |
|------|---------|
| `-sn` | Ping sweep — host discovery without port scanning |
| `-sV` | Service version detection |
| `-O` | OS fingerprinting |
| `-A` | Aggressive scan — OS + version + scripts + traceroute |
| `--script` | Run specific NSE scripts against services |

### Host Discovery

```bash
nmap -sn 192.168.56.0/24
```

4 hosts alive on the 192.168.56.0/24 subnet: .1 (gateway), .100 (VirtualBox DHCP), .106 (Kali), .107 (Metasploitable).

### Open Ports — Full Table (23 TCP Ports)

| Port | Service | Version | Key Risk |
|------|---------|---------|----------|
| 21 | FTP | vsftpd 2.3.4 | Backdoor — opens shell on port 6200 (CVE-2011-2523) |
| 22 | SSH | OpenSSH 4.7p1 | Outdated — multiple known CVEs, weak crypto |
| 23 | Telnet | Linux telnetd | Cleartext protocol — credentials sent unencrypted |
| 25 | SMTP | Postfix smtpd | Open relay potential; exposes internal hostname |
| 53 | DNS | BIND 9.4.2 | Zone transfer possible (CVE-2008-0122) |
| 80 | HTTP | Apache 2.2.8 | Hosts DVWA, phpMyAdmin, Mutillidae |
| 111 | rpcbind | 2 (RPC #100000) | Exposes NFS and other RPC services |
| 139/445 | SMB | Samba 3.0.20 | usermap_script RCE → remote root shell (CVE-2007-2447) |
| 512-514 | rsh/rexec/rlogin | — | No authentication required; direct shell access |
| **1524** | **bindshell** | **root shell** | **Direct root shell — no credentials required** |
| 2049 | NFS | 2-4 (RPC) | File system mount possible without auth |
| 2121 | FTP | ProFTPD 1.3.1 | Separate FTP with known exploits |
| 3306 | MySQL | 5.0.51a | No root password — full DB access |
| 5432 | PostgreSQL | 8.3.0 | Default credentials; trust authentication |
| 5900 | VNC | Protocol 3.3 | No auth required in some configurations |
| 6000 | X11 | — | Remote desktop access possible |
| 6667 | IRC | UnrealIRCd | Backdoor in some versions |
| 8009 | AJP13 | Apache Jserv | Ghostcat vulnerability (CVE-2020-1938) |
| 8180 | HTTP | Tomcat 5.5 | Default admin:admin; WAR file RCE |

### Aggressive Scan Key Findings

```bash
nmap -A 192.168.56.107
```

- **Port 1524 bindshell:** Returns `root@metasploitable:/` immediately — no authentication, direct root access
- **FTP anonymous login:** Allowed on vsftpd 2.3.4
- **SSH host key:** DSA/RSA keys exposed in scan output — useful for fingerprinting
- **SMB signing disabled:** Samba not requiring signed packets — relay attacks possible
- **SMTP VRFY command:** Enabled — allows username enumeration via email verification

### TryHackMe Room Completed

| Room | Focus |
|------|-------|
| Further Nmap | Advanced scanning techniques, NSE scripting, firewall evasion |

---

## Task 9 — Enumeration: Digging Deeper into Services

**Deadline:** Nov 30, 2026 · 10:00 PM PKT  
**Target:** Metasploitable 2 — `192.168.56.107`

### What I Did

Enumerated specific services on Metasploitable 2 using banner grabbing, SMB share listing, and full SMB/RPC enumeration with enum4linux. Extracted service versions, 35 user accounts, SMB share details, and the system password policy — all without any credentials.

### Banner Grabbing — netcat

```bash
nc 192.168.56.107 21    # FTP
nc 192.168.56.107 22    # SSH
nc 192.168.56.107 25    # SMTP
```

| Port | Banner Received | Finding |
|------|----------------|---------|
| 21 (FTP) | `220 (vsFTPd 2.3.4)` | Backdoored version — root shell via port 6200 |
| 22 (SSH) | `SSH-2.0-OpenSSH_4.7p1 Debian-8ubuntu1` | 2007-era OpenSSH with multiple CVEs |
| 25 (SMTP) | `220 metasploitable.localdomain ESMTP Postfix (Ubuntu)` | Internal hostname exposed — useful for further recon |

### SMB Share Listing — smbclient

```bash
smbclient -L //192.168.56.107 -N
```

| Share | Type | Access |
|-------|------|--------|
| print$ | Disk | Denied |
| tmp | Disk | **Open — readable anonymously** |
| opt | Disk | Denied |
| IPC$ | IPC | N/A |
| ADMIN$ | IPC | Denied |

The `/tmp` share was accessible with no credentials — anonymous null sessions permitted.

### Full Enumeration — enum4linux

```bash
enum4linux 192.168.56.107 | tee /tmp/enum4linux_output.txt
```

**35 user accounts discovered via RID cycling (RIDs 500–550, 1000–1050):**

Key accounts: `root`, `msfadmin`, `user`, `postgres`, `mysql`, `www-data`, `tomcat55`, `proftpd`, `ftp`, `daemon`, `bin`, `backup`, `service`, `irc`

**Password Policy:**

| Setting | Value | Risk |
|---------|-------|------|
| Minimum password length | 5 (RPC reports 0) | Effectively none |
| Password complexity | Disabled | No character requirements |
| Account lockout | None | Unlimited brute-force attempts |
| Maximum password age | Not set | Passwords never expire |
| Password history | None | Passwords can be reused |

**OS Information:**
- Hostname: `METASPLOITABLE`
- Samba version: `3.0.20-Debian` — vulnerable to CVE-2007-2447 (usermap_script → remote root shell)
- Workgroup: `WORKGROUP` (not domain-joined)
- Anonymous null sessions: **Allowed**

### TryHackMe Room Completed

| Room | Focus |
|------|-------|
| Vulnversity | Active recon, GoBuster directory brute force, file upload bypass (.phtml), SUID privilege escalation |

---

## What I Learned — Week 3 Summary

| Task | Key Takeaway |
|------|-------------|
| Task 7 | Passive recon leaves zero trace on the target — WHOIS, dorking, crt.sh, and Shodan all gather real intelligence with no interaction |
| Task 7 | A CDN like Cloudflare hides origin IPs from both DNS queries and Shodan — an effective and commonly overlooked defensive layer |
| Task 7 | Google dorking is powerful because it leverages Google's own indexing — if a file is publicly accessible, Google may have already indexed it |
| Task 8 | Nmap's -A flag combines OS detection, version detection, scripts, and traceroute in a single scan — the most information-dense option |
| Task 8 | Port 1524 on Metasploitable is a bindshell that gives an immediate root shell with no authentication — the most critical single finding |
| Task 8 | SMB signing disabled means SMB relay attacks are possible — a Responder + ntlmrelayx chain could capture and relay hashes |
| Task 9 | Banner grabbing requires only netcat and zero credentials — service version strings map directly to CVE databases |
| Task 9 | Null sessions on Samba allowed enumeration of all 35 user accounts without any authentication |
| Task 9 | No password policy + 35 known usernames = trivial brute force — enumeration doesn't just gather info, it quantifies how exploitable a target is |
| Task 9 | Enumeration is the bridge between scanning and exploitation — every finding maps to a specific attack path |

---

## Deliverables

| Task | Report File | Deadline | Status |
|------|------------|----------|--------|
| Task 7 | `report 1.pdf` | Nov 26, 2026 | Submitted |
| Task 8 | `report 2.pdf` | Nov 28, 2026 | Submitted |
| Task 9 | `report 3.pdf` | Nov 30, 2026 | Submitted |

---

*Ahmed · TechBiz Internship — Ethical Hacking · Week 3*