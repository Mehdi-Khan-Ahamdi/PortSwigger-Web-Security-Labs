# Lab 05: Username Enumeration via Response Timing

## 1. Lab Summary

This lab chains two authentication flaws on `https://<lab-id>.web-security-academy.net`: IP-based rate-limit bypass via a spoofed `X-Forwarded-For` header, and username enumeration via observable password-hashing response time differences. Sending an intentionally long password string causes the server to spend noticeably more time hashing the input when a valid username exists (`ftp`), allowing enumeration via Burp Intruder's `Response received` timing column followed by a rate-limit-bypassed password brute-force attack.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (Response-Timing Username Enumeration & `X-Forwarded-For` Rate-Limit Bypass) |
| Difficulty / Category | Practitioner / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Target Endpoint | `POST /login` |
| Rate-Limit Bypass Header | `X-Forwarded-For: 1`–`100`, `101`–`106`, `201`–`300` (Pitchfork Payload set 1) |
| Timing Outliers (Run 1) | `ftp` (`594 ms`), `arkansas` (`523 ms`), `appserver` (`521 ms`), `ajax` (`517 ms`), `auto` (`512 ms`), `acid` (`511 ms`) vs baseline `<= 278 ms` (`200 OK`, length `3353`) |
| Confirmed Valid Username | `ftp` (re-tested with `X-Forwarded-For: 101`–`106` and longer password) |
| Valid Credentials | `ftp` / `<redacted-password>` (`HTTP 302 Found`) |
| Tools Used | Burp Suite Community Edition (Intruder Pitchfork, `Response received` column, Repeater), Browser |
| Impact | Full account takeover of `ftp` despite IP-based lockout protection |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Configure Pitchfork Timing Attack (`1-intruder-timing-outliers.png`):** Sent `POST /login` to Burp Intruder in **Pitchfork** mode with `X-Forwarded-For` (`Payload set 1`: Numbers `1`–`100`) and candidate usernames (`Payload set 2`). Initially misplaced the long `a` string in `username=` instead of `password=` and missed the `§...§` marker on `username`; fixed both so `password` carried a very long string of repeated `a` characters. Sorting by `Response received` exposed 6 high-latency outliers: `ftp` (`594 ms`, top), `arkansas` (`523 ms`), `appserver` (`521 ms`), `ajax` (`517 ms`), `auto` (`512 ms`), and `acid` (`511 ms`), while other entries dropped sharply to `278 ms` and below (all returning `200 OK`, length `3353`).
- **Step 2 — Verify True Outlier (`2-verify-ftp-timing.png`):** Re-tested only those 6 candidates with fresh `X-Forwarded-For` values (`101`–`106`) and an even longer password string to rule out network jitter, confirming `ftp` as the valid username.
- **Step 3 — Brute-Force Password with `X-Forwarded-For` (`3-intruder-password-pitchfork.png`):** Switched Pitchfork `Payload set 1` to Numbers `201`–`300` for `X-Forwarded-For` and `Payload set 2` to candidate passwords for `username=ftp`, filtering by `302 Found` to recover `<redacted-password>`.
- **Step 4 — Bypass Browser Lockout & Log In (`4-login-solved.png`):** Normal browser login initially triggered the 30-minute IP block message (`You have made too many incorrect login attempts. Please try again in 30 minute(s).`) because the browser did not include a spoofed `X-Forwarded-For` header. Resolved the lockout by supplying a fresh `X-Forwarded-For` header and logged in as `ftp` to solve the lab.

## 4. Mitigation & Recommendations

- **Do Not Trust Client-Supplied `X-Forwarded-For`:** Configure rate-limiting to use the verified remote socket IP or only accept forwarded headers appended by a trusted reverse proxy.
- **Eliminate Timing Side Channels:** Perform a dummy password hash comparison even when the supplied username does not exist so valid and invalid username lookups take comparable time.
- **Enforce Account-Level & Global Rate Limits:** Combine IP-based throttling with per-account lockouts, progressive backoff, and CAPTCHAs after repeated failures.
