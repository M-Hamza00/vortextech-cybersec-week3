# Security Audit Report — OWASP Juice Shop

**Track:** Cyber Security Internship — Week 3
**Author:** Muhammad Hamza
**Date:** July 2026
**Target:** OWASP Juice Shop (deliberately vulnerable practice application)
**Environment:** Local instance at `http://localhost:3000` (Docker)

> **Authorization note:** All testing was performed against a local OWASP Juice Shop
> instance run specifically for this exercise. Juice Shop is a vulnerable-by-design
> application published by OWASP for security training. No real or production system
> was tested.

---

## 1. Executive Summary

This report documents a beginner-level, structured security audit of OWASP Juice Shop.
Testing was performed manually using the browser and its Developer Tools, supported by
OWASP ZAP for automated scanning. The audit identified vulnerabilities across **four**
distinct OWASP categories:

| # | Finding | Category (OWASP Top 10) | Severity |
|---|---------|--------------------------|----------|
| 1 | DOM-based Cross-Site Scripting in the search field | A03 – Injection (XSS) | High |
| 2 | SQL Injection allowing authentication bypass | A03 – Injection / A07 – Auth Failures | Critical |
| 3 | Sensitive data exposure via open `/ftp` directory | A01 / A05 – Misconfiguration | High |
| 4 | Broken access control on the administration area | A01 – Broken Access Control | High |

Each finding includes what was found, how it was found, its potential real-world
impact, and a practical remediation recommendation.

---

## 2. Scope & Methodology

**In scope:** The single local Juice Shop instance at `http://localhost:3000`.

**Approach:**
1. Manual exploration of forms, search, and the login flow.
2. Injection of test payloads (e.g. `<script>`/`<iframe>` for XSS, `' OR 1=1--` for SQLi).
3. Inspection of HTTP requests/responses using browser DevTools (F12 → Network).
4. Automated passive + active scanning with OWASP ZAP against the local instance.
5. Mapping each finding to the OWASP Top 10 and writing remediation guidance.

**Tools used:**
- Google Chrome / Firefox Developer Tools (Network + Console tabs)
- OWASP ZAP 2.15 (automated scanner + passive scan)
- The Juice Shop score board (`/#/score-board`) to confirm challenge completion

---

## 3. Environment Setup

Juice Shop was run locally using Docker:

```bash
docker pull bkimminich/juice-shop
docker run -d -p 3000:3000 bkimminich/juice-shop
```

The application was then accessed at `http://localhost:3000`. OWASP ZAP was pointed at
the same base URL for automated scanning.

---

## 4. Findings

### Finding 1 — DOM-based Cross-Site Scripting (XSS) in the Search Field

**Category:** A03 – Injection (Cross-Site Scripting)
**Severity:** High

**Description:**
The product search feature reflects the user-supplied search term directly into the page
(the DOM) without sanitization or output encoding. A crafted payload is interpreted as
HTML/JavaScript by the browser and executes.

**Steps to reproduce (how I found it):**
1. On the top navigation, click the search icon.
2. Instead of a normal keyword, enter the payload:
   ```
   <iframe src="javascript:alert(`xss`)">
   ```
3. Press Enter. The URL becomes:
   ```
   http://localhost:3000/#/search?q=<iframe src="javascript:alert(`xss`)">
   ```
4. An alert box pops up, confirming that injected script executes in the page context.

> *[Insert screenshot: the alert('xss') box appearing over the search results.]*

**Potential impact:**
An attacker could craft a malicious link and send it to a victim. When opened, the script
runs in the victim's browser with the victim's session — enabling **session/cookie theft,
credential harvesting via fake login prompts, keylogging, or redirecting the user to a
phishing site.** Because it runs with the victim's privileges, it can perform any action
the victim can.

**Remediation:**
- **Encode all user-controlled data before rendering it** into the DOM (context-aware
  output encoding for HTML, attributes, and JavaScript contexts).
- Avoid inserting raw user input with `innerHTML` / `bypassSecurityTrust*`; use safe
  framework bindings that auto-escape (e.g. Angular interpolation `{{ }}`).
- Add a **Content-Security-Policy (CSP)** header to block inline script execution as a
  defense-in-depth layer.

---

### Finding 2 — SQL Injection Leading to Authentication Bypass

**Category:** A03 – Injection / A07 – Identification & Authentication Failures
**Severity:** Critical

**Description:**
The login endpoint builds its SQL query by concatenating user input directly into the
query string. By injecting SQL syntax into the email field, an attacker can alter the
query logic and bypass authentication entirely — logging in as the first user in the
database (the administrator) without knowing any password.

**Steps to reproduce (how I found it):**
1. Navigate to the Login page (`/#/login`).
2. In the **Email** field, enter:
   ```
   ' OR 1=1--
   ```
3. In the **Password** field, enter any value (e.g. `test`).
4. Click **Log in**. The application logs you in as the administrator account
   (`admin@juice-sh.op`).
