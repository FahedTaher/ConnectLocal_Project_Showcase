# ConnectLocal_Project_Showcase

A Chrome extension + web app that finds you a referral while you're actually applying. As a user browses a company's job application page (Greenhouse, Lever, Workday, Ashby, SmartRecruiters, iCIMS, Indeed, Handshake), the extension detects the company and checks a shared database for someone who already works there and is willing to refer people in. If it finds a match, the user gets a badge + notification, can view that person's profile, request a referral, and — once accepted — chat with them, all without leaving the flow they were already in.

The project started as a browsable two-sided marketplace (job referrals on one side, local service providers on the other). It pivoted to the extension because a referral network is only useful at the exact moment someone is applying, not when they remember to go check a website. The old Services side has since been removed, and its slot is being rebuilt as a **Local Community** space: one chat room for members, with job listings from local businesses posted right into the conversation.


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
|  Testing & CI   |   Vitest + Supertest against a real Postgres, ESLint, GitHub Actions |


**How It Works**

1. **Detect** — a content script scans the current page for a company name using a 3-tier waterfall, tried in order and never faked: ATS URL pattern matching → JSON-LD `JobPosting` structured data → site-specific DOM selectors as a last resort for split-pane SPAs (Indeed, Handshake). A `MutationObserver` re-runs detection as the user clicks through jobs on the same page.
2. **Look up** — the background service worker (the only part of the extension that talks to the network or holds the Clerk session) sends the detected company to a rate-limited, authenticated lookup endpoint. The server normalizes the name (dropping legal suffixes like "Inc." or ", LLC" and punctuation), so "Stripe, Inc." on a job page still finds a referrer who wrote "Stripe". It returns lightweight matches — no contact info.
3. **Notify** — on a match, the toolbar badge shows a count and a deduped OS notification fires. The popup lists matches with a link into the web app.
4. **Connect** — clicking a match opens their real profile (fetched server-side, not trusted from the extension), where the user can submit a referral request with a resume link and a note. Once the referrer accepts, both sides get an in-app chat thread.


**What Was Built**

*Browser Extension (Manifest V3)*
- Background service worker owns all network I/O and the Clerk session; content scripts never call the API directly
- Company detection with three independent signal tiers and no fallback guessing — a wrong match is treated as worse than no match
- Per-tab request generation counter to discard stale, out-of-order lookup responses on fast-moving SPA job boards
- Toggleable in-page overlay panel (idempotent injection — clicking the toolbar icon again removes it) instead of a native popup, so it survives outside clicks
- Result caching (`chrome.storage.session`) with a 1-hour TTL and per-company notification dedupe

*Backend - REST API (Express + TypeScript)*
- Route modules: Referrals, Employees, Users, Extension Lookup, Community
- App and server entry split (`app.ts` / `index.ts`) so the full Express app can be loaded in tests
- Clerk JWT authentication middleware on all protected routes
- Referral accept/decline is a one-way state transition: a conditional update (`where: { id, status: 'PENDING' }`) means a request can only be answered once, even if accept and decline are clicked at the same moment
- Tiered rate limiting — general writes, a separate tier for the extension's page-browsing lookups, and a per-user (not per-IP) tier for chat polling so people sharing an office network don't lock each other out
- Proxy-aware rate limiting in production (`trust proxy`), so visitors behind a hosting provider's load balancer are counted individually instead of sharing one IP
- Input validation with length limits on all write endpoints; server-side `http(s)` scheme validation on every user-supplied URL
- Pagination on all list endpoints (default 20, max 50); chat history capped at the newest 200 messages per fetch
- Database indexes on the hot paths (chat by conversation + time, requests by seeker and by referrer + status)
- CORS locked to an explicit `CLIENT_URL` in production (server refuses to start if unset)

