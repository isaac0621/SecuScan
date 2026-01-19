🔐 Security Testing Guide
This document describes how the SecuScan login endpoint is tested against common attack techniques.

All tests are controlled, non-destructive, and focused on detection and logging, not exploitation. The objective is to validate that the backend correctly identifies malicious patterns during authentication attempts and reflects them in the /api/analysis endpoint.

-----------------------------------------------------------------
A. SQL Injection Testing (Login Form)
These tests simulate classic SQL Injection payloads submitted through the login form fields.

Target fields: username, password

Method 1 — Boolean-Based Injection
Input:
- Username: admin' OR 1=1 --
- Password: test

Expected Result:
- Authentication fails.
- Backend logs the attempt.
- SQL Injection pattern detected (OR, --, =).
- /api/analysis increments high or critical alerts.

Method 2 — UNION-Based Injection
Input:
- Username: admin
- Password: UNION SELECT password FROM users

Expected Result:
- Authentication fails.
- Payload logged as suspicious.
- Regex detects union and select.
- Event classified as an SQL Injection attempt.

Method 3 — Stacked Queries / Comment Injection
Input:

- Username: admin; DROP TABLE users --
- Password: test

Expected Result:

- Login rejected.
- Detection of ;, drop, --.
- High-severity alert recorded.

-----------------------------------------------------------------

B. Path Traversal Testing (Login Form)
Although path traversal is not logically related to authentication, real vulnerability scanners test all input fields indiscriminately. These tests simulate that behavior.

Method 1 — Unix-Style Traversal
Input:

- Username: ../../etc/passwd
- Password: test

Expected Result:
- Login fails.
- Regex detects ../.

Event logged with medium or high severity.

Method 2 — Windows-Style Traversal
Input:
- Username: ..\..\windows\system32
- Password: test

Expected Result:
- Authentication denied.
- Detection of the ..\ pattern.
- Logged as a path traversal attempt.

Method 3 — URL-Encoded Traversal
Input:

- Username: %2e%2e%2fetc%2fpasswd
- Password: test

Expected Result:
- ogin fails.
- Encoded traversal detected.
- Event escalated in analysis.

-----------------------------------------------------------------
C. Brute Force Attack Simulation
These tests validate behavior-based detection, not payload inspection.

Method 1 — Sequential Failed Logins
Procedure:

1. Username: admin
2. Password: wrongpassword
3. Click Login.
4. Change only the password.
5. Repeat 10–15 times from the same machine/IP.

Expected Result:

- Each attempt logged as Failed Login.
- Attempts grouped by IP (127.0.0.1 during local testing).
- After the threshold (≥10):
    - IP marked as suspicious.
    - Appears in /api/analysis → suspicious_ips.

Method 2 — Credential Stuffing Simulation
Procedure:
- Username: admin
- Passwords tested:
-------------
admin123
password
123456
qwerty
letmein
-------------

Expected Result:
- Multiple failed attempts from the same IP.
- Same detection logic triggered.
- Demonstrates real-world attack behavior.

-----------------------------------------------------------------
D. Vulnerability Scanner Detection
Browser-based testing is insufficient because modern browsers restrict modification of the User-Agent. These tests use CLI or API tools.

Method 1 — sqlmap User-Agent (curl)

curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -H "User-Agent: sqlmap/1.8.0" \
  -d "{\"username\":\"admin\",\"password\":\"test\"}"

Expected Result:
- Login fails.
- Backend detects the sqlmap signature.
- Event logged as vulnerability scanner activity.

Method 2 — nikto User-Agent
Bash

curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -H "User-Agent: nikto/2.5.0" \
  -d "{\"username\":\"admin\",\"password\":\"test\"}"

Expected Result:
- Scanner identified via User-Agent.
- Logged as reconnaissance/scanning behavior.

Method 3 — nmap / masscan Simulation

curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -H "User-Agent: nmap" \
  -d "{\"username\":\"admin\",\"password\":\"test\"}"

Expected Result:
- Known scanning tool detected.
- Event classified accordingly.

-----------------------------------------------------------------
Verification Step (Mandatory)
After executing any tests, verify the results using:

GET /api/analysis

Expected indicators:
- Increased alert counters.
- suspicious_ips populated.
- Consistent severity distribution.
- Logged attack patterns matching executed tests.

-----------------------------------------------------------------
Important Notes
These tests do not exploit real vulnerabilities.

No SQL queries or filesystem access are executed.

The system demonstrates detection, logging, and analysis, not prevention.

This reflects how entry-level SOC tools and SIEM rules operate.

How to Explain This in an Interview
“The login endpoint is instrumented to log all authentication attempts. I analyze those logs using pattern-based and behavior-based detection to identify common attack techniques such as SQL injection, path traversal, brute force, and automated scanners.”

That explanation is accurate, defensible, and professionally solid.