5. Confirm by opening DevTools → Network → the `login` request returns a valid auth
   token, and the UI now shows an authenticated admin session.

> *[Insert screenshot: successful login as admin after submitting the injection payload.]*

**Potential impact:**
This is a **critical** flaw. An attacker gains full administrative access **without
credentials**, exposing all customer data, orders, and admin functionality. The same
injection class can often be extended to **read, modify, or delete the entire database**,
making it one of the most damaging vulnerabilities a web app can have.

**Remediation:**
- **Use parameterized queries / prepared statements** so user input is always treated as
  data, never as executable SQL.
- Use an ORM with safe query builders rather than string concatenation.
- Apply **input validation** and least-privilege database accounts so a compromise is
  contained.
- Enforce proper authentication (hashed passwords, account lockout) as defense in depth.

---

### Finding 3 — Sensitive Data Exposure via Open `/ftp` Directory

**Category:** A01 – Broken Access Control / A05 – Security Misconfiguration
**Severity:** High

**Description:**
The application exposes a publicly accessible `/ftp` directory that lists and serves
internal files, including confidential business documents. No authentication is required
to browse or download them.

**Steps to reproduce (how I found it):**
1. In the browser, navigate directly to:
   ```
   http://localhost:3000/ftp
   ```
2. A directory listing appears containing files such as `acquisitions.md`,
   `legal.md`, coupon backups, and other internal documents.
3. Click `acquisitions.md` to download and read a confidential internal document that
   should never be publicly available.

> *[Insert screenshot: the /ftp directory listing and the contents of acquisitions.md.]*

**Potential impact:**
Confidential business information (planned acquisitions, internal legal notes, backup
files) is disclosed to anyone on the internet. This can enable **corporate espionage,
insider-trading-style abuse, or further attacks** using leaked credentials/coupons found
in the exposed files. Sensitive data exposure like this frequently leads to reputational
and regulatory damage.

**Remediation:**
- **Never expose internal/backup directories** to the web root. Move them outside the
  publicly served path.
- Disable directory listing on the web server.
- Enforce authentication and authorization for any file-download endpoints, and validate
  requested file paths to prevent traversal.
- Store confidential documents in a secured store, not on the web server.

---

### Finding 4 — Broken Access Control on the Administration Section

**Category:** A01 – Broken Access Control
**Severity:** High

**Description:**
The client-side administration interface can be reached directly by URL, and sensitive
administrative API endpoints do not consistently enforce that the caller is an
administrator. A low-privileged or unauthenticated user can access functionality intended
only for admins.

**Steps to reproduce (how I found it):**
1. While logged in as a normal (or admin, via Finding 2) user, navigate directly to:
   ```
   http://localhost:3000/#/administration
   ```
2. The administration panel loads, showing registered users and product reviews.
3. Using DevTools → Network, observe that the underlying API calls (e.g. requests to
   `/rest/` and `/api/` admin endpoints) return data without a proper server-side role
   check.

> *[Insert screenshot: the administration panel showing the user list.]*

**Potential impact:**
Unauthorized users can view and manipulate data belonging to all users (accounts,
reviews, orders). Broken access control is consistently ranked the **#1 web application
risk** because it directly breaks the trust boundary between users and administrators.

**Remediation:**
- **Enforce authorization checks on the server for every request** — never rely on hiding
  UI routes on the client.
- Apply role-based access control (RBAC) and deny by default.
- Validate the authenticated user's role/ownership on each API endpoint that returns or
  modifies sensitive data.

---

## 5. Additional Observation (from OWASP ZAP passive scan)

ZAP's passive scan flagged several **missing security headers**, including
`Content-Security-Policy`, `X-Content-Type-Options`, and `Strict-Transport-Security`.
These are low-severity on their own but weaken defense-in-depth and make attacks like the
XSS in Finding 1 easier to exploit.

**Remediation:** Add standard security headers at the web server / application layer.

---

## 6. Summary Table

| Finding | Category | Severity | Core Remediation |
|---------|----------|----------|------------------|
| DOM XSS in search | A03 Injection (XSS) | High | Context-aware output encoding + CSP |
| SQLi auth bypass | A03 / A07 | Critical | Parameterized queries |
| `/ftp` data exposure | A01 / A05 | High | Remove public access to internal files |
| Admin access control | A01 | High | Server-side authorization checks |
| Missing security headers | A05 | Low | Add security headers |

---

## 7. Conclusion

This audit demonstrates that even a single web application can contain multiple high-impact
vulnerabilities spanning injection, authentication, access control, and data exposure. The
most severe finding (SQL injection authentication bypass) alone could compromise the entire
application. The common thread across remediations is a familiar security principle:
**never trust user input, and always enforce authorization on the server.** Applying input
validation/parameterization, output encoding, proper access control, and secure
configuration would resolve the issues identified here.

---

*Prepared by Muhammad Hamza as part of the Cyber Security Internship — Week 3 practical exercise using OWASP
Juice Shop, a legal vulnerable-by-design training target.*