*Web App - React 19 + TypeScript*
- Referrer profile pages, a referral request flow, an incoming/outgoing request dashboard, and a polling-based in-app chat unlocked once a request is accepted
- A standalone recruitment flow (`/recruit`) that creates a real Clerk account and writes an `EmployeeProfile` directly, so every match the extension surfaces is a real, reachable person
- An **Account & privacy** page with type-to-confirm account deletion
- A plain-language **privacy policy** page written to match what the app and extension actually collect (required for the Chrome Web Store)
- Auth-gated contact info and client-side link sanitization, mirroring the server-side checks

*Local Community (in progress)*
- One chat room for signed-in members, with new messages appearing for everyone within a few seconds (polling with `?after=` cursors; `?before=` pages back through history)
- An **Open Job Listings** tab beside the chat. A listing is posted as a message, so it lives in the timeline; clicking it in the tab loads that part of the history if needed, scrolls to the post, and highlights it
- Listings can be closed by the poster or an admin, and drop off the tab automatically after 30 days
- Message deletion by the author or an admin, with a short-lived deletion log so other open chats remove the message without a refresh
- Mobile layout: full-screen chat with a slide-in listings panel
- Admin roles via Clerk user IDs. For now only admins can post listings; business verification comes next


**Database - PostgreSQL via Prisma**

- Models: `User`, `EmployeeProfile` (1:1 with User — "I work at X, can refer"), `ReferralRequest`, `Message` (in-app chat, scoped to an accepted `ReferralRequest`), `CommunityMessage`, `JobListing` (attached to a community message), `CommunityMessageDeletion`
- `RequestStatus` enum: `PENDING` / `ACCEPTED` / `DECLINED` / `COMPLETED`
- Cascade deletes on all user-owned records


**Testing & CI**

- Server tests run the real routes, Prisma, and Postgres end to end; only Clerk is stubbed. A guard refuses to run them against anything but a local database, so they can never touch production data
- A full-path test walks the whole product: a referrer signs up → the extension detects a job page and looks up the company → a seeker requests a referral → only the chosen referrer can accept → emails stay hidden until then → both sides chat while an outsider is blocked
- Focused suites for company-name matching, proxy-aware rate limiting, account deletion, referral state rules (including a same-moment accept/decline race), permissions, `javascript:` link blocking, and the community room
- Extension unit tests for company detection (they caught a bug where "ACME, LLC" kept a trailing comma)
- Fix-first discipline: each bug fix ships with a test that was confirmed to fail without the fix
- GitHub Actions runs every test against a Postgres service container, plus ESLint (`no-explicit-any` as an error), type-checks, and builds for the server, web app, and extension, on every push and pull request


**Security Measures Implemented**

- Helmet sets HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
- Server-side authorization checks ensure only a legitimate, verified referrer can accept a request — never the requester themselves — and only while it's still pending
- Contact info and chat access are gated behind server-side status checks, enforced off the database record and never trusted from the client — nothing is exposed to either party until a request is mutually accepted
- Tiered rate limiting across all endpoints, including a separate allowance for the extension's authenticated lookup traffic
- Server-side and client-side validation on every user-supplied link field, allow-listing only safe URL schemes before anything renders as a link
- Contact details stripped from public API responses for unauthenticated users
- Account deletion fully removes the Clerk auth record, not just the database row (GDPR/CCPA), and is safe to retry if the Clerk call fails partway
- Auth token cleared on sign-out, in both the web app and the extension
- JSON body size cap on all routes; all secrets in environment variables, never in code


**Architecture**
```
Browser Extension (Manifest V3)          Web App (React)
  background worker  ──┐                  Referrals · Community
  content script        │  Clerk JWT            │  Clerk JWT
  popup                 ▼                       ▼
              Express API (Node.js)
                        │
                        │ Prisma ORM
                        ▼
              PostgreSQL (Neon)

Auth: Clerk — one session, shared between the extension and the web app
```


**What's Next**

- Business verification: members submit their business details once, an admin approves them, and approved businesses can post job listings directly
- Local Spotlight: a section where approved local businesses share news, events, and new openings, reviewed before they go live
- Deployment and an unlisted Chrome Web Store beta
- Later, a mobile app for the community chat and local business pages
