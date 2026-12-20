# SWYNEX Security Assessment Report (Task 4 — Final Report)

**Intern:** Tanisha Choudhari (`SWX-2026-004662`)  
**Program:** SWYNEX Cyber Security Internship  
**Assessment Type:** Defensive Security Assessment (Service Enumeration, Network Traffic Analysis & Web Application Review)  
**Environment:** Isolated VirtualBox NAT Network (`10.0.2.0/24`)  

---

## 1. Executive Summary
This final report consolidates all authorized laboratory findings from Tasks 1, 2, and 3 of the **SWYNEX Cyber Security Internship**. Testing was conducted strictly within an isolated VirtualBox NAT network targeting **Metasploitable 2** and **DVWA (Damn Vulnerable Web Application)**.

Across three phases—**Baseline Service Enumeration**, **Network Packet & Traffic Analysis**, and **Web Application Security Review**—the assessment identified critical remote code execution flaws, unencrypted legacy protocols transmitting credentials in cleartext, outdated services with known CVEs, and high-impact OWASP Top 10 web vulnerabilities. All findings are risk-rated and paired with prioritized defensive remediations.

---

## 2. Scope & Methodology
* **Analyst / Scanner Host:** Kali Linux (`10.0.2.15`)
* **Target Host:** Metasploitable 2 / DVWA v1.0.7 (`10.0.2.3`)
* **Network Setup:** Isolated VirtualBox NAT Network (`10.0.2.0/24`)
* **Tools Utilized:** Nmap 7.98, Wireshark, FTP/Telnet Clients, Browser-based Web Testing
* **Sanitization Note:** In accordance with responsible reporting standards, raw lab credentials and passwords are omitted from the report narrative.

---

## 3. Consolidated Risk Matrix

| ID | Phase | Finding / Vulnerability | Affected Component | Risk Rating |
| :--- | :--- | :--- | :--- | :--- |
| **F-01** | Task 1 | vsftpd 2.3.4 Backdoor (CVE-2011-2523) | `21/tcp` (FTP) | **Critical** |
| **F-02** | Task 1 | Unauthenticated Root Bindshell & rlogin | `1524/tcp`, `513/tcp` | **Critical** |
| **F-03** | Task 3 | SQL Injection (SQLi) | `/dvwa/vulnerabilities/sqli/` | **Critical** |
| **F-04** | Task 3 | OS Command Injection (RCE) | `/dvwa/vulnerabilities/exec/` | **Critical** |
| **F-05** | Task 1 | Outdated Apache 2.2.8 & Samba 3.x | `80/tcp`, `139,445/tcp` | **High** |
| **F-06** | Task 1 & 2 | Cleartext Remote Session (Telnet) | `23/tcp` (Telnet) | **High** |
| **F-07** | Task 2 | Cleartext Credential Exposure (FTP) | `21/tcp` (FTP) | **High** |
| **F-08** | Task 3 | Reflected Cross-Site Scripting (XSS) | `/dvwa/vulnerabilities/xss_r/` | **High** |
| **F-09** | Task 2 | Active SYN Port Scanning / Recon | Ports `21, 22, 23, 80` | **Medium** |
| **F-10** | Task 3 | Unencrypted Transport (Cleartext HTTP) | `80/tcp` (HTTP) | **Medium** |

---

## 4. Phase-by-Phase Technical Findings & Evidence

### Phase 1: Security Fundamentals & Service Enumeration (Task 1)
A baseline service discovery and vulnerability assessment identified critical backdoors, legacy protocols, and unpatched software:
* **vsftpd 2.3.4 (`21/tcp`) — Critical:** Vulnerable to a known remote root backdoor (`CVE-2011-2523`, `BID:48539`). Nmap script scan confirmed `uid=0(root) gid=0(root)` execution.
  ![Task 1 vsftpd 2.3.4 Backdoor](./Task%201.jpg)
* **Bindshell & rlogin (`1524/tcp`, `513/tcp`) — Critical:** Exposed unauthenticated root bindshell and legacy trust-based remote login services.
* **Telnet (`23/tcp`) — High:** Provides unencrypted remote terminal access, exposing session data to interception.
* **Apache 2.2.8 & Samba 3.x (`80/tcp`, `139/445/tcp`) — High:** Outdated server versions vulnerable to legacy exploits and SMBv1 risks.

---

