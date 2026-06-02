# ConnectLocal_Project_Showcase
A two-sided web platform with two product tracks. The Career Referrals track where job seekers can browse employees willing to refer them at specific companies or submit a request for referral to a company not already listed. The Local Services track lets tradespeople and freelancers list their services and lets clients post requests for their specific service needs.


**Tech Stack**
| Layer           |      Technology |
| :--- | :---     |
|  Frontend       |      React 19, TypeScript, Vite, TailwindCSS     |
|  Routing        |      React Router v6                             |
|  Authentication |   Clerk (hosted auth, JWTs, social login)        |
|  Backend        |   Node.js, express (TypeScript)                  |
|  ORM            |   Prisma                                         |
|  Database       |   PostgreSQL (Neon - serverless hosted Postgres) |
|  Security       |   Helmet, express-rate-limit, CORS policy        |


**What Was Built?**

**Backend - REST API (Express + TypeScript)**

- 4 route modules: Routes, Employees, Services, Users
- Full CRUD for all data types
- Clerk JWT authentication middleware on all protected routes
- Tiered rate limiting across all endpoints
- Input validation with length limits on all write endpoints
- Numeric validation on all pay/rate fields
- Pagination on all public list endpoints (default 20, max 50)
- CORS locked to explicit CLIENT_URL in production (crashes on startup if unset)

**Database - PostgreSQL via Prisma**

- 4 models: User, EmployeeProfile, ReferralRequest, ServiceProviderProfile, ServiceListing
- 2 enums: RequestStatus (PENDING / ACCEPTED / DECLINED / COMPLETED), ListingStatus (Open / FILLED / CLOSED)
- Cascade deletes on all user-owned records
- Managed via Prisma migrations (db push)

**Frontend - React 19 + TypeScript**

- 12 pages across two themed sections (blue Jobs section, green Services section)
- 7 shared layout/component files (two navbars, two layouts, footer, protected route wrapper)
- Tabbed interface on the Services browse page with live count badges
- Full form validation client-side with server-side echo
- Auth-gated contact info - contact details only reder for signed-in users
- Client-side URL sanitization
- Shareable listing URLs with Copy Link and Send via SMS buttons


**Security Measures Implemented**

- Helmet sets all HTTP security headers (CSP, HSTS, X-Frame-Options, etc.)
- Tiered rate limiting across all endpoints — stricter limits on auth and write operations
- JSON body size cap on all routes
- Server-side URL validation on all user-supplied link fields
- Client-side URL sanitization before rendering any user-supplied links
- Self-referral blocked server-side
- Contact info access controls tied to request status — not exposed prematurely
- Contact details stripped from public API responses for unauthenticated users
- Account deletion fully removes auth records (GDPR/CCPA compliant)
- Auth token cleared on sign-out
- All secrets in environment variables, never in code
- Input length validation on all write endpoints
- Numeric validation on all pay and rate fields


**Architecture**
```
Browser (React)
    |
    | HTTPS + Clerk JWT
    v
Express API (Node.js)
    |
    | Prisma ORM
    v
PostgreSQL (Neon)

Auth: Clerk (hosted - handles signup, login, JWTs, session management)
```

**Pages Built (12 total)**

**Jobs Section**

- Landing page with feature highlights and CTA
- Browse referrers - searchable grid with cards
- Post a referral request - pre-fills from the browse page
- Dashboard - split view: outgoing requests, incoming requests (with Accept/Decline), accepted referrals with contact reveal
- Profile setup - list yourself as a referrer

**Services Section**

- Browse page - tabbed: Providers tab + Service Needs tab, Both searchable
- Provider detail page - full bio, rate, auth-gated contact, share buttons
- Set up provider profile - service, location, rate type (hourly or flat), bio
- Post a service listing - title, description, pay type, budget range or fixed price
- Service listing detail - shareable public page, auth-gated contact
- Services dashboard - manage your listings (view, close, delete)


**Development Process**

**Built across 9 sessions, each focused on a specific layer:**

1. Full project scaffold (schema, routes, pages)
2. Environment setup and first end-to-end run
3. Profile pages + GitHub setup
4. Full referral flow wired up + entire Services side built
5. Testing the full flow end-to-end
6. Security hardening pass (all server-side)
7. Provider detail pages + pricing toggle feature
8. Full UI/UX redesign (all 20 frontend files)
9. Second security audit — fixed 9 additional findings
