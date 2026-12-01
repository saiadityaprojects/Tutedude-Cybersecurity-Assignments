# Assignment 13: GreyBox VAPT

## Objective
The goal of this assignment was to perform a GreyBox Vulnerability Assessment and Penetration Test (VAPT) using Nessus to identify vulnerabilities on the target system and exploit them to retrieve the contents of `flag.txt`.

## Target
- **IP Address:** `192.168.31.236`

## Tools Used
- **Nessus Essentials** (Vulnerability Scanner)
- **smbclient** (SMB Client)
- **Kali Linux Terminal**

## Methodology

### 1. Setup & Scanning
I installed and configured **Nessus Essentials** on my Kali Linux machine. After the plugin feed finished compiling, I initiated a **Basic Network Scan** targeting the TuteDude VM at `192.168.31.236`.

### 2. Scan Results & Analysis
The Nessus scan completed and identified several vulnerabilities. The most critical finding was:

- **Vulnerability:** Microsoft Windows SMB Shares Unprivileged Access
- **Severity:** High
- **CVSS Score:** **7.5**

This indicated that the SMB service was allowing unauthenticated (anonymous) access to its shares, which could expose sensitive data.

### 3. Exploitation Process
To exploit this misconfiguration, I used the `smbclient` tool on Kali Linux to interact with the target's SMB service.

**Step 1: Enumerating Shares**
I first listed the available shares using an anonymous connection:
```bash
smbclient -L //192.168.31.236/ -N
