# WDSAPP — Web Application Security Study

> A hands-on security research project analyzing, documenting, and progressively fixing real-world vulnerabilities in a PHP application.  
> Each commit represents a new round of security fixes — see [CHANGELOG](./CHANGELOG.md) for the full version history.

---

## About

**WDSAPP** is a PHP + MySQL application used as the foundation for a practical **Web Application Security** study. The goal is to identify, document, and fix real vulnerabilities, starting from an intentionally vulnerable baseline and progressively hardening the application.

Vulnerabilities covered span across **OWASP Top 10** categories, including:

- Injection (SQL Injection, Command Injection, XXE)
- Remote Code Execution via Web Shell
- Path Traversal / Local File Inclusion
- Open Redirect
- Information Disclosure
- Structural security flaws (CSRF, Rate Limiting, Session Fixation)

---

## Repository Structure

This is a **documentation-only** repository. It contains the security analysis, vulnerability report, and version history of the study.

```
wdsapp-security-study/
├── README.md            # Project overview (this file)
├── CHANGELOG.md         # Version history and fixes applied per commit
└── SECURITY_REPORT.md   # Full vulnerability analysis with technical details
```

> ⚠️ The application source code is kept in a **private repository** as it contains intentionally vulnerable code. This repo focuses on the security documentation and study outcomes.

---

## Vulnerabilities Identified

| # | Vulnerability | Severity | Status |
|---|---|:---:|:---:|
| 1 | Remote Code Execution via Backdoor | 🔴 Critical | ⚠️ Pending |
| 2 | SQL Injection — User Authentication | 🔴 Critical | ⚠️ Pending |
| 3 | SQL Injection — Client Authentication | 🔴 Critical | 🟠 Partial |
| 4 | XML External Entity (XXE) Injection | 🔴 Critical | ⚠️ Pending |
| 5 | Path Traversal via File Read | 🟠 High | ⚠️ Pending |
| 6 | Command Injection via Log Deletion | 🟠 High | ⚠️ Pending |
| 7 | Server Information Exposure | 🟠 High | ⚠️ Pending |
| 8 | Insufficient Input Sanitization | 🟡 Medium | ✅ Fixed |
| 9 | Open Redirect via GET Parameter | 🟡 Medium | ⚠️ Pending |

For full technical details on each vulnerability — including root cause analysis, attack vectors, and recommended fixes — see [`SECURITY_REPORT.md`](./SECURITY_REPORT.md).

---

## Tech Stack

- **Backend:** PHP 7.4+ with PDO (MySQL)
- **Frontend:** AdminLTE + Bootstrap + jQuery
- **Email:** PHPMailer
- **Local environment:** MAMP (Apache + MySQL)

---

## Study Methodology

1. **Static code analysis** — manual review of all PHP files to identify vulnerable patterns
2. **Vulnerability documentation** — each finding documented with severity, affected file, attack vector, and recommended fix
3. **Comparative patching** — fixes applied incrementally across commits, comparing vulnerable vs patched behavior
4. **OWASP mapping** — each vulnerability mapped to the corresponding OWASP Top 10 category

---

*Web Application Security Study — WDSAPP*
