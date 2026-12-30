# Lab 13: Referer-based Access Control

## 1. Lab Summary

This lab demonstrates broken access control on `https://<lab-id>.web-security-academy.net` where the `/admin-roles` endpoint relies on the client-controlled HTTP `Referer` header (pointing to `/admin`) to authorize administrative role changes instead of validating the authenticated user's role server-side. Because any client can supply or retain an arbitrary `Referer` header, a low-privileged user (`wiener`) can escalate privileges to administrator.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Trusting Client-Controlled `Referer` Header) |
| Difficulty / Category | Practitioner / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Vulnerable Endpoint | `GET /admin-roles?username=wiener&action=upgrade` |
| Trusted Header | `Referer: https://<lab-id>.web-security-academy.net/admin` |
| Session Header | `Cookie: session=<redacted-session-cookie>` |
| Tools Used | Burp Suite Community Edition (Proxy, HTTP history, Repeater), Browser |
| Impact | Vertical privilege escalation of `wiener` to administrator |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Capture Admin Role-Upgrade Request (`1-admin-referer-request.png`):** Captured the administrative role-upgrade request in Burp Suite Proxy HTTP history, noting that it already contained the `Referer` header pointing to `/admin`, and sent it to Repeater.
- **Step 2 — Replay with `wiener`'s Session (`2-repeater-wiener-session.png`):** Replaced the admin session cookie with `wiener`'s valid session cookie (`<redacted-session-cookie>`) and set the target username to `wiener` while keeping the `/admin` `Referer` header intact.
- **Step 3 — Confirm Lab Solved (`3-lab-solved.png`):** Sent the modified request in Repeater to promote `wiener` and solve the lab. Having recognized the authorization pattern from previous labs, the exploit took under 30 seconds.

## 4. Mitigation & Recommendations

- **Never Use `Referer` for Authorization:** Treat `Referer` and other HTTP request headers as untrusted client-supplied data that can be spoofed or modified arbitrarily.
- **Enforce Server-Side Role Checks:** Validate every privileged action against the authenticated user's authoritative role stored in the server-side session or database.
- **Audit Privileged Endpoints Consistently:** Review all administrative endpoints to ensure authorization checks are applied uniformly across all parameters and headers.
