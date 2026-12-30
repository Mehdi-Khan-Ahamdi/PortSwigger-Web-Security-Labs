# Lab 09: Insecure Direct Object References

## 1. Lab Summary

This lab demonstrates broken access control via Insecure Direct Object References (IDOR) on static chat transcript files at `https://<lab-id>.web-security-academy.net`. The application stores live chat logs directly on the server filesystem under predictable sequential filenames (`/download-transcript/1.txt`, `/download-transcript/2.txt`, etc.) without authentication or ownership checks, allowing any visitor to download another user's transcript and extract sensitive information such as plaintext passwords.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Insecure Direct Object Reference / IDOR) |
| Difficulty / Category | Apprentice / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Observed Request | `GET /download-transcript/2.txt` |
| Tampered Request | `GET /download-transcript/1.txt` |
| Tools Used | Burp Suite Community Edition (Proxy, HTTP history, Repeater), Browser |
| Impact | Unauthorized access to `carlos`'s live chat transcript disclosing plaintext password (`<redacted-password>`) and account takeover |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Capture Live Chat Transcript Request (`1-live-chat-transcript.png`):** Opened Live Chat on the site, sent a test message, and clicked **View transcript** to download the chat log (`2.txt`).
- **Step 2 — Modify Transcript Filename in Repeater (`2-repeater-transcript-1.png`):** Located `GET /download-transcript/2.txt` in Burp Suite Proxy HTTP history, sent it to Repeater, changed `2.txt` to `1.txt`, and re-sent the request. The server returned another user's (`carlos`) chat transcript containing their plaintext password (`<redacted-password>`) shared with the support bot (`Hal Pline`).
- **Step 3 — Log In as `carlos` (`3-carlos-login.png`):** Used the disclosed password to log into `carlos`'s account and solve the lab.

## 4. Mitigation & Recommendations

- **Enforce Server-Side Authorization:** Require authentication and verify that the requesting user owns the requested transcript before serving any file download.
- **Avoid Direct Predictable File References:** Store transcripts outside the public web root and serve them through an authorized controller using unguessable random identifiers or session-scoped mappings.
- **Redact Sensitive Data in Logs:** Do not encourage or store plaintext passwords inside support chat transcripts; mask or purge credentials if submitted by users.
