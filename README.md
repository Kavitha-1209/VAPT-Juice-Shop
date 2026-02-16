# 🛡️ VAPT Assessment Report  
## OWASP Juice Shop Security Evaluation

---

# 🔎 Executive Summary

A structured Vulnerability Assessment and Penetration Testing (VAPT) engagement was conducted on OWASP Juice Shop deployed in a controlled local environment.

The objective was to identify, exploit, and document security weaknesses aligned with the OWASP Top 10 risk categories.

The assessment revealed multiple High-Severity vulnerabilities affecting authentication, authorization, and input validation mechanisms. If exploited in a production environment, these weaknesses could result in full system compromise.

---

# 📌 Engagement Details

| Parameter | Value |
|-----------|--------|
| Target Application | OWASP Juice Shop |
| Deployment Method | Docker |
| Testing Type | Black-Box Testing |
| Testing Scope | Authentication, Authorization, Input Validation |
| Target URL | http://localhost:3000 |
| Environment | Localhost (Controlled Lab) |

---

# 🧪 Methodology

The testing followed a structured penetration testing workflow:

1. Reconnaissance & Enumeration  
2. Attack Surface Analysis  
3. Vulnerability Identification  
4. Exploitation & Proof of Concept  
5. Risk Evaluation  
6. Remediation Recommendations  

Testing aligned with OWASP Top 10 2021 standards.

---

# 🚨 Vulnerability Findings

---

## 1️⃣ Lack of Brute Force Protection

**OWASP Category:** A07 – Identification and Authentication Failures  
**Severity:** High  
**CVSS (Estimated):** 8.1  

### Description
The login endpoint does not implement rate limiting or account lockout mechanisms. Unlimited authentication attempts are permitted.

### Proof of Concept
Repeated login attempts were performed using incorrect passwords. The application did not restrict or throttle requests.

### Security Risk
An attacker can execute:
- Brute-force attacks  
- Credential stuffing  
- Automated password spraying  

### Business Impact
Account compromise leading to unauthorized access and data exposure.

### Remediation
- Implement rate limiting
- Enforce account lockout policy
- Introduce CAPTCHA after failed attempts
- Monitor suspicious login patterns

---

## 2️⃣ Unauthorized Access to Admin API Endpoint

**OWASP Category:** A01 – Broken Access Control  
**Severity:** High  
**CVSS (Estimated):** 8.6  

### Description
The administrative endpoint:

/rest/admin/application-version

is accessible without authentication.

### Proof of Concept

Accessed:

http://localhost:3000/rest/admin/application-version  

Response:

{"version":"19.1.1"}

No authentication token required.

### Security Risk
Exposure of administrative API endpoints enables:
- Information disclosure
- Enumeration of backend components
- Further privilege escalation attempts

### Business Impact
Sensitive system metadata disclosure increases attack surface.

### Remediation
- Enforce Role-Based Access Control (RBAC)
- Validate JWT/session before granting access
- Return HTTP 403 for unauthorized users
- Protect admin routes with middleware validation

---

## 3️⃣ SQL Injection via Search Function

**OWASP Category:** A03 – Injection  
**Severity:** Critical  
**CVSS (Estimated):** 9.0  

### Description
The search parameter is vulnerable to SQL Injection due to improper input handling.

### Payload Used

' OR 1=1--

### Observed Behavior
- Application returned unexpected results
- SQL error messages were triggered
- Error-based injection confirmed

### Security Risk
An attacker can:
- Extract sensitive database records
- Modify stored data
- Bypass authentication
- Dump user credentials

### Business Impact
Complete database compromise.

### Remediation
- Use Parameterized Queries (Prepared Statements)
- Implement ORM-level protections
- Sanitize and validate all user inputs
- Suppress detailed database error messages

---

## 4️⃣ Weak / Default Admin Credentials

**OWASP Category:** A07 – Identification and Authentication Failures  
**Severity:** High  
**CVSS (Estimated):** 8.8  

### Description
The administrator account uses predictable default credentials.

### Proof of Concept

Email: admin@juice-sh.op  
Password: admin123  

Authentication succeeded without mandatory password reset.

### Security Risk
Attackers can gain full administrative control through simple credential guessing.

### Business Impact
- Data manipulation  
- Privilege escalation  
- System takeover  

### Remediation
- Enforce strong password complexity rules
- Disable default credentials
- Force password change on first login
- Implement Multi-Factor Authentication (MFA)

---

# 📊 Risk Summary Matrix

| Vulnerability | Severity | OWASP Category | Risk Level |
|--------------|----------|----------------|------------|
| Brute Force Protection Missing | High | A07 | High |
| Unauthorized Admin API Access | High | A01 | High |
| SQL Injection | Critical | A03 | Critical |
| Weak Admin Credentials | High | A07 | High |

---

# 📸 Evidence

All exploitation screenshots are available in the `/Screenshots` directory:

- 01-Target-Run.png  
- 02-Bruteforce-Test.png  
- 03-Admin-Endpoint-Access.png  
- 04-SQLInjection.png  
- 05-Admin-Login.png  

---

# 🛠️ Tools & Techniques Used

- Docker
- Browser Developer Tools
- Manual Payload Crafting
- HTTP Request Manipulation
- Endpoint Enumeration

---

# 🔐 Security Recommendations

To mitigate the identified risks, the application must implement:

- Secure authentication workflows
- Role-Based Access Control (RBAC)
- Prepared Statements for database queries
- Input validation and sanitization
- Strong password enforcement policies
- Proper error handling mechanisms

---

# 🧠 Conclusion

The assessment demonstrates multiple high-risk vulnerabilities that directly impact authentication, authorization, and database security.

If deployed in a real-world production environment, these weaknesses could result in full system compromise.

This engagement highlights the importance of secure coding practices, proper access control implementation, and defense-in-depth security strategies.

---

# 👩‍💻 Author

VAPT Assessment performed as part of cybersecurity practical implementation and secure application analysis training.