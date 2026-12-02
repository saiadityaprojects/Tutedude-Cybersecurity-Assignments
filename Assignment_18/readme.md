# Assignment 18: Log Analysis (Splunk Incident Analysis)

## Objective
The goal of this assignment was to analyze a provided log file to investigate a security incident, identify the number of critical events, find the associated username, and decode the exfiltrated data to retrieve the flag.

## Target
- **Log File:** `network-traffic.log-1772083636110` (provided via TryHackMe)

## Tools Used
- **Kali Linux Terminal** (`grep`, `cut`, `base64`)
- **Wireshark / Splunk** (Optional, but used conceptually for log analysis)

## Methodology

### 1. Initial Analysis
I downloaded the `.gz` log file and extracted it using `gunzip`. Instead of using the Splunk web interface, I used command-line tools to parse the logs efficiently.

### 2. Finding the Number of CRITICAL Events
To find the total number of critical events, I used the `grep` command to count the occurrences of the string "CRITICAL" in the log file:
```bash
grep -c "CRITICAL" network-traffic.log-1772083636110
