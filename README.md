# 🛡️ End-to-End Web Application Security Hardening

> **Security Project** | Docker · OWASP Juice Shop · ModSecurity WAF · OWASP CRS · Penetration Testing

---

## 📌 Overview

In this project, I built a complete **web application security hardening pipeline** — from deploying a vulnerable application, to identifying critical vulnerabilities, to deploying a WAF that blocks attacks in real time. This simulates the full lifecycle of a security engineer protecting a web application.

---

## 🎯 Objectives

- Deploy a vulnerable web application in a containerized environment
- Identify critical vulnerabilities through manual and automated testing
- Deploy and configure a Web Application Firewall (WAF)
- Demonstrate real-time attack prevention
- Document findings and remediation strategies

---

## 🧰 Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Docker/Podman** | Containerized lab environment |
| **OWASP Juice Shop** | Intentionally vulnerable web application |
| **ModSecurity** | Open-source Web Application Firewall (WAF) |
| **OWASP Core Rule Set (CRS)** | WAF ruleset for detecting common attacks |
| **Nginx** | Reverse proxy for WAF deployment |
| **Burp Suite / Manual Testing** | Vulnerability identification and exploitation |

---

## 🔬 Lab Architecture

```
[Attacker]
     |
     | Malicious HTTP Requests (SQLi, XSS)
     ↓
[ModSecurity WAF + OWASP CRS]  ← Reverse Proxy
     |
     | Clean traffic only
     ↓
[OWASP Juice Shop - Docker Container]
     |
     | Application Logs
     ↓
[Security Analysis & Reporting]
```

---

## 🚀 Project Walkthrough

### Phase 1: Environment Setup

Deployed a containerized lab using Docker featuring OWASP Juice Shop as the vulnerable backend:

```bash
# Deploy OWASP Juice Shop
docker pull bkimminich/juice-shop
docker run -d -p 3000:3000 bkimminich/juice-shop

# Verify deployment
curl http://localhost:3000
```

---

### Phase 2: Vulnerability Assessment

Conducted manual and automated security testing to identify critical vulnerabilities:

#### SQL Injection (SQLi)
```
# Payload used to bypass authentication
Email: ' OR 1=1--
Password: anything

# URL-based injection
GET /rest/products/search?q=1' UNION SELECT * FROM Users--
```

**Impact:** Full database access, authentication bypass, data exfiltration.

#### Cross-Site Scripting (XSS)
```javascript
// Reflected XSS payload
<script>alert('XSS')</script>

// DOM-based XSS
<img src=x onerror=alert(document.cookie)>
```

**Impact:** Session hijacking, credential theft, malicious redirects.

---

### Phase 3: WAF Deployment (ModSecurity + OWASP CRS)

Successfully deployed and configured **ModSecurity WAF** as a reverse proxy in front of the Juice Shop:

```nginx
# Nginx reverse proxy config with ModSecurity
server {
    listen 80;
    
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity/modsec_includes.conf;
    
    location / {
        proxy_pass http://juice-shop:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Configured **OWASP Core Rule Set (CRS)** to detect and block:
- SQL Injection patterns
- XSS payloads
- Command injection
- Path traversal attacks
- Protocol violations

---

### Phase 4: Attack Mitigation — Real-Time Blocking

Demonstrated real-time attack prevention by replaying the same attacks through the WAF:

**SQLi Attempt — BLOCKED:**
```
Request:  GET /rest/products/search?q=1' UNION SELECT * FROM Users--
Response: 403 Forbidden — ModSecurity blocked the request
WAF Log:  [SQLi] Pattern match "union select" at ARGS:q
```

**XSS Attempt — BLOCKED:**
```
Request:  POST /profile with payload <script>alert(1)</script>
Response: 403 Forbidden — ModSecurity blocked the request
WAF Log:  [XSS] Pattern match "<script>" at ARGS:username
```

---

### Phase 5: Security Reporting

Documented complete findings including:

**Vulnerability Summary:**

| Vulnerability | Severity | Status |
|--------------|----------|--------|
| SQL Injection | Critical | Blocked by WAF + Input Validation |
| Cross-Site Scripting (XSS) | High | Blocked by WAF + Output Encoding |
| Authentication Bypass | Critical | Mitigated via WAF rules |

**Remediation Strategies:**

- **Input Validation** — Reject any input containing SQL metacharacters
- **Output Encoding** — Encode all user-supplied data before rendering
- **Parameterized Queries** — Prevent SQLi at the application layer
- **WAF Rules** — OWASP CRS as a defense-in-depth layer
- **CSP Headers** — Content Security Policy to prevent XSS

---

## 🧠 MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|----|-------------|
| Exploit Public-Facing Application | T1190 | SQLi and XSS against web app |
| Valid Accounts | T1078 | Authentication bypass via SQLi |
| Steal Web Session Cookie | T1539 | XSS used for session hijacking |

---

## 📚 What I Learned

- Deploying and managing containerized security lab environments with Docker
- Conducting real-world web application penetration testing (SQLi, XSS)
- Configuring ModSecurity WAF with OWASP CRS as a reverse proxy
- Understanding the attacker mindset to build better defenses
- Writing professional security reports with PoC and remediation strategies
- Applying defense-in-depth principles to web application security

---

## 👤 Author

**Abdelrahman Mohamed Hussein** — SOC Analyst  
[LinkedIn](https://www.linkedin.com/in/abd-el-rahman-mohamed-hussein-a6071b256) | [GitHub](https://github.com/abdelrahman-28m)# -End-to-End-Web-Application-Security-Hardening
