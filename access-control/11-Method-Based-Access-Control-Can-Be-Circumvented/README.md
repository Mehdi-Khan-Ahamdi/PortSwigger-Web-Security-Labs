# Lab 11: Method-based Access Control Can Be Circumvented

## 1. Lab Summary

This lab demonstrates broken access control caused by inconsistent HTTP method enforcement on `https://<lab-id>.web-security-academy.net`. The `/admin-roles` endpoint enforces administrative authorization only on `POST` requests while accepting equivalent parameters via `GET` requests without verifying privileges, allowing a low-privileged user (`wiener`) to promote their own account to administrator.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (HTTP Method Mismatch) |
| Difficulty / Category | Practitioner / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Protected Request | `POST /admin-roles` (blocked for non-admin users) |
| Bypass Method | `GET /admin-roles?username=wiener&action=upgrade` (Cookie: `session=<redacted-session-cookie>`) |
| Tools Used | Burp Suite Community Edition (Proxy, Repeater), Browser |
| Impact | Vertical privilege escalation of `wiener` to administrator |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Capture Admin Role Request & Resolve Session Error (`1-post-401-unauthorized.png`):** Captured the `POST /admin-roles` request as `administrator`, sent it to Burp Suite Repeater, and switched the session cookie to `wiener`. Initial attempts returned `401 Unauthorized` due to using an expired or unauthenticated session cookie from an earlier browser tab.
- **Step 2 — Switch HTTP Method from `POST` to `GET` (`2-get-method-switch.png`):** Changed the request method from `POST` to `GET` and moved the parameters to the query string. Early tries returned `400 Bad Request` (`"Could not change user role"`) due to a typo in the username (`winer` instead of `wiener`) and omitting the `action` parameter when moving from the request body to the query string.
- **Step 3 — Submit Valid `GET` Request & Confirm Escalation (`3-lab-solved.png`):** Used a fresh `wiener` session cookie (`<redacted-session-cookie>`), corrected the spelling to `wiener`, and included both `username` and `action` query parameters separated by `&` on the request line, successfully upgrading `wiener` and solving the lab.

## 4. Mitigation & Recommendations

- **Enforce Authorization Across All HTTP Methods:** Apply role-based access control checks at the controller or middleware level regardless of whether a request arrives via `GET`, `POST`, `PUT`, or another verb.
- **Restrict State-Changing Actions to Appropriate Methods:** Reject state-changing operations on safe/idempotent methods like `GET` with `405 Method Not Allowed`.
- **Test Method Variations During QA:** Include automated security tests that verify privileged endpoints reject unauthorized requests across alternative HTTP verbs.
