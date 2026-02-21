# CHANGELOG — WDSAPP Security Study

> Version history and security fixes applied to the application.  
> Each entry corresponds to a commit in the private source repository.

---

## How to use this file

Each time a new version is pushed, add an entry at the top of this file following the template below:

```
## [vX.X] — Short description
**Commit:** `hash`

### ✅ Fixed
- Description of the vulnerability fixed and how it was resolved

### 🟠 Partially Fixed
- Description of what was done and what still needs to be addressed

### ⚠️ Pending
- Categories of vulnerabilities not yet addressed in this version

### 📝 Notes
- Technical notes, implementation decisions, known limitations
```

---

## Versions

---

## [v0.2] — Partial Security Improvements
**Commit:** *(fill with commit hash)*

### ✅ Fixed
- **[Medium] Input Sanitization — password field**  
  Added allowlist-based `preg_replace` on the password field prior to authentication, stripping characters outside the permitted set. Reduces the injection attack surface on this input.

### 🟠 Partially Fixed
- **[Critical] SQL Injection — Client Authentication**  
  Applied a mitigation that prevents the vulnerable query from executing. However, the approach introduced a side effect that broke the client login flow entirely (dead code). Root cause — missing Prepared Statements — has not yet been addressed and requires a proper fix in the next version.

### ⚠️ Pending
- 3 critical Injection vulnerabilities
- 2 high-risk file handling vulnerabilities
- Server information exposure
- Unvalidated redirect
- Structural issues: hardcoded credentials, missing CSRF protection, missing rate limiting, session fixation, internal structure exposed via robots.txt

### 📝 Notes
- The input sanitization applied is a valid defense-in-depth layer but does not eliminate the underlying SQL Injection vulnerability. Prepared Statements are required for a definitive fix.
- Client login is **non-functional** in this version as a consequence of the partial fix applied.

---

## [v0.1] — Initial Vulnerable Baseline
**Commit:** *(fill with commit hash)*

### 📋 Initial State
Original application with no security fixes applied. Contains all vulnerabilities identified in the initial static analysis, serving as the baseline for the comparative security study.

### ⚠️ Vulnerabilities Present
- 4 critical Injection vulnerabilities
- 3 high-risk vulnerabilities
- 2 medium-risk vulnerabilities
- Multiple structural security issues

For full technical details on each vulnerability, see [`SECURITY_REPORT.md`](./SECURITY_REPORT.md).

---

*For detailed technical analysis — root causes, attack vectors, and fixes — see [`SECURITY_REPORT.md`](./SECURITY_REPORT.md).*
