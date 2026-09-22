# Blanche Bridal — Frontend

The customer-facing and admin web app for **Blanche Bridal**, a Smart Bridal
Assistance system for a Sri Lankan bridal boutique. It handles the product
catalog, custom dress orders (7-stage production pipeline), dress rentals
(fitting + handover, two-payment model), appointment booking, payments via
PayHere, PDF receipts, and role-based access for Admin / Employee / Customer.

This is the frontend half of the system. The backend (Spring Boot,
PostgreSQL) lives in a sibling repo,
[`blanche-bridal-backend`](https://github.com/deelaka-ransilu/blanche-bridal-backend).

## Tech stack

- **Framework:** Next.js 16 (App Router), TypeScript
- **Styling:** Tailwind CSS, shadcn/ui
- **Auth:** NextAuth.js (Credentials + Google OAuth), wrapping a Spring Boot
  JWT access/refresh token pair
- **Data fetching:** Server Actions (`lib/actions/*.ts`) calling authenticated
  helpers in `lib/api/*.ts`

## Prerequisites

- Node.js 20+ with npm
- Git
- The backend running (see below) — this app has no functionality without it

## 1. Clone

```bash
git clone https://github.com/deelaka-ransilu/blanche-bridal-frontend.git
cd blanche-bridal-frontend
```

Also clone and set up the backend if you haven't:
[`blanche-bridal-backend`](https://github.com/deelaka-ransilu/blanche-bridal-backend)
(its README covers the database, Flyway migrations, and third-party keys
shared between both apps).

## 2. Third-party accounts needed first

The frontend only needs the OAuth side of what the backend uses — get these
from the **same** Google Cloud OAuth 2.0 Client you set up for the backend:

| Service | What you need |
|---|---|
| Google Cloud Console | The same OAuth 2.0 Client ID and Client Secret used by the backend, for Google Sign-In on the login page |

(Cloudinary, PayHere, and the Google Calendar service account are
backend-only — see the backend README.)

## 3. Install dependencies

```bash
npm install
```

## 4. Configure environment variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<a long random string>
GOOGLE_CLIENT_ID=<same OAuth client id as the backend>
GOOGLE_CLIENT_SECRET=<same OAuth client secret as the backend>
```

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | Base URL of the running backend |
| `NEXTAUTH_URL` | This app's own URL |
| `NEXTAUTH_SECRET` | Signs NextAuth's session JWT — generate your own |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | From Step 2, used for Google Sign-In |

## 5. Run

Make sure the backend is running first (default `http://localhost:8080`),
then:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Verifying it's working

1. The landing page loads with product/gallery content (empty until an
   Admin adds data via the backend).
2. Register a new customer account, or log in with a seeded one.
3. Admin features require an Admin-role account to already exist in the
   database (see backend README).

## Project structure

```
src/
├── app/            Routes — folder path = URL path.
│   ├── admin/      Admin dashboard (protected, role: ADMIN)
│   ├── employee/   Employee views (protected, role: EMPLOYEE)
│   ├── my/         Customer account area (protected, any logged-in customer)
│   └── api/        Route Handlers (NextAuth catch-all, login proxy)
├── components/     React components, organized by feature area
├── lib/
│   ├── actions/    Server Actions ("use server") — what forms call
│   ├── api/        Lower-level HTTP helpers (client.ts, server.ts, auth.ts…)
│   ├── auth.ts     NextAuth config
│   └── auth-guard.ts   Server-side role guard for protected layouts
├── types/          TypeScript types mirroring backend DTOs
└── proxy.ts         Runs before every /admin, /employee, /my request —
                     proactively refreshes a stale access token
```

## Auth architecture (read this before touching login/session code)

There are **two token systems layered on top of each other**:

1. **The backend's tokens** — a short-lived JWT access token (15 min) and a
   long-lived, rotating refresh token stored as an httpOnly cookie.
2. **NextAuth's own session** — a separate JWT, stored in its own cookie,
   which wraps the backend's access token as a field (`backendToken`) inside
   it. NextAuth is what gives us `getServerSession()` / `useSession()` and a
   uniform login shape across Credentials and Google OAuth — the actual API
   calls still use the backend token underneath.

**Login (`/login`) flow:**
`login/page.tsx` → `lib/api/auth.ts`'s `login()` → `/api/proxy-auth/login`
(a Next.js Route Handler, same-origin) → backend `/api/auth/login`. The proxy
route exists so the backend's `Set-Cookie: refreshToken=...` lands on *this
app's* domain, avoiding cross-origin cookie issues. The returned access token
is then handed to NextAuth via `signIn("credentials", …)`, which builds
NextAuth's own session JWT around it.

**Google OAuth** skips the proxy — NextAuth's `signIn` callback calls the
backend's `/api/auth/google` directly and forwards the `Set-Cookie` itself,
since that callback already runs in a writable server context.

**Token refresh** is split across two places, because Next.js only allows
cookie writes from Middleware, Server Actions, or Route Handlers — never
during a plain Server Component render:

- `proxy.ts` — runs before every protected route, checks if the access
  token is near expiry, and if so refreshes it against the backend and
  rewrites both the refresh-token cookie and the NextAuth session cookie.
  This is the primary refresh path.
- `lib/auth.ts`'s `jwt()` callback — a fallback for edge cases where a Server
  Component finds an expired token anyway. Cookie writes here may silently
  no-op (expected), since middleware is trusted to fix it on the next
  request. Concurrent refresh attempts for the same token are de-duplicated
  in-memory, since the backend's refresh token is single-use and rotates on
  every call.

**Making authenticated requests server-side:** use
`apiRequestWithRefresh` / `fetchWithRefresh` from `lib/api/server.ts` inside
Server Actions or Route Handlers only — they attach
`Authorization: Bearer <backendToken>` and retry once via refresh on a
401/403.

## Troubleshooting

- **Blank data everywhere / network errors** — the backend isn't running;
  start it first (see backend README).
- **Google Sign-In fails** — confirm `GOOGLE_CLIENT_ID`/`SECRET` here match
  exactly what the backend has configured.
- **Logged out unexpectedly** — check the backend's refresh token cookie
  hasn't expired or been rotated out of sync; see the Auth architecture
  section above.

## Deploy

Deployed on [Vercel](https://vercel.com). Set the same environment variables
from Step 4 in the Vercel project settings, updating `NEXTAUTH_URL` and
`NEXT_PUBLIC_API_URL` to production domains. See the
[Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying)
for details.