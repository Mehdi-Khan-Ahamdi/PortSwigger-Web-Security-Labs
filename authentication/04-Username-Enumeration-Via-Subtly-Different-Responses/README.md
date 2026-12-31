# Lab 04: Username Enumeration via Subtly Different Responses

## 1. Lab Summary

This lab demonstrates username enumeration and credential brute-forcing on `https://<lab-id>.web-security-academy.net` where failed login responses all return `200 OK` with noisy response lengths. Because the application introduces a subtle wording difference in the error message for valid usernames versus unknown usernames, extracting the warning message directly with Burp Intruder's `Grep - Extract` feature reveals a valid account (`info`), enabling a subsequent password brute-force attack.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Authentication (Username Enumeration & Brute-Force) |
| Difficulty / Category | Practitioner / Authentication |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Target Endpoint | `POST /login` |
| Challenge Observed | All failed attempts returned `200 OK` with noisy, unreliable response lengths |
| Valid Username | `info` (identified by sorting `Grep - Extract` warning message column) |
| Valid Credentials | `info` / `<redacted-password>` (`HTTP 302 Found`) |
| Tools Used | Burp Suite Community Edition (Proxy HTTP history, Intruder Sniper, `Grep - Extract`), Browser |
| Impact | Full account takeover of `info` |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Enumerate Username with `Grep - Extract` (`1-intruder-grep-extract.png`):** Unlike Lab 01, all failed login responses returned `200 OK` and response lengths varied noisily across candidate usernames, making the `Length` column unreliable on its own. Configured Burp Intruder **Sniper** mode with `Grep - Extract` to pull the warning message (`Invalid username or password`) from every response into a dedicated column. Sorting that column exposed a subtle text difference for one valid username: `info`.
- **Step 2 — Brute-Force Password & Filter by Status Code (`2-intruder-password-302.png`):** Set `username=info`, switched the payload marker to `password`, ran Intruder Sniper over the candidate passwords wordlist (without needing `Grep - Extract`), and filtered by `Status code: 302 Found` to obtain `<redacted-password>`.
- **Step 3 — Log In & Solve Lab (`3-login-solved.png`):** Authenticated in the browser using `info` / `<redacted-password>` to confirm access and solve the lab.

## 4. Mitigation & Recommendations

- **Use Strictly Identical Error Messages:** Ensure every authentication failure path renders the exact same static string character-for-character—including punctuation and whitespace—for both invalid usernames and wrong passwords.
- **Standardize Status Codes & Response Structure:** Keep failure HTTP status codes, headers, and templates uniform so automated extraction cannot distinguish valid accounts.
- **Enforce Rate Limiting & Lockouts:** Limit repeated login attempts per IP and account, introducing progressive delays or CAPTCHAs after consecutive failures.
