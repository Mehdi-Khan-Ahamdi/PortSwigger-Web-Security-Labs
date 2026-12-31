# Lab 01: Username Enumeration via Different Responses

## 1. Lab Summary

This lab demonstrates username enumeration and credential brute-forcing on the `POST /login` endpoint of `https://<lab-id>.web-security-academy.net`. Because the application returns subtly different error messages for invalid usernames versus incorrect passwords—and responds with an HTTP `302 Found` redirect on valid authentication—an attacker can first enumerate a valid username and then brute-force its password using Burp Suite Intruder.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (Username Enumeration & Brute-Force) |
| Difficulty / Category | Apprentice / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Target Endpoint | `POST /login` (`username=test&password=test`) |
| Valid Username | `puppet` (response length `3354` vs `3352` for invalid usernames) |
| Password Response Shift | Failed password lengths varied (`3354` to `3441`); filtered by HTTP status code instead |
| Valid Credentials | `puppet` / `starwars` (`HTTP 302 Found`, response length `188`) |
| Tools Used | Burp Suite Community Edition (Proxy HTTP history, Intruder Sniper), Browser |
| Impact | Full account takeover of `puppet` |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Enumerate Valid Username (`1-intruder-username-enum.png`):** Captured `POST /login` with dummy credentials (`username=test&password=test`) in Burp Suite Proxy HTTP history and sent it to Intruder in **Sniper** mode. Marked the `username` parameter as the payload position and loaded the candidate usernames wordlist. One username stood out: `puppet` returned response length `3354` compared to `3352` for all other usernames. Verified manually in the browser that `puppet` produced a password error rather than an invalid username error.
- **Step 2 — Brute-Force Password & Inspect Status Codes (`2-intruder-password-bruteforce.png`):** Set `username=puppet`, cleared previous payload markers, marked the `password` parameter as the payload position, and loaded the candidate passwords wordlist in Sniper mode. During the attack, some failed password responses shifted length from `3354` to `3441`—demonstrating why relying solely on response length can be misleading. Sorting by HTTP status code showed all failed attempts returned `200 OK`, while a single payload stood out with `302 Found` and length `188`: `starwars`.
- **Step 3 — Log In & Solve Lab (`3-login-solved.png`):** Authenticated in the browser using `puppet` / `starwars` to confirm account takeover and solve the lab.

## 4. Mitigation & Recommendations

- **Return Generic Error Messages:** Respond with an identical message (such as `"Invalid username or password"`) for both unknown usernames and incorrect passwords to prevent user enumeration.
- **Standardize Response Timing & Length:** Keep HTTP status codes, headers, and response body lengths consistent across authentication failure paths.
- **Implement Brute-Force Defenses:** Apply rate limiting, progressive delays, CAPTCHAs, or account lockout policies after repeated failed login attempts.
