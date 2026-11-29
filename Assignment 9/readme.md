# Assignment 9 – Password Reset Flaw (Brute-Force OTP Bypass)

**Author:** Sai Aditya
**Program:** TuteDude Cybersecurity Program
**Category:** Broken Authentication – Insufficient Rate Limiting on OTP Verification

## Overview

This project documents a brute-force attack against the **password reset feature** of the SecureCorp Employee Portal. The "forgot password" flow verifies identity using a 4-digit OTP with no expiry and no attempt limit, making it feasible to brute-force the full keyspace and take over any account, including the administrator's.

| | |
|---|---|
| **Target** | SecureCorp Employee Portal (`192.168.31.236`) |
| **Vulnerable endpoint** | `POST /verify_otp.php` |
| **Vulnerability class** | Broken Authentication / Insufficient Anti-Automation (OWASP A07:2021) |
| **Flag** | `FLAG{BRUTE_FORCE_BYPASS_SUCCESS}` |

## Environment

- **Target VM:** SecureCorp portal over HTTP
- **Attacker machine:** Kali Linux, Burp Suite Chromium browser
- **Tools used:** Burp Suite Professional (Intruder)

## Steps to Reproduce

1. **Login** – Authenticate as a standard employee (credentials `John` / `babayaga`, obtained from the client-side source code).
2. **Trigger a reset** – Go to "Forgot password?" and request a reset for the `admin` account. The app asks for a 4-digit OTP and displays a hint: *"In this lab, codes do not expire and there is no attempt limit."*
3. **Capture the request** – Intercept the `POST /verify_otp.php` request in Burp Suite. The OTP is submitted as a single body parameter:

   ```
   otp=§1234§
   ```

4. **Brute-force the OTP** – Send the request to Burp Intruder, set the payload position on the `otp` value, and configure a Numbers payload from `0000` to `9999` (leading zeros included). Launch the Sniper attack — 10,000 requests total.
5. **Identify the valid code** – Sort results by status code / response length. Nearly all requests return `200 OK` with the same length (the "Invalid OTP" page). One request stands out:

   | Payload | Status | Length |
   |---|---|---|
   | `1337` | `302` (redirect) | `345` |

   The `302` redirect indicates the correct OTP, redirecting to the password reset page.
6. **Take over the account** – Enter `1337` as the OTP in the browser, which is accepted, and set a new password for `admin`. The application confirms the reset and reveals the flag.

## Root Cause

The OTP verification endpoint has **no rate limiting, no account lockout, and no code expiry**. With only 10,000 possible 4-digit values and unlimited attempts, brute-forcing the OTP is trivial and fast (seconds, using an intercepting proxy's automation feature).

## Impact

- Full account takeover of any user, including administrators, via the password reset flow
- No detection or blocking mechanism to slow down or flag the attack
- Low skill/effort barrier: achievable with a free/community-tier automated tool

## Remediation

- **Rate-limit** OTP verification attempts per account and per source IP (e.g. lock after 5 failed attempts).
- **Expire OTPs** after a short window (e.g. 5–10 minutes) and invalidate them after first use.
- Use a **longer, higher-entropy code** (e.g. 6+ digits, or an alphanumeric token) to make brute-forcing impractical.
- Add **account lockout or exponential backoff** after repeated failed verification attempts.
- Log and alert on high-volume OTP verification attempts against a single account.

## Disclaimer

This assessment was performed against an isolated, intentionally vulnerable lab environment (TryHackMe) provided for authorized training purposes only. No real systems, data, or users were involved. Do not attempt these techniques against systems you do not own or have explicit written permission to test.
