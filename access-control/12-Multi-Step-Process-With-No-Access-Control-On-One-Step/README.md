# Lab 12: Multi-step Process with No Access Control on One Step

## 1. Lab Summary

This lab demonstrates broken access control in a multi-step administrative workflow on `https://<lab-id>.web-security-academy.net`. The `/admin-roles` endpoint divides role changes into an initial request and a final confirmation step (`confirmed=true`). While authorization is enforced on the initial step, the confirmation step fails to verify that the caller holds administrative privileges, allowing a low-privileged user (`wiener`) to bypass the first step and promote their own account directly.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Missing Authorization on Multi-Step Confirmation) |
| Difficulty / Category | Practitioner / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Vulnerable Endpoint | `POST /admin-roles` (`action=upgrade&confirmed=true&username=wiener`) |
| Session Header | `Cookie: session=<redacted-session-cookie>` |
| Tools Used | Burp Suite Community Edition (Proxy, HTTP history, Repeater), Browser |
| Impact | Vertical privilege escalation of `wiener` to administrator by skipping step 1 |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Capture Confirmation Request as Admin (`1-admin-confirmation-step.png`):** Logged in as `administrator`, initiated a role upgrade in the Admin panel, and captured the final confirmation request (`POST /admin-roles` with `confirmed=true`) in Burp Suite HTTP history before sending it to Repeater.
- **Step 2 — Replay with `wiener`'s Session (`2-repeater-wiener-session.png`):** Replaced the admin session cookie with `wiener`'s session cookie (`<redacted-session-cookie>`) and set `username=wiener`. On the first run, `wiener` had already been promoted to `ADMIN` inside the same lab instance, so the request returned `302 Found` (`Location: /admin`) while the lab still displayed `Not solved`.
- **Step 3 — Reset Lab & Confirm Escalation (`3-lab-solved.png`):** Reset to a fresh lab instance and repeated the exact confirmation request using `wiener`'s non-admin session cookie, upgrading `wiener` cleanly and solving the lab.

## 4. Mitigation & Recommendations

- **Enforce Authorization on Every Step:** Validate user authentication and administrative role privileges independently on every step of a multi-step workflow—never assume that completing an earlier step guarantees authorization for subsequent steps.
- **Bind Workflow State Server-Side:** Store multi-step workflow progress and target parameters inside the authenticated server-side session rather than trusting client-supplied confirmation flags such as `confirmed=true`.
- **Test Direct Step Invocation:** Include security tests that invoke confirmation and finalization endpoints directly using low-privileged sessions.
