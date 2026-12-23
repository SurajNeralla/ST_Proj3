# SURE Trust — Cybersecurity & Ethical Hacking (VAPT) Internship
## Module 3: Vulnerability Assessment, System Security & Post-Exploitation

**Author:** Neralla Sairam Suraj  
**Organization:** Skill Upgradation for Rural-Youth Empowerment (SURE Trust)  
**Program:** 6-Month Cybersecurity and Ethical Hacking (VAPT) Internship  
**Date:** December 2026  

---

## Overview

This repository contains three progressive mini projects completed under Module 3. Together, they cover controlled lab network assessment, local host security configuration review, and AI-assisted vulnerability prioritisation across owned virtual machines.

| Project | Title | Target Systems | Focus |
| :--- | :--- | :--- | :--- |
| **Mini Project 7** | Security Assessment of a Controlled Lab Network | Windows 11 Host (`SURAJ-LAPTOP`), Metasploitable 2 VM | Host controls, network interfaces, and listening TCP/TCP6 services |
| **Mini Project 8** | Windows 7 Host Security Assessment | Windows 7 SP1 VM (`WINDOWS7`) | Local configuration audit across 8 core security areas |
| **Mini Project 9** | AI-Assisted Vulnerability Prioritisation Dashboard | Windows 7 SP1 VM, Metasploitable 2 VM | Weighted risk scoring (P1–P4), consolidated register, and remediation roadmap |

---

## Mini Project 7: Security Assessment of a Controlled Lab Network

**Date:** 21 December 2026  
**Report:** `Mini_Project_7_Network_Security_Assessment_Suraj(1).pdf`

### Scope & Environment
* **Virtualization:** VMware Workstation
* **Windows Host:** Windows 11 Home Single Language (Build 26300, 64-bit), hostname `SURAJ-LAPTOP`
* **Host Adapter:** `VMnet1` (`192.168.32.1/24`), `VMnet8` (`192.168.64.1`)
* **Linux Guest:** Metasploitable 2 (`eth0`: `192.168.32.128/24`, Kernel `2.6.24-16-server`)

### Approach
* Read-only local commands (`ipconfig`, `systeminfo`, `netsh advfirewall show allprofiles`, `ifconfig eth0`, `netstat -tln`).
* No exploitation, password testing, or service disruption performed.

### Key Observations
* **Windows 11 Host:** All three Windows Firewall profiles (Domain, Private, Public) are **ON** with inbound block defaults, and virtualization-based security (VBS) is running. Connection logging is disabled across all three profiles.
* **Metasploitable 2 Guest:** Legacy 2008 Linux kernel with multiple listening TCP and TCP6 sockets bound to wildcard addresses (`0.0.0.0` and `:::`), including ports `21`, `22`, `23`, `25`, `53`, `80`, `111`, `445`, `1524`, `2121`, `3632`, `5432`, `5900`, `6000`, `8180`, `8787`, and others.

---

## Mini Project 8: Windows 7 Host Security Assessment

**Date:** 23 December 2026  
**Report:** `windows_7_security_assessment_report.html` (7 pages)

### Scope & Environment
* **Target:** Windows 7 Service Pack 1 (Version `6.1.7601`, Build `7601`, x64-based PC), hostname `WINDOWS7`
* **Approach:** Read-only local configuration checks reviewed from batch output and Administrator Command Prompt.

### Key Assessment Areas Covered
1. **User Account Security:** Local accounts are `Administrator`, `Guest`, and `vboxuser`. Everyday user `vboxuser` is a member of the local `Administrators` group.
2. **Password Policies:** Minimum password length is `0`, password history is `None`, minimum password age is `0` days, and lockout threshold is `Never`.
3. **Firewall Configurations:** Domain, Private, and Public profiles are all set to `OFF`.
4. **Running Services:** Script query returned `ERROR: Invalid type= field` (to be re-run with `sc query type= service`).
5. **File Permissions:** `C:\Windows\System32\config` retains default `NT SERVICE\TrustedInstaller:(CI)(F)` permissions.
6. **Security Updates:** Batch line failed due to a command typo (`vmic` instead of `wmic`).
7. **Audit Logs:** Direct `auditpol /get /category:*` confirmed Logon records `Success` only, while Object Access, Privilege Use, and Detailed Tracking are all set to `No Auditing`.
8. **Antivirus & Endpoint Protection:** Query returned `No Instance(s) Available.` (no registered antivirus product).

---

## Mini Project 9: AI-Assisted Vulnerability Prioritisation Dashboard

**Date:** 23 December 2026  
**Report:** `mini_project_9_vulnerability_prioritisation_report.html` (6 pages)

### Objective
Consolidate security findings from both the **Windows 7 SP1 VM** and **Metasploitable 2 VM** into a single ranked register using a structured, weighted 10-point prioritisation model so the highest-risk issues are remediated first.

### Scoring Methodology
* **Severity / Impact:** 40%
* **Exploitability:** 30%
* **Network Exposure:** 20%
* **Remediation Effort:** 10%

### Priority Tiers
* **Critical (P1):** `9.0 – 10.0` (Immediate, 0–24 hours)
* **High (P2):** `7.0 – 8.9` (Urgent, within 1 week)
* **Medium (P3):** `4.0 – 6.9` (Planned, within 2–4 weeks)
* **Low (P4):** `1.0 – 3.9` (Routine)

### Summary of Ranked Findings
* **3 Critical (P1):** Exposed root bind shell & legacy services (Metasploitable 2), missing MS17-010 / EOL OS (Windows 7), outdated network services (Metasploitable 2).
* **5 High (P2):** Disabled Windows Firewall, anonymous FTP & writable SMB share, missing antivirus, weak password policy, and over-privileged daily user (`vboxuser`).
* **1 Medium (P3):** Incomplete Windows audit logging.
* **1 Low (P4):** Batch script collection typos requiring re-run.

---

## Authorization & Ethics Disclaimer

All assessments and documentation in these three projects were conducted strictly inside isolated, student-owned virtual laboratory machines. No external networks, unauthorized hosts, or production systems were accessed or tested.