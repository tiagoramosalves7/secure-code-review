# WDSAPP — Security Vulnerability Report

> **Comparative Analysis:** `wdsapp` (original) vs `wdsapp_fixed` (patched)

---

## Overview

| | Original Project | Patched Project |
|---|---|---|
| **Stack** | PHP + MySQL (PDO) + AdminLTE | PHP + MySQL (PDO) + AdminLTE |
| **Vulnerabilities found** | 9 | — |
| **Fully fixed** | — | 1 |
| **Partially fixed** | — | 1 |
| **Pending** | — | 7 |

### Vulnerability Summary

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

---

## Vulnerability Details

---

### 1. Remote Code Execution (RCE) via Backdoor

**Severity:** 🔴 Critical  
**Status:** ⚠️ Pending

#### Description

A web shell file was found in the import directory, capable of executing arbitrary operating system commands passed via GET parameter. Anyone who discovers the URL can run commands on the server with PHP process privileges.

#### Impact

- Arbitrary command execution on the server
- Sensitive data exfiltration, including database credentials
- Malware installation, ransomware, or C2 agent deployment
- Full server takeover via privilege escalation

#### Key Concepts

- **RCE — Remote Code Execution:** remote execution of arbitrary code on the server
- **Web Shell:** malicious script providing an HTTP-based command interface to the attacker
- **OWASP A03:2021 — Injection**

#### Recommended Fix

Remove the file immediately and audit all PHP files for dangerous functions (`system`, `exec`, `shell_exec`, `passthru`).

---

### 2. SQL Injection — User (Admin) Authentication

**Severity:** 🔴 Critical  
**Status:** ⚠️ Pending

#### Description

The `authUser()` function builds SQL queries via **direct string concatenation** with no sanitization or prepared statements. An attacker can manipulate the email or password fields to alter the query logic and gain admin access without valid credentials.

#### Attack Example

Payload inserted in the email field:
```
' OR '1'='1' --
```

Resulting query (returns all users, bypasses authentication):
```sql
SELECT * FROM users WHERE email = '' OR '1'='1' -- ' AND senha = '...'
```

#### Impact

- Authentication bypass — admin access without knowing credentials
- Data extraction via UNION-based or Error-based SQLi
- Database record modification or deletion

#### Key Concepts

- **SQL Injection:** insertion of malicious SQL code into queries via unsanitized input
- **Prepared Statements / Parameterized Queries:** secure mechanism that separates code from data
- **OWASP A03:2021 — Injection**

#### Recommended Fix

Replace all string-concatenated queries with PDO Prepared Statements using parameter binding.

---

### 3. SQL Injection — Client Authentication

**Severity:** 🔴 Critical  
**Status:** 🟠 Partial

#### Description

The `clientAuth()` function suffers from the same SQL Injection issue as `authUser()`. The patched version applied a problematic partial fix: an early `return` statement that stops execution before the query runs — effectively **disabling authentication** instead of fixing it (dead code / unreachable code).

#### Key Concepts

- **Dead Code / Unreachable Code:** code that never executes after a `return` statement
- **Security by Accident:** accidental mitigation that does not address the root cause
- **Prepared Statements:** correct approach to permanently eliminate SQL Injection

#### Recommended Fix

Replace the vulnerable function with a PDO Prepared Statement implementation.

> ⚠️ **Note:** client authentication is **broken** in the patched version — login returns the SQL string instead of query results.

---

### 4. XML External Entity (XXE) Injection

**Severity:** 🔴 Critical  
**Status:** ⚠️ Pending

#### Description

The system allows XML file uploads and processing without **disabling external entity (DTD) processing**. A malicious XML file can force the server to read local system files, make internal HTTP requests (SSRF), or cause Denial of Service.

#### Attack Example

A proof-of-concept XML file was included in the repository demonstrating how an attacker could read `/etc/passwd` by declaring an external entity pointing to a local file path.

#### Impact

- Reading sensitive server files (config files, `.env`, system files)
- **SSRF** — Server-Side Request Forgery: requests to internal network services
- **Billion Laughs Attack** — DoS via exponential entity expansion

#### Key Concepts

- **XXE — XML External Entity:** XML entities referencing resources external to the document
- **DTD — Document Type Definition:** XML validation schema allowing entity declarations
- **SSRF — Server-Side Request Forgery:** forcing the server to make arbitrary requests
- **OWASP A05:2021 — Security Misconfiguration**

#### Recommended Fix

Disable external entity loading and use safe flags (`LIBXML_NONET | LIBXML_NOERR`) when parsing XML. Remove the PoC file from the repository.

---

### 5. Path Traversal via File Read

**Severity:** 🟠 High  
**Status:** ⚠️ Pending

#### Description

A GET parameter is passed directly to `file_get_contents()` with no path validation or normalization. An authenticated user can use `../` sequences to navigate the file system and read files outside the intended `log/` directory.

#### Attack Examples

```
# Read database credentials
?log=../config/config.php

# Read Linux system password file
?log=../../../../etc/passwd
```

#### Key Concepts

- **Path Traversal / Directory Traversal:** navigating outside the allowed directory via `../`
- **Local File Inclusion (LFI):** reading arbitrary local files from the server
- **OWASP A01:2021 — Broken Access Control**

#### Recommended Fix

Resolve the real path with `realpath()` and validate that it starts with the allowed directory path before reading the file.

---

### 6. Command Injection via Log Deletion

**Severity:** 🟠 High  
**Status:** ⚠️ Pending

