# ConnectLocal_Project_Showcase

A Chrome extension + web app that finds you a referral while you're actually applying. As a user browses a company's job application page (Greenhouse, Lever, Workday, Ashby, SmartRecruiters, iCIMS, Indeed, Handshake), the extension detects the company and checks a shared database for someone who already works there and is willing to refer people in. If it finds a match, the user gets a badge + notification, can view that person's profile, request a referral, and — once accepted — chat with them, all without leaving the flow they were already in.

The project started as a browsable two-sided referral marketplace (a web app you'd visit and search); it pivoted to the extension because a referral network is only useful at the exact moment someone is applying, not when they remember to go check a website.


**Tech Stack**
| Layer           |      Technology |
| :--- | :---     |
|  Browser Extension |   Manifest V3 (background service worker, content script, popup), built with esbuild |
|  Frontend       |      React 19, TypeScript, Vite, TailwindCSS     |
|  Routing        |      React Router v6                             |
|  Authentication |   Clerk (hosted auth, JWTs) — session shared between the extension and the web app via Clerk's sync-host flow |
|  Backend        |   Node.js, Express (TypeScript)                  |
|  ORM            |   Prisma                                         |
|  Database       |   PostgreSQL (Neon - serverless hosted Postgres) |
|  Security       |   Helmet, express-rate-limit, CORS policy        |


**How It Works**

1. **Detect** — a content script scans the current page for a company name using a 3-tier waterfall, tried in order and never faked: ATS URL pattern matching → JSON-LD `JobPosting` structured data → site-specific DOM selectors as a last resort for split-pane SPAs (Indeed, Handshake). A `MutationObserver` re-runs detection as the user clicks through jobs on the same page.
2. **Look up** — the background service worker (the only part of the extension that talks to the network or holds the Clerk session) sends the detected company to a rate-limited, authenticated lookup endpoint, which searches the referrer database and returns lightweight matches — no contact info.
3. **Notify** — on a match, the toolbar badge shows a count and a deduped OS notification fires. The popup lists matches with a link into the web app.
4. **Connect** — clicking a match opens their real profile (fetched server-side, not trusted from the extension), where the user can submit a referral request. Once the referrer accepts, both sides get an in-app chat thread.


**What Was Built**

*Browser Extension (Manifest V3)*
- Background service worker owns all network I/O and the Clerk session; content scripts never call the API directly
- Company detection with three independent signal tiers and no fallback guessing — a wrong match is treated as worse than no match
- Per-tab request generation counter to discard stale, out-of-order lookup responses on fast-moving SPA job boards
- Toggleable in-page overlay panel (idempotent injection — clicking the toolbar icon again removes it) instead of a native popup, so it survives outside clicks
- Result caching (`chrome.storage.session`) with a 1-hour TTL and per-company notification dedupe

*Backend - REST API (Express + TypeScript)*
- Route modules: Referrals, Employees, Users, Extension Lookup, Share (server-rendered Open Graph previews for shared profile/listing links)
- Clerk JWT authentication middleware on all protected routes
- Tiered rate limiting — general writes, a higher allowance tuned for active chat, and a separate tier for the extension's page-browsing lookup traffic
- Input validation with length limits on all write endpoints; server-side `http(s)` scheme validation on every user-supplied URL
- Pagination on all public list endpoints (default 20, max 50)
- CORS locked to an explicit `CLIENT_URL` in production (server refuses to start if unset)

*Web App - React 19 + TypeScript*
- Referrer profile pages, a referral request flow, an incoming/outgoing request dashboard, and a polling-based in-app chat unlocked once a request is accepted
- A standalone recruitment flow (`/recruit`) that creates a real Clerk account and writes an `EmployeeProfile` directly, so every match the extension surfaces is a real, reachable person
- Auth-gated contact info and client-side link sanitization, mirroring the server-side checks


**Database - PostgreSQL via Prisma**

- Models: `User`, `EmployeeProfile` (1:1 with User — "I work at X, can refer"), `ReferralRequest`, `Message` (in-app chat, scoped to an accepted `ReferralRequest`)
- `RequestStatus` enum: `PENDING` / `ACCEPTED` / `DECLINED` / `COMPLETED`
- Cascade deletes on all user-owned records


**Security Measures Implemented**

- Helmet sets HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
- Server-side authorization checks ensure only a legitimate, verified referrer can accept a request — never the requester themselves
- Contact info and chat access are gated behind server-side status checks, enforced off the database record and never trusted from the client — nothing is exposed to either party until a request is mutually accepted
- Tiered rate limiting across all endpoints, including a separate allowance for the extension's authenticated lookup traffic
- Server-side and client-side validation on every user-supplied link field, allow-listing only safe URL schemes before anything renders as a link
- Contact details stripped from public API responses for unauthenticated users
- Account deletion fully removes the Clerk auth record, not just the database row (GDPR/CCPA)
- Auth token cleared on sign-out, in both the web app and the extension
- JSON body size cap on all routes; all secrets in environment variables, never in code


**Architecture**
```
Browser Extension (Manifest V3)          Web App (React)
  background worker  ──┐                       │
  content script        │  Clerk JWT            │  Clerk JWT
  popup                 ▼                       ▼
              Express API (Node.js)
                        │
                        │ Prisma ORM
                        ▼
              PostgreSQL (Neon)

Auth: Clerk — one session, shared between the extension and the web app
```
