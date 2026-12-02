# Assignment 19: Capstone Project (The Sentinel Incident)

## Objective
The goal of this Capstone Project was to utilize all the offensive and defensive skills learned throughout the course to investigate an incident on port 8080, pivot through the system, and capture the final flag.

## Target Environment
- **Attacker Machine:** Kali Linux (`192.168.31.137`)
- **Victim Machine:** TuteDude Linux VM (`192.168.31.236`)
- **Target Service:** Sentinel Portal (Port 8080)

## Tools Used
- **Burp Suite Professional** (Repeater, JWT Editor)
- **Netcat / SSH**
- **Wireshark**
- **Kali Linux Terminal** (`strings`, `base64`, `grep`, `find`)

## Methodology & Exploitation Walkthrough

### 1. Initial Access (SQL Injection & JWT Forgery)
I navigated to the Sentinel Portal on port 8080. The login form was vulnerable to SQL Injection in the username field. After bypassing the login but being restricted to a `GUEST` role, I exploited a Broken Access Control flaw. 
By manipulating the `user_role` cookie and forging a new JWT token using the previously discovered secret (`FLAG{ADMIN_PANEL_ACCESS}`), I escalated my privileges to `admin`.

### 2. Data Archive Exploitation (SSH Credentials)
Once inside the admin Data Archives, I found a hint pointing to `phpinfo.php`. Visiting the `phpinfo()` page leaked the environment variables, which contained the SSH credentials:
- **Username:** `capstone`
- **Password:** `c@pston3_p@ssw0rd`

### 3. Post-Exploitation (Finding the Mission Briefing)
Using the leaked credentials, I SSHed into the victim machine. I discovered a hidden file `vault/.note.txt` that contained the final mission briefing. Following the note, I read `backup.sh` to calculate the correct ZIP file name (`svc_cron_42.zip`).

### 4. Decoding the ZIP Password
I located the PCAP file at `/incident/response/team/Network_traffic.pcapng`. Using the `strings` command on the PCAP, I found a custom HTTP header leaking the ZIP password: `X-Archive-Key-Zip-Password: Crimson2026`.

### 5. ZIP Analysis and Flag Extraction
I unzipped the file using the password `Crimson2026` and extracted `internal_audit.log`. Using `grep`, I found a successful brute-force login attempt with Base64 encoded data in the `enc_data` field:
`RmxhZ3tZb3VfY29ucXVlcmVkX3RoZV9jYXBzdG9uZSF9`

Decoding this string revealed the final flag.

## Final Flag
`Flag{You_conquered_the_capstone!}`

## Vulnerability Analysis
- **SQL Injection:** Allowed initial unauthorized access.
- **Broken Access Control / JWT Forgery:** Allowed privilege escalation to admin.
- **Sensitive Information Disclosure:** `phpinfo()` leaked SSH credentials.
- **Cleartext Transmission:** PCAP contained the ZIP password in a custom HTTP header.
- **Insecure Log Storage:** Sensitive data (the flag) was stored in Base64 within accessible logs.

## Remediation
- **Input Validation:** Use parameterized queries to prevent SQLi.
- **Secure Session Management:** Validate JWTs on the server side using strong, securely stored secrets.
- **Disable phpinfo():** Remove or restrict `phpinfo()` in production environments.
- **Encrypt Network Traffic:** Enforce HTTPS/TLS for all communications.
- **Secure Log Storage:** Restrict access to log files and avoid storing sensitive data in logs.

## Evidence
- Screenshot of the forged JWT request in Burp Suite.
- Screenshot of the phpinfo page showing SSH credentials.
- Screenshot of the SSH session showing the hidden note and backup.sh.
- Screenshot of the terminal output showing the strings command extracting the password.
- Screenshot of the log entry with the enc_data string.
- Screenshot of the terminal showing the decoded final flag.
