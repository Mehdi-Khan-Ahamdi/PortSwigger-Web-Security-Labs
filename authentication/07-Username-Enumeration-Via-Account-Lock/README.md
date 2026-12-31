# Lab 07: Username Enumeration via Account Lock

## 1. Lab Summary

This lab demonstrates username enumeration and credential brute-forcing via account-lockout behavior on the `POST /login` endpoint of `https://<lab-id>.web-security-academy.net`. Invalid usernames never lock out, whereas valid usernames lock after repeated failed login attempts and return a distinct account-lock message. In addition, submitting the valid password while an account is locked omits the error/lock message, producing a shorter `200 OK` response that leaks the correct password even during lockout.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (Account-Lock Username Enumeration & Lockout Response Discrepancy) |
| Difficulty / Category | Practitioner / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Target Endpoint | `POST /login` |
| Standard Intruder Limitation | `Cluster bomb` with `Null payloads` returned `400 Bad Request` (`Length: 141`); Community throttling hit `1.9 s` per request |
| Valid Username (Turbo Intruder) | `arkansas` (`Length: 3441`, `Words: 1875`, `Anomaly rank: 20,250`) vs baseline (`Length: 3389`, `Words: 1862`, `Anomaly rank: 87`) |
| Valid Credentials | `arkansas` / `<redacted-password>` (shorter `200 OK` response omitting lock warning) |
| Tools Used | Burp Suite Community Edition (Intruder Cluster bomb, Turbo Intruder extension with Python/Jython), Browser |
| Impact | Full account takeover of `arkansas` despite account lockout enforcement |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Diagnose Standard Intruder Limits (`1-intruder-cluster-bomb-400.png`):** Sent `POST /login` to Burp Intruder in **Cluster bomb** mode. Using `Null payloads` for `password` sent an empty value and triggered `400 Bad Request` (`Length: 141`) instead of `200 OK`. Switched `password` to a `Simple list` containing 5 repeated dummy entries (`test`), but Burp Community throttled the 500-request run (`Current payload throttle: 1.9 s`), making standard Intruder impractical (~30+ minutes).
- **Step 2 — Enumerate Valid Username with Turbo Intruder (`2-turbo-intruder-arkansas.png`):** Installed the free **Turbo Intruder** extension from the BApp Store and wrote a short Python (Jython) script queueing each candidate username 5 times (`username=%s&password=1212`). All 500 requests completed in seconds. Sorting by `Length` / `Anomaly rank` immediately isolated `arkansas` (`Length: 3441`, `Words: 1875`, `Anomaly rank: 20,250`) versus all other usernames (`Length: 3389`, `Words: 1862`, `Anomaly rank: 87`).
- **Step 3 — Brute-Force Password During Lockout (`3-turbo-intruder-password.png`):** Sent `username=arkansas&password=%s` through Turbo Intruder over the candidate passwords list. After seeing initial `Status: 0` dropped connections, reduced concurrency to `concurrentConnections=5` so every request completed cleanly. All responses returned `200 OK`, and sorting by `Anomaly rank` / shorter `Length` revealed `<redacted-password>` because the lock warning was omitted.
- **Step 4 — Log In After Lockout & Solve (`4-login-solved.png`):** Waited for the temporary lockout window to expire, logged in as `arkansas` with `<redacted-password>`, and solved the lab.

## 4. Mitigation & Recommendations

- **Maintain Uniform Failure & Lockout Messages:** Return the exact same generic error message, status code, and response length regardless of whether the username exists, is locked, or receives a correct password during lockout.
- **Avoid Leaking Password Validity While Locked:** Check account lockout state before verifying the password hash so a valid password never produces a distinguishable response during an active lockout.
- **Pair Rate Limiting with Adaptive Defenses:** Combine per-IP and per-account throttling with progressive backoff and CAPTCHAs instead of hard lockouts that both enable enumeration and create denial-of-service risks.
