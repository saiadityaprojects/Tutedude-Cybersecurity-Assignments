
# Assignment 7 – Admin Panel Access Control Bypass

**Author:** Sai Aditya
**Program:** TuteDude Cybersecurity Program
**Category:** Broken Access Control – Client-Side Cookie Manipulation

## Overview

This project documents a privilege escalation exploit against the **SecureCorp Employee Portal**, a lab target built for this assignment. The application determines a logged-in user's role (`employee` vs `admin`) using a **client-side cookie**, which can be freely edited in the browser. By changing the cookie's value, a standard employee account can escalate to administrator and access restricted functionality.

| | |
|---|---|
| **Target** | SecureCorp Employee Portal (`192.168.31.236`) |
| **Attacker** | Kali Linux (`192.168.31.137`) |
| **Vulnerability class** | Broken Access Control (OWASP A01:2021) |
| **Flag** | `FLAG{COOKIE_MANIPULATION_SUCCESS}` |

## Environment

- **Target VM:** Ubuntu Server running the SecureCorp portal over HTTP
- **Attacker machine:** Kali Linux
- **Network:** Both hosts on the same `/24` subnet, connectivity confirmed with `ping`
- **Tools used:** Firefox, browser Developer Tools (Storage/Application tab)

## Steps to Reproduce

1. **Recon** – Browse to the target and view the page source (`Ctrl+U`) on the login page. A leftover developer comment discloses valid credentials.
2. **Login** – Authenticate as a standard employee using the discovered credentials.
3. **Inspect cookies** – Open DevTools → Storage/Application → Cookies, and locate the role cookie (e.g. `user_role`), initially set to `employee`.
4. **Tamper** – Edit the cookie's value to `admin` and refresh the page.
5. **Result** – The server trusts the client-supplied cookie and grants administrative access, revealing the flag.

```
Cookie (before): user_role=employee
Cookie (after):  user_role=admin
```

## Root Cause

The server authorizes requests based solely on a cookie value that the client fully controls. There is no server-side session store or signature verification tying the role to an authenticated, trusted source — so any value the browser sends is accepted as-is.

## Impact

- Full privilege escalation from a low-privileged employee account to administrator
- Potential access to sensitive admin-only functionality and data
- Trivial to exploit: requires only a browser and basic DevTools knowledge

## Remediation

- **Never trust client-side data for authorization.** Store the user's role server-side (session/database) and verify it on every protected request.
- Use signed or server-validated session tokens (e.g. HMAC-signed cookies, JWT with signature verification) so tampering is detectable.
- Set `HttpOnly`, `Secure`, and `SameSite` flags on session cookies.
- Remove credentials and other sensitive data from client-side source/comments.
- Serve the application over HTTPS.
- Apply the principle of least privilege and log/alert on role or privilege changes.

## Disclaimer

This assessment was performed against an isolated, intentionally vulnerable lab environment provided for authorized training purposes only. No real systems, data, or users were involved. Do not attempt these techniques against systems you do not own or have explicit written permission to test.
