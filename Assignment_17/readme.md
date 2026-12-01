# Assignment 17: SSRF (Server-Side Request Forgery)

## Objective
The goal of this assignment was to exploit a Server-Side Request Forgery (SSRF) vulnerability to access internal system files and retrieve the flag.

## Target
- **IP Address:** `192.168.31.236`
- **Vulnerable Endpoint:** `/api_fetch.php` (Avatar Sync feature)

## Tools Used
- **Burp Suite Professional** (Repeater)
- **Web Browser** (Burp Chromium)

## Methodology

### 1. Initial Access
Following the clues from the previous Fuzzing assignment, I logged into the portal as the developer user **Abhishek** using the leaked password `hunter@123`. The dashboard revealed an **Avatar Sync (Legacy)** feature.

### 2. Identifying the SSRF
I intercepted the request sent by the Avatar Sync form. It was a `POST` request to `/api_fetch.php` with a `url` parameter. This parameter was vulnerable because it allowed the server to fetch arbitrary URLs on behalf of the user.

### 3. Exploitation (Internal File Read)
I used Burp Repeater to test the `file://` protocol wrapper:
