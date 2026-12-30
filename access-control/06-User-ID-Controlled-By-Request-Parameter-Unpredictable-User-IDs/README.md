# Lab 06: User ID Controlled by Request Parameter, with Unpredictable User IDs

## 1. Lab Summary

This lab demonstrates horizontal privilege escalation (Insecure Direct Object Reference / IDOR) on a `https://<lab-id>.web-security-academy.net` application that uses unpredictable GUID/UUID identifiers instead of usernames. Because the application leaks other users' GUIDs through public blog author links and fails to verify resource ownership server-side on `/my-account`, relying on GUID obscurity does not prevent unauthorized access to another user's (`carlos`) account page and API key.

## 2. Key Findings & Evidence

| Indicator | Observed Value |
| --- | --- |
| Vulnerability Class | Broken Access Control (Horizontal Privilege Escalation / IDOR) |
| Difficulty / Category | Apprentice / Access Control |
| Target Host Pattern | `https://<lab-id>.web-security-academy.net` |
| Discovery Vector | Public blog author link (`/blogs?userId=fcedebb1-2faa-4dc3-92a3-762b6ed0c964`) |
| Tampered Endpoint | `GET /my-account?id=fcedebb1-2faa-4dc3-92a3-762b6ed0c964` |
| Impact | Unauthorized disclosure of `carlos`'s account details and API key (`<redacted-api-key>`) |

## 3. Reproduction Steps & Screenshots

- **Step 1 — Discover Leaked GUID via Blog Author Link (`1-blog-author-link.png`):** Logged in as `wiener:peter`, browsed the blog posts, and noticed a post authored by `carlos`. Clicking `carlos`'s author name link navigated to `/blogs?userId=fcedebb1-2faa-4dc3-92a3-762b6ed0c964`, exposing `carlos`'s GUID directly in the URL. The exploit path turned out to be surprisingly straightforward once the author link was spotted.
- **Step 2 — Access Target Account via IDOR (`2-my-account-idor.png`):** Copied the leaked GUID (`fcedebb1-2faa-4dc3-92a3-762b6ed0c964`), returned to `/my-account`, and replaced the `id` query parameter with `carlos`'s GUID. The server returned `carlos`'s account page (`Your username is: carlos`, `Your API Key is: <redacted-api-key>`).
- **Step 3 — Submit Solution (`3-submit-solution.png`):** Submitted `carlos`'s API key via the lab's **Submit solution** button to solve the lab.

## 4. Mitigation & Recommendations

- **Enforce Server-Side Ownership Checks:** Always verify that the authenticated user's session owns the requested account ID before returning account data; never rely on GUID/UUID obscurity as an access control mechanism.
- **Derive User Context from Session:** Load the authenticated user's profile directly from the server-side session rather than trusting client-supplied `id` query parameters.
- **Avoid Exposing Internal Identifiers:** Where public profile links are needed, use separate public handles or scoped slugs rather than reusing the same identifier used by sensitive account endpoints.
