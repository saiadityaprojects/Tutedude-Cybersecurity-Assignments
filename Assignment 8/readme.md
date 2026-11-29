# Assignment 8 – Insecure Direct Object Reference (IDOR)

**Author:** Sai Aditya
**Program:** TuteDude Cybersecurity Program
**Category:** Broken Access Control – Insecure Direct Object Reference (IDOR)

## Overview

This project documents an IDOR exploit against the **SecureCorp Employee Portal**, a lab target built for this assignment. Employee profile pages are looked up using a predictable, sequential identifier passed directly in the URL, with no server-side check that the requesting user is authorized to view that record. By enumerating this identifier, a standard employee account can view other employees' — and ultimately the CEO's — confidential payroll and security data.

| | |
|---|---|
| **Target** | SecureCorp Employee Portal (`192.168.31.236`) |
| **Vulnerable endpoint** | `GET /profile.php?id=<employee_id>` |
| **Vulnerability class** | Broken Access Control / IDOR (OWASP A01:2021) |
| **Flag** | `FLAG{IDOR_SENSITIVE_LEAK}` |

## Environment

- **Target VM:** SecureCorp portal over HTTP
- **Attacker machine:** Kali Linux, connected via the TryHackMe VPN / AttackBox
- **Tools used:** Firefox, Burp Suite Community Edition (Proxy, Intruder)

## Steps to Reproduce

1. **Login** – Authenticate as a standard employee (credentials obtained from the client-side source code, as in Assignment 7).
2. **Locate the profile page** – Opening "My Profile" loads `profile.php?id=SID10582`, the logged-in user's own record.
3. **Intercept the request** – Proxy the browser through Burp Suite and capture the GET request. The `id` parameter is sent in plain text, and the session cookies carry only `PHPSESSID` and `user_role=employee` — no per-record ownership check.
4. **Automate enumeration** – Send the request to Burp Intruder, set the payload position on the numeric part of the `id` parameter, and run a Sniper attack with a list of candidate IDs (`SID1xxxx` pattern).
5. **Spot the anomaly** – Most responses return the same length (an invalid/generic profile). A small number of responses are noticeably larger, indicating a valid, data-rich profile.
6. **Access the admin profile** – Request one of the anomalous IDs directly:

   ```
   http://192.168.31.236/profile.php?id=SID10001
   ```

   This returns the profile of the CEO (Akshay Admin), including salary data and the flag in the Internal Security Notes field.

## Root Cause

The application uses a sequential, guessable identifier (`SID1xxxx`) to look up records and performs no server-side authorization check to confirm the logged-in user owns or is permitted to view the requested record. Possession of a valid session is treated as sufficient to access *any* record, not just the user's own.

## Impact

- Unauthorized disclosure of other employees' personal and payroll data
- Exposure of executive-level (CEO) salary and internal security notes
- Low effort to exploit: a single parameter, enumerable with an off-the-shelf tool (Burp Intruder)

## Remediation

- Enforce **server-side authorization** on every object access: verify the requesting user owns or is permitted to view the specific record, not just that they are logged in.
- Avoid exposing predictable, sequential identifiers; use non-guessable identifiers (e.g. UUIDs) where feasible.
- Apply the principle of least privilege and add logging/alerting for access to records outside a user's own scope.
- Rate-limit or monitor for parameter enumeration patterns (e.g. many sequential IDs requested in a short window).

## Disclaimer

This assessment was performed against an isolated, intentionally vulnerable lab environment (TryHackMe) provided for authorized training purposes only. No real systems, data, or users were involved. Do not attempt these techniques against systems you do not own or have explicit written permission to test.
