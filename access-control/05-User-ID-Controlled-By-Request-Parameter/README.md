# User ID Controlled by Request Parameter

## 1. Lab Summary

This lab demonstrates horizontal privilege escalation (Insecure Direct Object Reference / IDOR) on the `GET /my-account?id=<username>` endpoint. The server trusts the client-supplied `id` query parameter without verifying that it matches the authenticated user's session, allowing any logged-in user to view another user's (`carlos`) account page and retrieve their API key.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Horizontal Privilege Escalation / IDOR) |
| Target Endpoint | `GET /my-account?id=wiener` |
| Tampered Parameter | `id=carlos` |
| Tools Used | Burp Suite Community Edition, Browser |
| Impact | Unauthorized disclosure of `carlos`'s API key (`<redacted-api-key>`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Inspect Account URL (`1-my-account-request.png`):** Logged in as `wiener:peter` and observed that the account page uses the predictable query parameter `?id=wiener`.
- **Step 2 — Tamper `id` Parameter (`2-idor-carlos-apikey.png`):** Changed the `id` parameter from `wiener` to `carlos`, loading `carlos`'s account page and exposing their API key (`<redacted-api-key>`).
- **Step 3 — Submit Solution (`3-submit-solution.png`):** Submitted `carlos`'s API key via the `Submit solution` dialog in the lab header to verify and complete the lab.

## 4. Mitigation & Recommendations

- **Derive Identity Server-Side:** Determine the current user's identity strictly from the authenticated server-side session rather than client-controlled query parameters such as `?id=`.
- **Enforce Ownership Checks:** Validate on every account endpoint that the requested resource belongs to the authenticated user before returning sensitive data.
- **Use Unpredictable Identifiers as Defense in Depth:** Prefer non-guessable identifiers (such as UUIDs) over predictable usernames, but never rely on them as a substitute for proper server-side authorization checks.