#### Description

The log deletion endpoint receives base64-encoded POST data, decodes it, and passes it directly to `system()` without sanitization. An attacker can inject additional commands using shell metacharacters (`;`, `|`, `&&`) after the file path.

#### Key Concepts

- **Command Injection:** OS command injection via unsanitized input
- **Shell Metacharacters:** `;` `|` `&&` `||` used to chain or condition commands
- **Base64 is not security:** base64 encoding does not protect against injections
- **OWASP A03:2021 — Injection**

#### Recommended Fix

Replace `system("rm ...")` with PHP's native `unlink()` function combined with `realpath()` path validation. Never use shell commands for file operations.

---

### 7. Server Information Exposure

**Severity:** 🟠 High  
**Status:** ⚠️ Pending

#### Description

A `phpinfo.php` file is publicly accessible, displaying a complete server inventory including PHP version, active extensions, security settings, absolute file system paths, and environment variables.

#### Impact

- **Information Disclosure:** exposure of internal architecture, versions, and configurations
- Enables targeted attacks exploiting CVEs for specific versions
- Reveals absolute server paths
- Exposes security configurations useful for calibrating exploits

#### Key Concepts

- **Information Disclosure / Information Leakage:** leaking sensitive environmental information
- **Attack Surface:** expanded attack surface by exposing environment details
- **OWASP A05:2021 — Security Misconfiguration**

#### Recommended Fix

Remove the file immediately from all environments. `phpinfo()` should only be used temporarily in local, non-exposed development environments.

---

### 8. Insufficient Input Sanitization — Password Field (Client)

**Severity:** 🟡 Medium  
**Status:** ✅ Fixed

#### Description

The original version applied no sanitization to the password field before sending it to authentication. The patched version added a `preg_replace` that removes characters outside a permitted set (allowlist), reducing the attack surface for character-based injections.

#### Fix Applied

```php
$password = preg_replace('/[^A-Za-z0-9\-!@#$%]/', '', $password);
```

#### Key Concepts

- **Input Sanitization:** removing dangerous characters from user input
- **Allowlist vs Denylist:** the fix uses an allowlist (defines what is permitted) — the safer approach
- **Defense in Depth:** multiple independent layers of protection

> ⚠️ **Note:** this fix is a valid **additional defense layer**, but does **not eliminate** the underlying SQL Injection vulnerability in `clientAuth()`. The definitive solution requires Prepared Statements.

---

### 9. Open Redirect via GET Parameter

**Severity:** 🟡 Medium  
**Status:** ⚠️ Pending

#### Description

A GET parameter is used as a redirect destination via `header()` with no domain or format validation. An attacker can craft links with a legitimate-looking domain that redirect to malicious sites.

#### Attack Example

```
# Link that appears legitimate but leads to phishing
https://target-domain.com/view_api.php?next=https://evil.com/phishing-page
```

#### Key Concepts

- **Open Redirect:** redirect to arbitrary URL without destination validation
- **Phishing:** using the redirect to deceive users with apparently legitimate URLs
- **OWASP A01:2021 — Broken Access Control**

#### Recommended Fix

Parse the destination URL with `parse_url()` and validate that the host matches the application's own domain before redirecting. Allow only relative URLs or same-domain redirects.

---

## Additional Structural Vulnerabilities

### Hardcoded Credentials

Database credentials are stored directly in source code. Credentials should never be committed to version control. Migrate to environment variables using a `.env` file with a library like `vlucas/phpdotenv`, or use a dedicated secrets manager.

---

### Missing CSRF Protection

Authentication forms and critical actions (create, edit, delete) do not implement CSRF tokens. A malicious site can trick authenticated users into performing unwanted actions without their consent. Generate and validate a unique per-session token on all POST forms.

---

### Missing Rate Limiting

Authentication endpoints do not limit login attempts, making them vulnerable to **brute force** and **credential stuffing** attacks. Implement temporary lockout after N failed attempts or use tools like fail2ban.

---

### Session Fixation

The session ID is not regenerated after successful login. Add `session_regenerate_id(true)` immediately after confirming valid authentication to prevent Session Fixation attacks.

---

### robots.txt Revealing Internal Structure

The `robots.txt` file explicitly lists internal directories, providing attackers with a map of the application structure. `robots.txt` offers no protection — it only informs. Remove references to sensitive directories.

---

## Action Plan

### 🔴 Priority 1 — Critical (Immediate, before any production deploy)

- [ ] Remove web shell file from server and repository history
- [ ] Replace **all** queries with Prepared Statements and parameter binding
- [ ] Disable external entity processing in the XML parser
- [ ] Remove server information exposure file from all exposed environments
- [ ] Remove XXE proof-of-concept file from the repository

### 🟠 Priority 2 — High (Short Term)

- [ ] Add path validation with `realpath()` before file read operations
- [ ] Replace shell-based file deletion with `unlink()` and path validation
- [ ] Validate redirect destination domain before any `header("Location: ...")` call

### 🟡 Priority 3 — Structural (Medium Term)

- [ ] Migrate credentials to environment variables (`.env`)
- [ ] Implement CSRF tokens on all forms
- [ ] Add rate limiting on authentication endpoints
- [ ] Call `session_regenerate_id(true)` after successful login
- [ ] Review `robots.txt` removing references to internal directories
- [ ] Fix `clientAuth()` with Prepared Statements (function is broken in patched version)

---

*Generated by comparative static code analysis — WDSAPP Security Review*
