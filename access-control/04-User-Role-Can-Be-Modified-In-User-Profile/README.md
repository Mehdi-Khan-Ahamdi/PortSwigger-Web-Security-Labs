# User Role Can Be Modified in User Profile

## 1. Lab Summary

This lab demonstrates a Mass Assignment (over-posting) vulnerability on the `POST /my-account/change-email` endpoint. The server exposes internal user attributes such as `roleid` in the JSON response and blindly applies client-supplied `roleid` values without server-side allow-listing, enabling vertical privilege escalation from a standard user to an administrator.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Mass Assignment / Over-posting) |
| Target Endpoint | `POST /my-account/change-email` |
| Leaked Field | `"roleid": 1` in `302 Found` JSON response |
| Modified Payload | `{"email": "l@s.s2", "roleid": 2}` |
| Tools Used | Burp Suite Community Edition (Proxy, HTTP history, Repeater), Firefox DevTools |
| Impact | Vertical privilege escalation to admin role (`roleid: 2`) and deletion of target user (`carlos`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Isolate Request in HTTP History (`1-http-history-discovery.png`):** Initially inspected a `101 Switching Protocols` WebSocket request (`labHeader.js`) in Firefox DevTools before switching to Burp Suite Community Edition `HTTP history` and isolating the actual `POST /my-account/change-email` request returning `302 Found` with a JSON body containing `"roleid": 1`.
- **Step 2 — Troubleshoot Malformed JSON in Repeater (`2-repeater-json-error.png`):** Sent the `POST /my-account/change-email` request to Burp Repeater and attempted to append `roleid`. The server returned `500 Internal Server Error` due to malformed JSON syntax introduced during manual editing.
- **Step 3 — Submit Valid JSON Payload (`3-repeater-roleid-update.png`):** Corrected the JSON request body to valid syntax (`{"email": "l@s.s2", "roleid": 2}`) and re-sent it via Repeater. The server accepted the request and confirmed `"roleid": 2` in the JSON response.
- **Step 4 — Access Admin Panel & Delete User (`4-admin-panel-access.png`):** Refreshed `/my-account` in the browser to reveal the Admin panel link, accessed the administrative controls, and deleted the user `carlos`.

## 4. Mitigation & Recommendations

- **Enforce Server-Side Allow-Listing:** Explicitly bind only permitted fields (such as `email`) when processing profile update requests; ignore or reject unexpected attributes like `roleid`.
- **Minimize Exposed Internal Fields:** Avoid returning sensitive or internal user properties (such as `roleid` or `apikey`) unnecessarily in mutation responses.
- **Validate Authorization Server-Side:** Enforce strict role-based access control checks on every privileged endpoint and action regardless of client-supplied parameters.
- **Handle Input Validation Errors Gracefully:** Return structured `400 Bad Request` responses instead of `500 Internal Server Error` when receiving malformed JSON payloads.
