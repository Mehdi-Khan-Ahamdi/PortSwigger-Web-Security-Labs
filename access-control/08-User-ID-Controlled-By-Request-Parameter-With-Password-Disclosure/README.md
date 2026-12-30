# Lab 08: User ID Controlled by Request Parameter with Password Disclosure

## 1. Lab Summary

This lab demonstrates broken access control (IDOR) combined with sensitive credential disclosure on `https://<lab-id>.web-security-academy.net`. The `/my-account?id=<username>` endpoint fails to verify authorization against the authenticated session and pre-populates the user's plaintext password inside the password change form's HTML (`<input required type=password name=password value='<redacted-password>'/>`). Although `type=password` masks the characters visually in the browser UI, the plaintext value is directly readable in the raw HTTP response, enabling vertical privilege escalation to `administrator`.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (IDOR with Password Disclosure and Vertical Privilege Escalation) |
| Difficulty / Category | Apprentice / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Vulnerable Endpoint | `GET /my-account?id=<username>` |
| Leaked HTML Element | `<input required type=password name=password value='<redacted-password>'/>` (CSRF: `<redacted-csrf-token>`) |
| Tools Used | Burp Suite Community Edition (Proxy, HTTP history, Repeater), Browser |
| Impact | Plaintext password disclosure for `carlos` and `administrator`, admin takeover, and deletion of target user (`carlos`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Test `id=carlos` in Repeater (`1-repeater-carlos-password.png`):** Logged in as `wiener:peter` and sent `GET /my-account?id=wiener` to Burp Suite Repeater. Changed `id` to `carlos` and noticed the password change form in the raw HTML response leaked `carlos`'s plaintext password inside the `value` attribute of the `type=password` input (`<redacted-password>`).
- **Step 2 — Retrieve `administrator` Password (`2-repeater-admin-password.png`):** Changed the `id` parameter to `administrator` and re-sent the request in Repeater, extracting the `administrator` account's plaintext password (`<redacted-password>`) from the raw HTML response.
- **Step 3 — Log In as `administrator` & Delete `carlos` (`3-admin-delete-carlos.png`):** Logged out of `wiener`, signed in as `administrator` using the disclosed password, opened the Admin panel, and deleted `carlos` to solve the lab.

## 4. Mitigation & Recommendations

- **Never Return Plaintext Passwords:** Store passwords solely using strong, salted, slow adaptive hashes (such as Argon2id or bcrypt) and never pre-fill password inputs in HTML responses.
- **Enforce Server-Side Authorization:** Derive the authenticated user identity strictly from the server-side session rather than trusting client-supplied `id` query parameters.
- **Verify Current Password Server-Side:** Require users to re-enter their current password for password changes and validate it against the stored hash on the backend instead of embedding it in client forms.
