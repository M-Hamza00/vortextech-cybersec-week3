# vortextech-cybersec-week3

A beginner-level, structured **security audit of OWASP Juice Shop**, completed as part of
the Cyber Security Internship (Week 3).

## What this is

This repository contains a documented security audit of [OWASP Juice
Shop](https://owasp.org/www-project-juice-shop/) — a deliberately vulnerable web
application published by OWASP for security training. The audit identifies and documents
vulnerabilities across four OWASP Top 10 categories, with reproduction steps, impact
analysis, and remediation recommendations for each.

> ⚠️ **Legal / ethical note:** All testing was performed against a *local, self-hosted*
> Juice Shop instance run specifically for this exercise. No real or production website was
> tested. Only test systems you own or have explicit written permission to test.

## Contents

| File | Description |
|------|-------------|
| `SECURITY_AUDIT_REPORT.md` | The full audit report with all findings |
| `README.md` | This file |
| `screenshots/` | Evidence screenshots for each finding *(add your own)* |

## Vulnerabilities documented

1. **DOM-based Cross-Site Scripting (XSS)** in the product search field — *A03 Injection*
2. **SQL Injection → authentication bypass** on the login form — *A03 / A07*
3. **Sensitive data exposure** via an open `/ftp` directory — *A01 / A05*
4. **Broken access control** on the administration area — *A01*

## How to reproduce the environment

The target was run locally with Docker:

```bash
docker pull bkimminich/juice-shop
docker run -d -p 3000:3000 bkimminich/juice-shop
```

Then open `http://localhost:3000` in a browser. The audit used browser Developer Tools
(F12 → Network / Console) and OWASP ZAP (from [zaproxy.org](https://www.zaproxy.org/)) for
automated scanning.

Full reproduction steps for each finding are in `SECURITY_AUDIT_REPORT.md`.

## Tools used

- OWASP Juice Shop (target)
- Chrome / Firefox Developer Tools
- OWASP ZAP 2.15

## Author

Muhammad Hamza — Cyber Security Internship, Week 3.
