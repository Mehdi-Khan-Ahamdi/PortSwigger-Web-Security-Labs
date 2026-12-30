# User Role Controlled by Request Parameter

## 1. Lab Summary

This lab demonstrates broken access control where the application determines administrative privileges using a client-modifiable cookie (`Admin=false`), enabling vertical privilege escalation by changing the parameter value to `true`.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Parameter Tampering) |
| Target Parameter | Cookie: `Admin=false` |
| Modified Value | Cookie: `Admin=true` |
| Target Endpoint | `/admin` |
| Tools Used | Burp Suite (Proxy / Repeater), Browser DevTools |
| Impact | Unauthorized administrative access and deletion of target user (`carlos`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Inspect Session Cookies (`1-cookie-inspection.png`):** Logged in with the provided low-privilege credentials (`wiener:peter`) and observed the `Admin=false` cookie sent with subsequent requests.
- **Step 2 — Tamper Cookie & Access `/admin` (`2-admin-panel-access.png`):** Modified the cookie to `Admin=true`, navigated to `/admin`, and deleted the user `carlos`.

## 4. Mitigation & Recommendations

- **Store Authorization State Server-Side:** Maintain user roles inside server-side sessions or signed, server-verified tokens rather than raw client-editable cookies.
- **Treat Client Inputs as Untrusted:** Never rely on cookies, hidden form fields, or query parameters sent by the browser to authorize privileged actions.
- **Apply Least Privilege:** Validate every administrative action against the authenticated user's authoritative role record on the backend.
