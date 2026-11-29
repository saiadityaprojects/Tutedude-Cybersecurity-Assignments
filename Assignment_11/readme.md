# Assignment 11 – SQL Injection

**Author:** Sai Aditya
**Program:** TuteDude Cybersecurity Program
**Category:** Injection – SQL Injection (SQLi)

## Overview

This project documents a SQL Injection exploit against the **SecureCorp Employee Portal**'s Employee Directory search feature. The `q` parameter on `/search.php` passes unsanitized user input directly into a backend SQL query, allowing an attacker to confirm, automate, and exploit the flaw with SQLmap to fully enumerate and dump the backend database.

| | |
|---|---|
| **Target** | SecureCorp Employee Portal (`192.168.31.236`) |
| **Vulnerable endpoint** | `GET /search.php?q=<input>` |
| **Vulnerability class** | SQL Injection / Injection (OWASP A03:2021) |
| **Back-end DBMS** | MySQL ≥ 5.1 |
| **Flag** | `Flag{SQLI_EXFILTRATION_SUCCESSFUL}` |

## Environment

- **Target VM:** SecureCorp portal over HTTP, Apache 2.4.58 on Ubuntu Linux
- **Attacker machine:** Kali Linux, Burp Suite Professional
- **Tools used:** Burp Suite (Proxy), SQLmap

## Steps to Reproduce

1. **Login** – Authenticate as a standard employee (credentials `John` / `babayaga`, obtained from the client-side source code).
2. **Probe the search feature** – Navigate to the Employee Directory (`/search.php`) and send test payloads through the `q` parameter using Burp Suite, confirming the parameter is injectable across multiple techniques (error-based, stacked queries, time-based blind, UNION-based).
3. **Save the request** – Save the intercepted HTTP request from Burp Suite to a local file (`search.txt`) for use as SQLmap's input.
4. **Enumerate databases:**

   ```bash
   sqlmap -r search.txt -p q --dbs
   ```

   Confirms the injection point and reveals three databases: `information_schema`, `performance_schema`, and `securecorp`.

5. **Enumerate tables:**

   ```bash
   sqlmap -r search.txt -p q -D securecorp --tables
   ```

   Reveals two tables: `users` and `secret_flags`.

6. **Dump the target table:**

   ```bash
   sqlmap -r search.txt -p q -D securecorp -T secret_flags --dump
   ```

   Exfiltrates the table contents, revealing the flag.

## Root Cause

User input from the `q` search parameter is concatenated directly into a SQL query without parameterization or input sanitization, allowing the structure of the query itself to be manipulated. SQLmap identified the parameter as injectable via boolean-based blind, error-based, stacked queries, time-based blind, and UNION-based techniques — indicating multiple, severe weaknesses in the same query rather than a single narrow edge case.

## Impact

- Full read access to the backend database, including tables outside the application's intended scope (`secret_flags`)
- Potential for further escalation via stacked queries (e.g. data modification, depending on DB privileges)
- Exploitable with a single automated tool run, requiring minimal attacker skill once the injection point is identified

## Remediation

- Use **parameterized queries / prepared statements** for all database access — never concatenate user input into SQL strings.
- Apply **strict input validation** (allow-listing expected characters/formats) on the `q` parameter.
- Enforce **least privilege** on the database account used by the web application (e.g. no access to tables/schemas it doesn't need).
- Disable detailed SQL error messages in production responses to avoid aiding error-based injection.
- Deploy a **Web Application Firewall (WAF)** as defense in depth, and monitor for automated SQLi tool signatures (e.g. SQLmap's default user-agent/patterns).

## Disclaimer

This assessment was performed against an isolated, intentionally vulnerable lab environment (TryHackMe) provided for authorized training purposes only. No real systems, data, or users were involved. Do not attempt these techniques against systems you do not own or have explicit written permission to test.
