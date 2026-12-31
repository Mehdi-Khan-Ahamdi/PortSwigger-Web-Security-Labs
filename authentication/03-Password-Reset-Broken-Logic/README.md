# Lab 03: Password Reset Broken Logic

## 1. Lab Summary

This lab demonstrates broken password-reset logic on the `POST /forgot-password` endpoint of `https://<lab-id>.web-security-academy.net`. While the reset link carries a token issued for a specific account (`temp-forgot-password-token`), the final password-change submission trusts the client-supplied `username` parameter without verifying that it matches the account bound to the token. By requesting a reset for `wiener` and changing `username=wiener` to `username=carlos` in transit, an attacker can reset `carlos`'s password and take over the account.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (Password Reset Logic Flaw) |
| Difficulty / Category | Apprentice / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Target Endpoint | `POST /forgot-password` |
| Vulnerable Parameter | `username=wiener` modified to `username=carlos` |
| Reset Token Parameter | `temp-forgot-password-token=<redacted-reset-token>` |
| Tools Used | Burp Suite Community Edition (Proxy Intercept), Browser, Email Client |
| Impact | Arbitrary password reset and account takeover of `carlos` |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Request Reset Link for `wiener` (`1-reset-request-wiener.png`):** Initially requested a password reset for `carlos`, which sent the link to `carlos`'s inaccessible inbox. Requested the reset link for `wiener` instead so it arrived in the accessible email client.
- **Step 2 — Open Reset Link & Enable Intercept (`2-reset-form-intercept.png`):** Opened the reset link from the email client, entered a new password (`<redacted-password>`), and enabled Burp Proxy **Intercept is on** before submitting the form.
- **Step 3 — Isolate `POST /forgot-password` Submission (`3-isolate-post-request.png`):** With **Intercept is on**, browser traffic paused until queued requests were forwarded one by one. Forwarded each request sequentially while inspecting it to isolate the exact `POST /forgot-password` submission containing `temp-forgot-password-token=<redacted-reset-token>` and `username=wiener`.
- **Step 4 — Modify `username` & Forward (`4-modify-username-carlos.png`):** Changed `username=wiener` to `username=carlos` (keeping the valid token and new password intact) and forwarded the request.
- **Step 5 — Log In as `carlos` (`5-carlos-account-solved.png`):** Logged into `carlos`'s account using the newly set password (`<redacted-password>`) and accessed the account page to solve the lab.

## 4. Mitigation & Recommendations

- **Bind Reset Tokens Server-Side to the User:** Store each reset token server-side alongside the exact user ID or email it was generated for, and ignore any client-supplied `username` parameter during the password-change request.
- **Enforce Single-Use & Short Expiration:** Invalidate reset tokens immediately after use and apply a short TTL (time-to-live).
- **Avoid Sensitive Data in Request Logs:** Ensure reset tokens and passwords are never exposed in application logs, referer headers, or error messages.
