# Unprotected Admin Functionality with Unpredictable URL

## 1. Lab Summary

This lab demonstrates security through obscurity failure where an administrative panel uses a randomized URL path disclosed inside client-side JavaScript (`<script>` block in the HTML source), allowing unauthenticated access once the path is discovered.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Security Through Obscurity) |
| Discovery Vector | Client-side JavaScript in page source |
| Exposed Endpoint | `/admin-<random-string>` (replace with your lab path) |
| Tools Used | Browser DevTools (View Source), Burp Suite |
| Impact | Unauthorized administrative access and deletion of target user (`carlos`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Review Client-Side Source (`1-js-source-discovery.png`):** Inspected the homepage HTML/JavaScript source and located the inline script defining the `adminPanelTag` attribute containing the hidden admin URL.
- **Step 2 — Access Admin Panel & Delete User (`2-admin-panel-delete.png`):** Navigated directly to the discovered `/admin-<random-string>` URL and deleted the user `carlos`.

## 4. Mitigation & Recommendations

- **Enforce Role-Based Access Control (RBAC):** Never treat unpredictable URLs as a substitute for server-side session and role validation.
- **Remove Privileged References from Public Bundles:** Ensure client-side scripts served to unauthenticated users do not disclose internal route structures or admin paths.
- **Audit and Alert on Admin Access:** Log all requests to administrative endpoints and trigger alerts on unexpected or unauthenticated access patterns.
