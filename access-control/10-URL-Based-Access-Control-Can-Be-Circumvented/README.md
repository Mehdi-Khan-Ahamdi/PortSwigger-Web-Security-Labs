# Lab 10: URL-based Access Control Can Be Circumvented

## 1. Lab Summary

This lab demonstrates broken access control caused by a front-end and back-end URL parsing mismatch on `https://<lab-id>.web-security-academy.net`. A front-end reverse proxy blocks direct requests to `/admin` based strictly on the request line path, while the back-end framework honors the client-supplied `X-Original-URL` header for routing the path (while still reading query string parameters from the request line). This discrepancy allows unauthenticated users to bypass the restriction, access the admin panel, and delete `carlos`.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Front-end / Back-end Path Mismatch via `X-Original-URL`) |
| Difficulty / Category | Practitioner / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Blocked Request | `GET /admin HTTP/2` (Cookie: `session=<redacted-session-cookie>`) |
| Bypass Request | `GET / HTTP/2` with header `X-Original-URL: /admin` (`200 OK`) |
| Action Request | `GET /?username=carlos HTTP/2` with header `X-Original-URL: /admin/delete` |
| Tools Used | Burp Suite Community Edition (Proxy, Repeater), Browser |
| Impact | Bypassed front-end `/admin` block, accessed Users admin panel, and deleted `carlos` |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Confirm Front-End Block (`1-direct-admin-blocked.png`):** Sent `GET /admin HTTP/2` in Burp Suite Repeater and observed that direct access to `/admin` was blocked by the front-end access control layer.
- **Step 2 — Bypass via `X-Original-URL` (`2-x-original-url-admin.png`):** Initially left `/admin` on the request line alongside `X-Original-URL: /admin`, which remained blocked. Changed line 1 back to `GET / HTTP/2` while keeping `X-Original-URL: /admin`, returning `HTTP/2 200 OK` with the Users admin panel HTML revealing `/admin/delete?username=wiener` and `/admin/delete?username=carlos`.
- **Step 3 — Split Path & Query String to Delete `carlos` (`3-delete-carlos-request.png`):** Placed the path in the header (`X-Original-URL: /admin/delete`) and kept the query string on the request line (`GET /?username=carlos HTTP/2`) to delete `carlos` and solve the lab.

## 4. Mitigation & Recommendations

- **Enforce Authorization at the Back-End:** Perform authentication and role-based access control checks inside the application back-end rather than relying solely on front-end reverse proxy URL rules.
- **Strip Untrusted Override Headers:** Configure the reverse proxy to drop or overwrite client-supplied URL override headers such as `X-Original-URL` and `X-Rewrite-URL` before forwarding requests.
- **Disable Header-Based Routing Overrides:** Turn off framework support for `X-Original-URL` unless strictly required behind a tightly controlled, trusted proxy.
