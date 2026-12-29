# 🔐 Security Assessment Using Kali Linux & Metasploitable 2

**Hands-On Cybersecurity Mini Project**

Network Reconnaissance | Port Scanning | Service Enumeration | Security Assessment

## 📌 Project Overview

This project demonstrates a practical cybersecurity assessment performed using Kali Linux against an intentionally vulnerable Metasploitable 2 virtual machine in an isolated lab environment.

The objective was to discover exposed network services, examine service configurations, identify potential security weaknesses, and document findings with supporting evidence and remediation recommendations.

## 🎯 Project Objectives

- Perform passive reconnaissance using publicly available information.
- Discover active hosts in an authorized lab network.
- Identify open TCP ports and running services.
- Enumerate service versions and configurations.
- Analyze FTP, SSH, SMB, Telnet, NFS and VNC services.
- Assess web technologies and server configurations.
- Document security observations and recommend improvements.

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Metasploitable 2 | Vulnerable lab target |
| Nmap | Host discovery and port scanning |
| WHOIS | Domain registration lookup |
| DIG | DNS record analysis |
| NSLookup | DNS information lookup |
| WhatWeb | Web technology identification |
| Nikto | Web server security assessment |
| Linux Terminal | Command execution and analysis |
| VirtualBox | Virtual lab environment |

## 🏗️ Lab Environment

| Component | Configuration |
|---|---|
| Attacking Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Network | VirtualBox Host-Only |
| Kali IP | 192.168.56.103 |
| Target IP | 192.168.56.102 |
| Network Range | 192.168.56.0/24 |

All active security testing was restricted to the intentionally vulnerable lab target.

## 🔍 Assessment Methodology

### 1. Passive Reconnaissance
Collected publicly available domain and DNS information using WHOIS, DIG, NSLookup and certificate transparency records.

### 2. Host Discovery
Identified active hosts within the authorized virtual network using Nmap.

### 3. Port Scanning
Performed TCP port scanning, including a full scan of 65,535 TCP ports.

### 4. Service Enumeration
Identified service versions and examined selected service configurations using Nmap.

### 5. Security Assessment
Reviewed FTP, SSH, SMB, Telnet, NFS and VNC services for insecure configurations and potential weaknesses.

### 6. Web Security Assessment
Used WhatWeb and Nikto to identify web technologies, outdated software, information disclosure and potential server misconfigurations.

### 7. Reporting
Collected evidence, analyzed observations and prepared a structured security assessment report.

## ⚠️ Key Security Findings

| Finding | Observation | Preliminary Risk |
|---|---|---|
| Anonymous FTP | Anonymous login permitted | High |
| FTP | Plain-text communication | Medium–High |
| SSH | Legacy cryptographic algorithms supported | Medium |
| SMB | SMBv1 protocol enabled | High |
| SMB Signing | Message signing disabled | Medium |
| Telnet | Unencrypted remote access service | High |
| NFS | Root filesystem exported to all clients (*) | High |
| Web Server | Outdated Apache and PHP versions | High |
| HTTP | TRACE method and information disclosure observed | Medium |
| VNC | VNC service detected; authentication requires further review | Further review |

Risk levels are preliminary assessment priorities, not confirmed exploitability or formal CVSS scores.

## 🛡️ Security Recommendations

- Disable anonymous FTP and use secure file transfer protocols.
- Replace deprecated SSH algorithms with modern alternatives.
- Disable SMBv1 and enable SMB message signing.
- Disable Telnet and use SSH for remote administration.
- Restrict NFS exports to authorized clients.
- Update outdated Apache and PHP components.
- Restrict unnecessary network services.
- Review VNC authentication and access controls.
- Apply security updates and conduct regular assessments.

## 📂 Project Deliverables

- Security Assessment Report (PDF)
- Network discovery and port scanning results
- Service enumeration outputs
- FTP, SSH and SMB assessment results
- DNS and WHOIS reconnaissance records
- WhatWeb and Nikto outputs
- Evidence screenshots
- Security observations and recommendations

## 📁 Repository Structure

```text
EWB-Cybersecurity-Security-Assessment/
│
├── README.md
├── Security-Assessment-Report.pdf
│
├── Evidence-Screenshots/
│   ├── 01-network-configuration.png
│   ├── 02-connectivity-test.png
│   ├── 03-host-discovery.png
│   ├── 04-service-scan.png
│   ├── 05-ftp-anonymous-login.png
│   ├── 06-http-headers.png
│   ├── 07-ssh-algorithms.png
│   ├── 08-smb-security.png
│   ├── 09-all-evidence-files.png
│   └── 10-security-assessment-report.png
│
├── S1-network.txt
├── S2-connectivity.txt
├── S3-host-discovery.txt
├── S4-service-scan.txt
├── S5-ftp-check.txt
├── S6-http-headers.txt
├── S7-ssh-check.txt
├── S8-smb-check.txt
│
├── full-port-scan.txt
├── default-scripts-scan.txt
├── challenge-nfs.txt
├── challenge-telnet.txt
├── challenge-vnc.txt
│
├── whois.txt
├── dns-a.txt
├── dns-mx.txt
├── dns-ns.txt
├── dns-txt.txt
├── nslookup.txt
├── whatweb.txt
└── nikto.txt

## ⚖️ Ethical & Legal Disclaimer

This project was conducted exclusively for educational purposes in an isolated virtual lab using an intentionally vulnerable Metasploitable 2 machine.

- Active testing was limited to the authorized lab target.
- Passive reconnaissance used publicly available information.
- No unauthorized systems were scanned.
- No exploitation or unauthorized access was performed.

Never conduct security testing without explicit authorization.

## 🎓 Internship Information

- Program: EWB AI-Powered Cybersecurity Internship
- Batch: 4
- Project: Cybersecurity Mini Project
- Project Title: Security Assessment Using Kali Linux and Metasploitable 2
- **Prepared by: Yunisha Dinesh Sonawane**
- Submission Date: 29 December 2026

## 🚀 Learning Outcomes

- Practical experience with network reconnaissance.
- Understanding TCP port scanning and service enumeration.
- Identifying insecure protocols and configurations.
- Performing basic web server security assessments.
- Analyzing security findings and prioritizing remediation.
- Preparing technical reports and evidence documentation.

---

**LEARN • ANALYZE • SECURE**

Building practical cybersecurity skills through hands-on learning.
