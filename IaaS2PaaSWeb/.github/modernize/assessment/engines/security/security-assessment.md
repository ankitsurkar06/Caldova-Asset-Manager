# Security Assessment Report

**Generated:** 2026-12-23T06:19:29.809979Z

## Summary

| Metric | Count |
|--------|-------|
| Total Findings | 1 |
| CVE Vulnerabilities | 0 |
| CWE Vulnerabilities | 1 |
| Total Rules Assessed | 59 |
| Rules Passed | 58 |

### By Severity

| Severity | Count |
|----------|-------|
| mandatory | 0 |
| optional | 0 |
| potential | 1 |

## CWE Findings (Code-Level Vulnerabilities)

### CWE-778: Insufficient Logging
- **Category:** Credentials & Secrets
- **Severity:** potential
- **Story Points:** 3
- **Files:** Controllers/AccountController.cs

AccountController handles password sign-in (line 30), external login sign-in (line 125), two-factor sign-in (line 206), and sign-out (line 216), but the controller has no audit logging for authentication outcomes or security events.
