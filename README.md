# PortSwigger Web Security Labs — Access Control

Structured lab write-ups, HTTP request/response observations, and remediation notes from PortSwigger Web Security Academy.

### Scope & Methodology

Each lab directory documents the vulnerability summary, key indicators observed through Burp Suite and browser developer tools, step-by-step verification evidence, and defensive mitigation recommendations.

### Solved Labs

### Access Control (13/13)

| ID | Lab Title | Category | Write-up |
| --- | --- | --- | --- |
| 01 | Unprotected admin functionality | Access Control | [01-Unprotected-Admin-Functionality](access-control/01-Unprotected-Admin-Functionality/README.md) |
| 02 | Unprotected admin functionality with unpredictable URL | Access Control | [02-Unprotected-Admin-Functionality-Unpredictable-URL](access-control/02-Unprotected-Admin-Functionality-Unpredictable-URL/README.md) |
| 03 | User role controlled by request parameter | Access Control | [03-User-Role-Controlled-By-Request-Parameter](access-control/03-User-Role-Controlled-By-Request-Parameter/README.md) |
| 04 | User role can be modified in user profile | Access Control | [04-User-Role-Can-Be-Modified-In-User-Profile](access-control/04-User-Role-Can-Be-Modified-In-User-Profile/README.md) |
| 05 | User ID controlled by request parameter | Access Control | [05-User-ID-Controlled-By-Request-Parameter](access-control/05-User-ID-Controlled-By-Request-Parameter/README.md) |
| 06 | User ID controlled by request parameter, with unpredictable user IDs | Access Control | [06-User-ID-Controlled-By-Request-Parameter-Unpredictable-User-IDs](access-control/06-User-ID-Controlled-By-Request-Parameter-Unpredictable-User-IDs/README.md) |
| 07 | User ID controlled by request parameter with data leakage in redirect | Access Control | [07-User-ID-Controlled-By-Request-Parameter-With-Data-Leakage-In-Redirect](access-control/07-User-ID-Controlled-By-Request-Parameter-With-Data-Leakage-In-Redirect/README.md) |
| 08 | User ID controlled by request parameter with password disclosure | Access Control | [08-User-ID-Controlled-By-Request-Parameter-With-Password-Disclosure](access-control/08-User-ID-Controlled-By-Request-Parameter-With-Password-Disclosure/README.md) |
| 09 | Insecure direct object references | Access Control | [09-Insecure-Direct-Object-References](access-control/09-Insecure-Direct-Object-References/README.md) |
| 10 | URL-based access control can be circumvented | Access Control | [10-URL-Based-Access-Control-Can-Be-Circumvented](access-control/10-URL-Based-Access-Control-Can-Be-Circumvented/README.md) |
| 11 | Method-based access control can be circumvented | Access Control | [11-Method-Based-Access-Control-Can-Be-Circumvented](access-control/11-Method-Based-Access-Control-Can-Be-Circumvented/README.md) |
| 12 | Multi-step process with no access control on one step | Access Control | [12-Multi-Step-Process-With-No-Access-Control-On-One-Step](access-control/12-Multi-Step-Process-With-No-Access-Control-On-One-Step/README.md) |
| 13 | Referer-based access control | Access Control | [13-Referer-Based-Access-Control](access-control/13-Referer-Based-Access-Control/README.md) |

### Authentication (6)

| ID | Lab Title | Category | Write-up |
| --- | --- | --- | --- |
| 01 | Username enumeration via different responses | Authentication | [01-Username-Enumeration-Via-Different-Responses](authentication/01-Username-Enumeration-Via-Different-Responses/README.md) |
| 02 | 2FA simple bypass | Authentication | [02-2FA-Simple-Bypass](authentication/02-2FA-Simple-Bypass/README.md) |
| 03 | Password reset broken logic | Authentication | [03-Password-Reset-Broken-Logic](authentication/03-Password-Reset-Broken-Logic/README.md) |
| 04 | Username enumeration via subtly different responses | Authentication | [04-Username-Enumeration-Via-Subtly-Different-Responses](authentication/04-Username-Enumeration-Via-Subtly-Different-Responses/README.md) |
| 05 | Username enumeration via response timing | Authentication | [05-Username-Enumeration-Via-Response-Timing](authentication/05-Username-Enumeration-Via-Response-Timing/README.md) |
| 06 | Broken brute-force protection, IP block | Authentication | [06-Broken-Brute-Force-Protection-IP-Block](authentication/06-Broken-Brute-Force-Protection-IP-Block/README.md) |

### Technical Stack

