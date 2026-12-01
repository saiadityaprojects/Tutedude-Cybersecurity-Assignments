# Assignment 16: Fuzzing

## Objective
The goal of this assignment was to discover a hidden page on the SecureCorp portal, perform parameter/cookie fuzzing to bypass access controls, and extract leaked system information and the flag.

## Target
- **IP Address:** `192.168.31.236`
- **Application:** SecureCorp Employee Portal

## Tools Used
- **ffuf** (for directory and file fuzzing)
- **Burp Suite Professional** (for intercepting and manipulating requests)
- **Web Browser** (Burp Chromium)

## Methodology

### 1. Reconnaissance & Discovery
I began by performing directory fuzzing with `ffuf` to find hidden files and pages. The scan revealed a `robots.txt` file.

Navigating to `http://192.168.31.236/robots.txt` exposed a developer comment:
