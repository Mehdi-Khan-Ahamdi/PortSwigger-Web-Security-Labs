# Lab 07: User ID Controlled by Request Parameter with Data Leakage in Redirect

## 1. Lab Summary

This lab demonstrates broken access control combined with data leakage inside an HTTP redirect response on `https://<lab-id>.web-security-academy.net`. When requesting `GET /my-account?id=carlos`, the server issues an `HTTP/2 302 Found` redirect to `/login`, but fails to halt execution after setting the redirect header. As a result, it renders `carlos`'s account HTML—including the API key—directly inside the `302` response body (`Content-Length: 3759`), which can be read in Burp Suite Repeater without following the redirect.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Horizontal Privilege Escalation / IDOR with Data Leakage in 302 Redirect) |
| Difficulty / Category | Apprentice / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Tested Request | `GET /my-account?id=carlos HTTP/2` (Cookie: `session=<redacted-session-cookie>`) |
| Observed Response | `HTTP/2 302 Found`, `Location: /login`, `Content-Type: text/html; charset=utf-8`, `Content-Length: 3759` |
| Tools Used | Burp Suite Community Edition (Proxy, HTTP history, Repeater), Browser |
| Impact | Unauthorized disclosure of `carlos`'s API key (`<redacted-api-key>`) inside the `302` response body |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Capture & Tamper Request in Repeater (`1-repeater-302-redirect.png`):** Logged in as `wiener:peter`, located `GET /my-account?id=wiener` in Burp Suite HTTP history, and sent it to Repeater. Changed `id=wiener` to `id=carlos` and sent the request without clicking **Follow redirection**. The server returned `HTTP/2 302 Found` redirecting to `/login` with an unusually large `Content-Length: 3759` header.
- **Step 2 — Search Raw Redirect Response Body (`2-search-response-body.png`):** Searched the raw response body in Burp Repeater for `carlos` / `API` and extracted `carlos`'s API key (`<redacted-api-key>`), which was rendered into the HTML body despite the redirect.
- **Step 3 — Submit Solution (`3-submit-solution.png`):** Submitted `carlos`'s API key via the lab's **Submit solution** button to verify and complete the lab.

## 4. Mitigation & Recommendations

- **Terminate Execution Immediately on Redirect:** Always invoke an explicit `return` or `exit` immediately after issuing a `302` redirect header so no protected handler logic or template rendering executes afterward.
- **Enforce Server-Side Authorization Before Data Access:** Verify that the authenticated user's session matches the requested resource owner before querying or rendering sensitive account fields.
- **Keep Redirect Bodies Minimal:** Return empty or minimal redirect payloads with no user-specific data or rendered application templates.
