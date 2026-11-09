# ConnectLocal_Project_Showcase

A Chrome extension + web app that finds you a referral while you're actually applying. As a user browses a company's job application page (Greenhouse, Lever, Workday, Ashby, SmartRecruiters, iCIMS, Indeed, Handshake), the extension detects the company and checks a shared database for someone who already works there and is willing to refer people in. If it finds a match, the user gets a badge + notification, can open that person's profile, request a referral, and — once accepted — chat with them, all without leaving the flow they were already in. There is deliberately no directory of referrers to browse: the extension is the only way to find one.

The project started as a browsable two-sided marketplace (job referrals on one side, local service providers on the other). It pivoted to the extension because a referral network is only useful at the exact moment someone is applying, not when they remember to go check a website. The old Services side has since been removed, and the web app is now one site with two parts: **Referrals** (an inbox for requests and chats) and a **Local Community** space (one chat room for members, with job listings from local businesses posted right into the conversation).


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
4. **Open the profile** — each match carries a **signed pass** from the server: an HMAC-signed token tied to the signed-in viewer and that one referrer, valid for 24 hours. Clicking the match opens the referrer's profile card in the web app, and the server only returns it with a valid pass. A copied or guessed link shows "open this from the extension" instead, so profiles can't be browsed, scraped, or shared around.
5. **Request and chat** — from the profile, the seeker sends a request (role, resume link, short note). The same pass is required to send it, and the referrer and company come from the pass, never from the client. The request lands in the referrer's **Referrals inbox**; once they accept, both sides chat right there.


**What Was Built**

*Browser Extension (Manifest V3)*
- Background service worker owns all network I/O and the Clerk session; content scripts never call the API directly
- Company detection with three independent signal tiers and no fallback guessing — a wrong match is treated as worse than no match
- Per-tab request generation counter to discard stale, out-of-order lookup responses on fast-moving SPA job boards
- Toggleable in-page overlay panel (idempotent injection — clicking the toolbar icon again removes it) instead of a native popup, so it survives outside clicks
- Result caching (`chrome.storage.session`) with a 1-hour TTL and per-company notification dedupe

*Backend - REST API (Express + TypeScript)*
- Route modules: Referrals, Employees, Users, Extension Lookup, Community
- Signed, per-viewer profile passes (`HMAC-SHA256`, 24-hour expiry, constant-time signature check) gate the referrer profile and request endpoints. There are no public list endpoints for referrers or requests
- App and server entry split (`app.ts` / `index.ts`) so the full Express app can be loaded in tests
- Clerk JWT authentication middleware on all protected routes
- Accept, decline, and cancel are each a single conditional write (`where: { id, status: 'PENDING' }`), so a request can only be answered once, even if accept and decline are clicked at the same moment. When the write matches nothing, the API says why: withdrawn (404), not yours (403), or already answered (409). A request can only be cancelled while pending, so an accepted chat can't be deleted out from under the referrer
- One pending request per seeker and referrer; the lookup never returns the viewer's own profile
- Tiered rate limiting — general writes, a separate tier for the extension's page-browsing lookups, and a per-user (not per-IP) tier for chat polling so people sharing an office network don't lock each other out
- Proxy-aware rate limiting in production (`trust proxy`), so visitors behind a hosting provider's load balancer are counted individually instead of sharing one IP
- Input validation with length and type checks on all write endpoints. User-supplied links go through one shared helper: a missing `https://` is added (so `linkedin.com/in/sam` works), then the result must be a real web address with a dotted host and no `user:password@` part, which rejects `javascript:`, `mailto:`, and junk like "n/a"
- Paged community history (`?before=` / `?after=` cursors); referral chat history capped at the newest 200 messages per fetch
- Database indexes on the hot paths (chat by conversation + time, requests by seeker and by referrer + status)
- CORS locked to an explicit `CLIENT_URL` in production, and the server refuses to start without it or without the pass-signing secret

*Web App - React 19 + TypeScript*
- One site: a single landing page for visitors (signed-in members go straight to the community), one top bar on every page, and a blue-to-green brand gradient running from Referrals to Community
- **Referrals inbox**: one page, laid out like a messaging app. Requests waiting for you (accept/decline), requests you sent, and chats, with the selected conversation beside the list (separate screens on phones). New requests and answers appear without a refresh
- **Referrer profile card**: banner, photo, "title at company", LinkedIn, and an About section. Referrers edit their card in place rather than filling in a form; seekers see the same card, with the request form behind an "Ask for a referral" button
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
- Focused suites for company-name matching, proxy-aware rate limiting, account deletion, referral state rules (including a same-moment accept/decline race), permissions, the profile pass (missing, expired, forged, or another viewer's pass are all rejected), link handling, and the community room. 53 server tests and 14 extension tests in total
- Extension unit tests for company detection (they caught a bug where "ACME, LLC" kept a trailing comma)
- Fix-first discipline: each bug fix ships with a test that was confirmed to fail without the fix
- Signed-in pages are browser-tested with Playwright against a stubbed auth provider and a mocked API, at desktop and phone widths
- GitHub Actions runs every test against a Postgres service container, plus ESLint (`no-explicit-any` as an error), type-checks, and builds for the server, web app, and extension, on every push and pull request


**Security Measures Implemented**

- Helmet sets HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
- Referrer profiles are not public: they open only with a signed pass the extension received for that viewer, and requests can only be sent to someone the viewer was actually shown
- Every request goes to one named referrer; only that referrer can accept or decline it, and only while it's still pending. Someone outside a request gets "not allowed" and can't learn its status
- Contact info and chat access are gated behind server-side status checks, enforced off the database record and never trusted from the client — nothing is exposed to either party until a request is mutually accepted
- Tiered rate limiting across all endpoints, including a separate allowance for the extension's authenticated lookup traffic
- Server-side and client-side validation on every user-supplied link field, allow-listing only safe URL schemes before anything renders as a link
- Account deletion fully removes the Clerk auth record, not just the database row (GDPR/CCPA), and is safe to retry if the Clerk call fails partway
- Auth token cleared on sign-out, in both the web app and the extension
- JSON body size cap on all routes; all secrets in environment variables, never in code


**Review Process**

- Two dedicated security passes early on: a hardening pass (security headers, rate limits, body size caps, auth on sensitive endpoints, verified email from the auth provider) and a full audit (self-referral block, stored-XSS link validation, email gating, complete account deletion, numeric validation)
- Since then, every major feature PR has gone through an automated code review before or right after merging: four reviews so far, with 37 findings fixed. Each fix that changed behavior came with a test that fails on the old code
- A separate performance, lint, and test-coverage pass on the backend and web app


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
- An on/off switch in the extension, so it can scan job pages automatically while switched on
- Later, a mobile app for the community chat and local business pages