- **Web Proxy & Inspection:** Burp Suite (Proxy, Repeater), Browser DevTools
- **Target Focus:** Broken Access Control, Forced Browsing, Client-Side Parameter Manipulation
- **Reporting Format:** Summary, Evidence Table, Reproduction Steps, Remediation.

### Scope & Methodology

Each lab directory documents the vulnerability summary, key indicators observed through Burp Suite and browser developer tools, step-by-step verification evidence, and defensive mitigation recommendations.

### Solved Labs

### Access Control (13/13)

| ID | Lab Title | Category | Write-up |
| --- | --- | --- | --- |
| 01 | Unprotected admin functionality | Access Control | [01-Unprotected-Admin-Functionality](access-control/01-Unprotected-Admin-Functionality/README.md) |
| 02 | Unprotected admin functionality with unpredictable URL | Access Control | [02-Unprotected-Admin-Functionality-Unpredictable-URL](access-control/02-Unprotected-Admin-Functionality-Unpredictable-URL/README.md) |
| 03 | User role controlled by request parameter | Access Control | [03-User-Role-Controlled-By-Request-Parameter](access-control/03-User-Role-Controlled-By-Request-Parameter/README.md) |
| 04 | User role can be modified in user profile | Access Control | [04-User-Role-Can-Be-Modified-In-User-Profile](access-control/04-User-Role-Can-Be-Modified-In-User-Profile/README.md) |
| 05 | User ID controlled by request parameter | Access Control | [05-User-ID-Controlled-By-Request-Parameter](access-control/05-User-ID-Controlled-By-Request-Parameter/README.md) |
| 06 | User ID controlled by request parameter, with unpredictable user IDs | Access Control | [06-User-ID-Controlled-By-Request-Parameter-Unpredictable-User-IDs](access-control/06-User-ID-Controlled-By-Request-Parameter-Unpredictable-User-IDs/README.md) |
| 07 | User ID controlled by request parameter with data leakage in redirect | Access Control | [07-User-ID-Controlled-By-Request-Parameter-With-Data-Leakage-In-Redirect](access-control/07-User-ID-Controlled-By-Request-Parameter-With-Data-Leakage-In-Redirect/README.md) |
| 08 | User ID controlled by request parameter with password disclosure | Access Control | [08-User-ID-Controlled-By-Request-Parameter-With-Password-Disclosure](access-control/08-User-ID-Controlled-By-Request-Parameter-With-Password-Disclosure/README.md) |
| 09 | Insecure direct object references | Access Control | [09-Insecure-Direct-Object-References](access-control/09-Insecure-Direct-Object-References/README.md) |
| 10 | URL-based access control can be circumvented | Access Control | [10-URL-Based-Access-Control-Can-Be-Circumvented](access-control/10-URL-Based-Access-Control-Can-Be-Circumvented/README.md) |
| 11 | Method-based access control can be circumvented | Access Control | [11-Method-Based-Access-Control-Can-Be-Circumvented](access-control/11-Method-Based-Access-Control-Can-Be-Circumvented/README.md) |
| 12 | Multi-step process with no access control on one step | Access Control | [12-Multi-Step-Process-With-No-Access-Control-On-One-Step](access-control/12-Multi-Step-Process-With-No-Access-Control-On-One-Step/README.md) |
| 13 | Referer-based access control | Access Control | [13-Referer-Based-Access-Control](access-control/13-Referer-Based-Access-Control/README.md) |

### Authentication (5)

| ID | Lab Title | Category | Write-up |
| --- | --- | --- | --- |
| 01 | Username enumeration via different responses | Authentication | [01-Username-Enumeration-Via-Different-Responses](authentication/01-Username-Enumeration-Via-Different-Responses/README.md) |
| 02 | 2FA simple bypass | Authentication | [02-2FA-Simple-Bypass](authentication/02-2FA-Simple-Bypass/README.md) |
| 03 | Password reset broken logic | Authentication | [03-Password-Reset-Broken-Logic](authentication/03-Password-Reset-Broken-Logic/README.md) |
| 04 | Username enumeration via subtly different responses | Authentication | [04-Username-Enumeration-Via-Subtly-Different-Responses](authentication/04-Username-Enumeration-Via-Subtly-Different-Responses/README.md) |
| 05 | Username enumeration via response timing | Authentication | [05-Username-Enumeration-Via-Response-Timing](authentication/05-Username-Enumeration-Via-Response-Timing/README.md) |

### Technical Stack

- **Web Proxy & Inspection:** Burp Suite (Proxy, Repeater), Browser DevTools
- **Target Focus:** Broken Access Control, Forced Browsing, Client-Side Parameter Manipulation
- **Reporting Format:** Summary, Evidence Table, Reproduction Steps, Remediation
