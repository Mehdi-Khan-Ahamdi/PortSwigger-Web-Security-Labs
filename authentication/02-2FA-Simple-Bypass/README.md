# Lab 02: 2FA Simple Bypass

## 1. Lab Summary

This lab demonstrates a two-factor authentication (2FA) bypass on `https://<lab-id>.web-security-academy.net`. After validating the first factor (`carlos:<redacted-password>`), the server immediately issues a fully authenticated session cookie and merely redirects the browser to `/login2` for the verification code. Because `/my-account` only checks for a valid session cookie and never verifies a server-side 2FA completion flag (such as `mfa_verified`), navigating directly to `/my-account` bypasses the second factor completely.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (2FA Forced-Browsing Bypass) |
| Difficulty / Category | Apprentice / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Credentials Used | `carlos` / `<redacted-password>` |
| Bypassed Endpoint | `GET /login2` (2FA prompt) |
| Accessed Endpoint | `GET /my-account` (Cookie: `session=<redacted-session-cookie>`) |
| Tools Used | Browser (address bar navigation), Burp Suite Community Edition |
| Impact | Complete bypass of two-factor authentication and unauthorized access to `carlos`'s account |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Submit First-Factor Credentials (`1-login-step1.png`):** Logged in as `carlos` using the provided credentials (`carlos:<redacted-password>`).
- **Step 2 — Skip `/login2` Prompt (`2-login2-redirect.png`):** When redirected to `/login2` for the 2FA verification code, ignored the form entirely without entering a code.
- **Step 3 — Navigate Directly to `/my-account` (`3-my-account-bypass.png`):** Entered `/my-account` directly in the browser address bar, accessing `carlos`'s account page and solving the lab.

## 4. Mitigation & Recommendations

- **Bind Full Session Issuance to 2FA Completion:** Do not issue a fully privileged authenticated session cookie until both authentication factors have been verified server-side.
- **Enforce Server-Side MFA State Checks:** Track a server-side state flag (such as `mfa_verified=true`) or issue a restricted pre-auth token during the first factor, and require verified 2FA status on every protected endpoint.
- **Fail Closed on Incomplete Logins:** Redirect any pre-2FA session attempting to reach protected routes directly back to `/login2` or return `403 Forbidden`.