### Phase 2: Network Security & Packet Analysis (Task 2)
Traffic simulation and packet-level forensics were performed using **Wireshark** (`SWYNEX_Task2_Capture.pcapng`, 144 total packets):

* **TCP SYN Stealth Reconnaissance:** Command `sudo nmap -sS -p 21,22,23,80 10.0.2.3` triggered rapid sequential SYN probes (Packets #11–#14, filter: `tcp.flags.syn == 1 && tcp.flags.ack == 0`) from `10.0.2.15` to `10.0.2.3`—a clear Indicator of Compromise (IoC) for half-open port scanning.
  ![Task 2 SYN Scan](./Task2-1.jpg)

* **Cleartext FTP Credentials:** Inspecting `ftp` traffic (Packets #34 and #38) exposed `USER` and `PASS` authentication requests in readable plaintext.
  ![Task 2 Cleartext FTP](./Task2-2.jpg)

* **Unencrypted Telnet Session:** Reconstructing `tcp.stream eq 5` revealed the complete interactive login prompt, authentication, and post-login shell banner in ASCII plaintext.
  ![Task 2 Telnet TCP Stream](./Task2-3.jpg)

---

### Phase 3: Web Application Security Review (Task 3)
An authenticated white-box review of **DVWA v1.0.7** (Security Level: Low) aligned with **OWASP Top 10** confirmed the following vulnerabilities:

* **SQL Injection (SQLi) — Critical (`A03:2021 – Injection`):**
  * *Payload:* `' OR '1'='1` on `/dvwa/vulnerabilities/sqli/`
  * *Impact:* Unsanitized input concatenated into the backend SQL query bypassed filtering and dumped all 5 user records from the database.
  ![DVWA SQL Injection](./1_dvwa_sql_injection.png)

* **OS Command Injection (RCE) — Critical (`A03:2021 – Injection`):**
  * *Payload:* `127.0.0.1; id` on `/dvwa/vulnerabilities/exec/`
  * *Impact:* Direct execution of user input in the Linux shell returned `uid=33(www-data) gid=33(www-data) groups=33(www-data)`, enabling potential file read or reverse shell takeover.
  ![DVWA Command Injection](./3_dvwa_command_injection.png)

* **Reflected Cross-Site Scripting (XSS) — High (`A03:2021 – Injection`):**
  * *Payload:* `<script>alert('SWYNEX1-XSS')</script>` on `/dvwa/vulnerabilities/xss_r/`
  * *Impact:* Missing HTML output encoding allowed arbitrary JavaScript execution in the victim's browser (`SWYNEX1-XSS` alert triggered).
  ![DVWA Reflected XSS](./2_dvwa_reflected_xss.png)

* **Additional Web Observations — Medium:** Application served strictly over cleartext HTTP (`80/tcp`) without TLS encryption and relied on weak default administrative credentials.

---

## 5. Prioritized Remediation Recommendations

### Immediate Priority (Critical & High)
1. **Decommission Vulnerable Services & Backdoors:** Immediately remove `vsftpd 2.3.4`, close bindshell (`1524/tcp`), and disable `rlogin` (`513/tcp`).
2. **Eliminate Cleartext Protocols:** Disable `telnetd` (`23/tcp`) and standard FTP (`21/tcp`). Enforce **SSHv2** with key-based authentication and **SFTP / FTPS**.
3. **Remediate SQL Injection:** Replace raw SQL string concatenation with **Parameterized Queries (Prepared Statements)** or secure ORMs. Apply least-privilege DB access.
4. **Prevent OS Command Injection:** Avoid passing user input to shell execution calls (`exec`/`system`). Enforce strict **allow-list input validation** (e.g., validating strictly for IPv4 numeric format).
5. **Mitigate Reflected XSS:** Apply context-aware **output encoding / HTML escaping** and implement a strict **Content Security Policy (CSP)** header.

### Short-Term & Architectural Hardening (Medium)
6. **Patch Management:** Upgrade outdated Apache (`2.2.8`) and Samba (`3.x`) packages, and disable SMBv1.
7. **Transport Encryption:** Enforce **HTTPS (TLS 1.2/1.3)** with **HSTS** headers across all web endpoints and rotate all default credentials immediately.
8. **Network Monitoring & Firewalling:** Deploy host-based firewalls (`ufw`/`iptables`), close unused ports, and configure IDS/IPS rules (e.g., Snort/Suricata) to detect rapid SYN reconnaissance bursts.
