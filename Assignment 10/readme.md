# Assignment 10 – Cross-Site Scripting (XSS)

**Author:** Sai Aditya
**Program:** TuteDude Cybersecurity Program
**Category:** Injection – Stored Cross-Site Scripting (XSS)

## Overview

This project documents a Stored XSS exploit against the **SecureCorp Employee Portal**. The Employee Directory search field was protected against direct injection by a brittle SQL error check, but a separate input — the Support Board's feedback message field — failed to sanitize user input before saving it to the database, allowing arbitrary HTML/JavaScript to be stored and executed for every viewer of the community thread.

| | |
|---|---|
| **Target** | SecureCorp Employee Portal (`192.168.31.236`) |
| **Vulnerable endpoint** | `POST /feedback.php` (Support Board message field) |
| **Vulnerability class** | Stored Cross-Site Scripting / Injection (OWASP A03:2021) |
| **Flag** | `FLAG{STORED_XSS_ACHIEVED}` |

## Environment

- **Target VM:** SecureCorp portal over HTTP
- **Attacker machine:** Kali Linux, Burp Suite Chromium browser
- **Tools used:** Burp Suite Professional (Intruder, xssValidator extension)

## Steps to Reproduce

1. **Login** – Authenticate as a standard employee (credentials `John` / `babayaga`, obtained from the client-side source code).
2. **Initial probing** – Testing the Employee Directory search bar (`/search.php`) showed that a single quote (`'`) triggered a SQL error, which broke page rendering and blocked standard reflected XSS payloads there.
3. **Pivot to another input** – Rather than continuing down that dead end, the Support Board (`/feedback.php`) — which posts messages to a community thread visible to all employees and the CEO — was tested as a candidate for **Stored XSS**.
4. **Generate candidate payloads** – Used the **xssValidator** Burp extension to pull a ready-made list of XSS test payloads and breakout strings instead of writing each by hand, then ran them through Burp Intruder as a Sniper attack against the feedback field, sorting results by response length to spot anomalies.
5. **Exploit** – Submitted a simple breakout payload to the Message field:

   ```html
   ">
   ```

   This closed the surrounding HTML attribute/tag context in the message rendering.
6. **Result** – When the community thread reloaded, the server recognized the successful injection and displayed the flag directly on the page next to the posted message.

## Root Cause

The Support Board's message field saves user input directly to the database and renders it back into the page **without output encoding or sanitization**. Because the payload is persisted, it executes for every user — including the CEO — who later views the community thread, not just the original poster (the defining trait of Stored XSS, as opposed to Reflected XSS which requires a victim to click a crafted link).

## Impact

- Arbitrary HTML/JavaScript execution in the browser of any employee (including the CEO) who views the Support Board
- Potential for session hijacking, credential theft, or further pivoting if a real payload (e.g. cookie exfiltration) were used instead of a proof-of-concept
- Persistent: the payload remains active until removed from the database

## Remediation

- **Sanitize and encode all user input** before storing and before rendering it back to the page (contextual output encoding — HTML-entity encode for HTML body context).
- Apply a strict **Content Security Policy (CSP)** to restrict inline script execution as defense in depth.
- Use a vetted templating engine/framework that auto-escapes output by default, rather than concatenating raw user input into HTML.
- Validate input on the server side (not just client side) and reject or strip disallowed HTML tags/attributes.
- Apply consistent input validation across **all** user-facing fields, not just the ones that seem most obviously exploitable (as seen here, the search field was hardened while the feedback field was not).

## Disclaimer

This assessment was performed against an isolated, intentionally vulnerable lab environment (TryHackMe) provided for authorized training purposes only. No real systems, data, or users were involved. Do not attempt these techniques against systems you do not own or have explicit written permission to test.
