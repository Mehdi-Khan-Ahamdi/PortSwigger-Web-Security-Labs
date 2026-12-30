# Unprotected Admin Functionality

## 1. Lab Summary

This lab demonstrates broken vertical access control caused by an unprotected administrative endpoint (`/administrator-panel`) exposed through the application's `robots.txt` file without server-side authentication or authorization checks.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Vertical Privilege Escalation) |
| Discovery Vector | `/robots.txt` |
| Exposed Endpoint | `/administrator-panel` |
| Tools Used | Browser DevTools, Burp Suite |
| Impact | Unauthorized administrative access and deletion of target user (`carlos`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Inspect `robots.txt` (`1-robots-txt.png`):** Requested `/robots.txt` and identified the disallowed path `/administrator-panel`.
- **Step 2 — Access Admin Panel & Delete User (`2-admin-panel-delete.png`):** Navigated directly to `/administrator-panel` without authentication and deleted the user `carlos`.

## 4. Mitigation & Recommendations

- **Enforce Server-Side Authorization:** Require authentication and verify administrative role claims on every sensitive endpoint before processing requests.
- **Do Not Rely on `robots.txt`:** Treat `robots.txt` as a public crawler directive, not an access control mechanism; remove sensitive paths from it.
- **Deny by Default:** Configure routes so all non-public endpoints reject unauthorized requests with `401 Unauthorized` or `403 Forbidden`.
