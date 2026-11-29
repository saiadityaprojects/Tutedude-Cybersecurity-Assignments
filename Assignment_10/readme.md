# Assignment 10 – Cross-Site Scripting (XSS)

**Author:** Sai Aditya
**Program:** TuteDude Cybersecurity Program
**Category:** Injection – Stored Cross-Site Scripting (XSS)

## Overview

This project documents a Stored XSS exploit against the **SecureCorp Employee Portal**. The Employee Directory search bar was protected against injection by an SQL error that broke page rendering, but the **Support Board**, which lets users post messages to a shared community thread, did not sanitize input before saving it to the database — allowing a stored payload to break out of its HTML context and execute for every viewer of the thread.

| | |
|---|---|
| **Target** | SecureCorp Employee Portal (`192.168.31.236`) |
| **Vulnerable endpoint** | `POST /feedback.php` (Support Board message field) |
| **Vulnerability class** | Stored Cross-Site Scripting / Injection (OWASP A03:2021) |
| **Flag** | `FLAG{STORED_XSS_ACHIEVED}` |

## Environment

- **Target VM:** SecureCorp portal over HTTP
- **Attacker machine:** Kali Linux, Burp Suite Chromium browser
- **Tools used:** Burp Suite Professional (Proxy, Intruder), the **xssValidator** Burp extension for a ready-made XSS payload list

## Steps to Reproduce

1. **Login** – Authenticate as a standard employee (credentials `John` / `babayaga`, obtained from the client-side source code).
2. **Rule out the search bar** – Testing `/search.php` showed that a single quote (`'`) triggered an SQL error, breaking page rendering and blocking standard reflected XSS payloads there.
3. **Pivot to the Support Board** – Navigate to `/feedback.php`, which posts user messages to a community thread visible to all employees, including the CEO.
4. **Gather candidate payloads** – Use the **xssValidator** extension's built-in payload list instead of hand-writing each payload, and run a Sniper attack via Intruder against the message field, sorting results by response length to spot payloads that were processed differently.
5. **Submit the breakout payload** – Post the following string to the Message box:

   ```html
   ">
   ```

6. **Trigger the stored payload** – When the community thread reloads, the payload breaks out of the HTML attribute/tag context it was stored in. The server detects the successful injection and displays the flag directly next to the post.

## Root Cause

The Support Board stores user-submitted messages and renders them back into the page **without output encoding or sanitization**. Because the payload is persisted in the database, it executes for every user who subsequently views the community thread (a hallmark of Stored XSS, as opposed to Reflected XSS which requires a victim to click a crafted link).

## Impact

- Arbitrary HTML/JavaScript execution in the browser context of any employee — or the CEO — who views the Support Board
- Potential for session hijacking, credential theft, or further attacks (e.g. CSRF, keylogging) if a real payload were used instead of a proof-of-concept
- Persistent: the payload remains active for all future visitors until removed

## Remediation

- **Encode output** contextually (HTML-entity encode user content before rendering it back into HTML).
- **Validate and sanitize input** on the server side; reject or strip disallowed HTML/script content.
- Apply a strict **Content Security Policy (CSP)** to limit the impact of any injected script.
- Set `HttpOnly` on session cookies so they cannot be read via injected JavaScript.
- Use templating/frameworks that auto-escape output by default rather than concatenating raw user input into HTML.

## Disclaimer

This assessment was performed against an isolated, intentionally vulnerable lab environment (TryHackMe) provided for authorized training purposes only. No real systems, data, or users were involved. Do not attempt these techniques against systems you do not own or have explicit written permission to test.
