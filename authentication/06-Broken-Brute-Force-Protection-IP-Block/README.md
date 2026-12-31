# Lab 06: Broken Brute-Force Protection, IP Block

## 1. Lab Summary

This lab demonstrates broken IP-based brute-force protection on the `POST /login` endpoint of `https://<lab-id>.web-security-academy.net`. The server blocks an IP address after 3 consecutive failed login attempts, but resets the failure counter to `0` whenever any successful login originates from that IP—regardless of which account authenticated. By interleaving a valid login (`wiener:<redacted-password>`) before every 2 failed guesses against `carlos` using a single-threaded resource pool, an attacker can brute-force `carlos`'s password indefinitely without triggering the IP block.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (Brute-Force Counter Reset Logic Flaw) |
| Difficulty / Category | Practitioner / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Target Endpoint | `POST /login` |
| Attack Configuration | Burp Intruder **Pitchfork** mode, Resource pool `Maximum concurrent requests = 1` |
| Request Pattern | Interleaved 1 valid `wiener:<redacted-password>` login before every 2 `carlos` guesses (150 total requests per list) |
| Valid Credentials | `carlos` / `<redacted-password>` (`HTTP 302 Found`) |
| Tools Used | Burp Suite Community Edition (Proxy HTTP history, Intruder Pitchfork, Resource pool), Browser |
| Impact | Complete bypass of IP-based lockout protection and full account takeover of `carlos` |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Configure Pitchfork & Single-Threaded Resource Pool (`1-intruder-resource-pool.png`):** Sent `POST /login` to Burp Intruder in **Pitchfork** mode with payload positions on both `username` and `password`. Created a new resource pool with `Maximum concurrent requests = 1` so requests executed strictly in sequence without race conditions causing 3 consecutive `carlos` failures.
- **Step 2 — Interleave Valid Logins with Guesses (`2-intruder-pitchfork-results.png`):** Constructed paired payload lists interleaving one valid `wiener:<redacted-password>` login before every 2 `carlos` password guesses across the 100 candidate passwords (150 total requests per list).
- **Step 3 — Identify `carlos`'s Valid Login & Solve (`3-carlos-login-solved.png`):** Ignored the `302 Found` responses belonging to `wiener`, isolated the `302 Found` response for `carlos` with `<redacted-password>`, and logged into `carlos`'s account page to solve the lab.

## 4. Mitigation & Recommendations

- **Scope Failed-Login Counters per Account:** Track failed login attempts per target account (or per account-and-IP pair) rather than resetting a global IP counter on any unrelated account's successful login.
- **Apply Exponential Backoff & Lockouts:** Increase delay intervals progressively on repeated failures and enforce temporary lockouts or step-up CAPTCHA challenges after a threshold is reached.
- **Monitor Automated Login Patterns:** Alert on alternating valid/invalid login bursts originating from the same source IP or session.
