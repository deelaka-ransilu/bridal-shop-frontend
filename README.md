# Bridal Shop Management System — Frontend

> **New here?** Follow the [quick start guide](https://github.com/deelaka-ransilu/bridal-shop-backend/blob/main/docs/QUICKSTART.md) to run the backend, database and this frontend together.

The modern, responsive web application for **Blanche Bridal**, a Smart Bridal Assistance and Boutique Management System engineered for a luxury bridal boutique in Sri Lanka. It delivers a high-end customer storefront, a customer self-service bridal portal, a dedicated employee workstation for dressmakers, and an administrative ERP dashboard supporting ready-to-wear gown sales, bespoke dress production tracking (7-stage pipeline), bridal gown rentals with two-stage split payments, appointment booking synchronized with Google Calendar, and PayHere checkout integration.

This repository represents the frontend client. The backend REST service (Spring Boot 3, PostgreSQL, Flyway) is located in the sibling repository: [`bridal-shop-backend`](https://github.com/deelaka-ransilu/bridal-shop-backend).

---

## Table of Contents

- [Application Portals & Core Features](#application-portals--core-features)
- [Tech Stack & Libraries](#tech-stack--libraries)
- [Prerequisites](#prerequisites)
- [Third-Party Setup & Requirements](#third-party-setup--requirements)
- [Environment Configuration (`.env.local`)](#environment-configuration-envlocal)
- [Installation & Running Locally](#installation--running-locally)
- [Project Directory Structure](#project-directory-structure)
- [Authentication & Session Architecture](#authentication--session-architecture)
- [Walk-in Sales (In-Store POS) System](#walk-in-sales-in-store-pos-system)
- [Development Scripts & Commands](#development-scripts--commands)
- [Troubleshooting & FAQs](#troubleshooting--faqs)
- [Production Deployment](#production-deployment)

---

## Application Portals & Core Features

### 1. Public Boutique Storefront
- **Immersive Landing Page:** Interactive hero with rotating imagery, curated bridal collection carousels, custom design process breakdown, client testimonials, and interactive FAQ accordion.
- **Product Catalog:** Filterable and searchable ready-to-wear bridal gowns, evening wear, and accessories with detailed size selection, high-resolution Cloudinary image zoom galleries, and customer reviews.
- **Rental Showcase:** Dedicated rental collection browsing with integrated date-blocking calendar, daily rental pricing, and dress value deposit transparency.
- **Cart & Checkout:** Persistent slide-out cart drawer, district-based shipping calculation for Sri Lanka, boutique terms acceptance, and PayHere online payment modal integration.
- **Custom Design Inquiry:** Online submission form for bespoke bridal gowns with photo uploads and design specifications.
- **Public Appointment Booking:** Real-time scheduling for bridal consultations and dress fittings based on live boutique availability.
- **Boutique Photo Gallery:** Curated showcase of real brides and editorial photoshoots.
- **Contact & Inquiries:** Instant inquiry form with validation.

### 2. Customer Self-Service Portal (`/my`)
- **Customer Dashboard (`/my/dashboard`):** Overview of active purchases, upcoming gown rental dates, fitting appointments, and custom gown production status.
- **Orders & Tracking (`/my/orders`, `/my/orders/[id]`):** Live order status timeline, order item details, bank slip upload for bank transfer orders, and downloadable official iText 7 PDF receipts.
- **Rental Booking Center (`/my/rentals`, `/my/rentals/[id]`):** Tracking rental status, scheduled fitting dates, pickup/handover confirmations, and return date reminders.
- **Bespoke Design Requests (`/my/custom-design`):** Track custom design requests, review itemized quotations issued by boutique admins, accept or decline quotes, and initiate advance payments.
- **Appointment Manager (`/my/appointments`):** View scheduled appointments, book new consultations/fittings, and reschedule or cancel existing bookings.
- **Body Measurements Profile (`/my/measurements`):** Secure storage of personal bridal measurements (bust, waist, hips, hollow to hem, shoulder to shoulder, height, etc.) used for custom tailoring.
- **Customer Inquiries (`/my/inquiries`):** History of customer inquiries and official staff replies.
- **Account Settings (`/my/settings`):** Contact information and password management.

### 3. Boutique Employee Workspace (`/employee`)
- **Production Task Queue (`/employee/orders`):** Dedicated view of bespoke custom gown orders assigned to the logged-in dressmaker/artisan.
- **Milestone Submissions (`/employee/orders/[id]`):** Review dress specifications, access bride body measurements, submit completion proposals for specific stages (e.g. *Fabric Sourcing*, *Pattern Making*, *Embroidery & Beading*), and upload photographic proof for admin approval.

### 4. Admin Management ERP Portal (`/admin`)
- **Executive Analytics Dashboard (`/admin/dashboard`):** Real-time KPI statistics (gross revenue, order volume, active rentals, pending approvals) and visual revenue trend charts powered by Recharts.
- **Order Management (`/admin/orders`):** Comprehensive order pipeline tracking, manual cash payment confirmation, bank transfer slip verification, fulfillment progression, and cancellation/refund handling.
- **Production Approval Board:** Centralized review gate to evaluate employee milestone submissions, inspect proof images, and approve or reject stage advancement with feedback notes.
- **In-Store Walk-in Sales (POS) Panel:** Comprehensive in-store sale wizard enabling staff to rapidly register walk-in customers, record measurements, configure purchase or rental orders, book fitting dates, and record cash/card payments.
- **Product & Inventory Management (`/admin/products`):** Full CRUD for dresses, stock inventory adjustments, category classification (`PURCHASE`, `RENTAL`, `BOTH`), Cloudinary multi-image uploads, soft-deletion, and restoration.
- **Rental Operations (`/admin/rentals`):** Rental schedule monitor, fitting appointment management, dress condition inspection, gown handover recording, and return processing with security deposit reconciliation.
- **Bookings & Inquiries Center (`/admin/bookings`):** Dual calendar and list views for customer appointments, incoming contact inquiries with reply tools, and moderation of customer reviews.
- **Payment & Refund Operations (`/admin/payments`):** PayHere transaction monitoring, manual payment recording, bank transfer approval, and refund payout tracking using customer-supplied bank details.
- **User & Staff Administration (`/admin/users`):** Manage customer profiles and measurement history; provision, activate, or deactivate boutique employee and admin accounts.
- **Financial Reports (`/admin/reports`):** In-depth visual reports for revenue streams, discount metrics, and refund expenditures.

---

## Tech Stack & Libraries

| Category | Technology | Version | Purpose |
|---|---|---|---|
| **Core Framework** | Next.js (App Router) | 16.2.9 | React server-side rendering, routing, Server Actions |
| **UI Library** | React & React DOM | 19.2.4 | Modern React with Server Components |
| **Language** | TypeScript | 5.x | Strict type safety across components and APIs |
| **Styling** | Tailwind CSS + @tailwindcss/postcss | 4.x | Utility-first responsive design |
| **Component Primitives** | shadcn/ui & Radix UI | 4.12 / 1.6 | Accessible UI components (Dialog, Select, Dropdown, Tabs) |
| **Icons** | Lucide React | 1.25.0 | Clean, consistent UI iconography |
| **Animations & FX** | GSAP & Lenis & SplitType | 3.15 / 1.3 | Boutique smooth scrolling and luxury animations |
| **Data Visualization** | Recharts | 3.9.2 | Interactive administrative revenue and sales charts |
| **Authentication** | NextAuth.js | 4.24.13 | Client/server session handling & Google OAuth |
| **Theming** | next-themes | 0.4.6 | Theme provider supporting Light and Dark modes |

---

## Prerequisites

- **Node.js:** Version 20 LTS or higher. Verify with:
  ```bash
  node -v
  ```
- **Package Manager:** npm (included with Node.js) or pnpm.
- **Backend Service:** The [`bridal-shop-backend`](https://github.com/deelaka-ransilu/bridal-shop-backend) service running on `http://localhost:8080`.

---

## Third-Party Setup & Requirements

### 1. Google OAuth 2.0 Credentials
Google Sign-In on the frontend requires the **same** Google OAuth Client ID and Secret configured in the backend:
- Navigate to [Google Cloud Console](https://console.cloud.google.com/) > **APIs & Services** > **Credentials**.
- Under **Authorized JavaScript origins**, add:
  ```
  http://localhost:3000
  ```
- Under **Authorized redirect URIs**, add:
  ```
  http://localhost:3000/api/auth/callback/google
  ```

### 2. Cloudinary Unsigned Upload Preset
Product image uploads and custom gown reference uploads communicate directly from the browser to Cloudinary:
- Log in to your [Cloudinary Console](https://cloudinary.com).
- Go to **Settings** > **Upload** > **Upload presets**.
- Locate the default preset `ml_default` (or create a custom preset name).
- Ensure the **Signing Mode** is toggled to **Unsigned**.
- Configure this preset name in `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET`.

### 3. PayHere Sandbox Checkout
- Sign up for a [PayHere Sandbox Account](https://www.payhere.lk).
- Ensure `NEXT_PUBLIC_PAYHERE_SANDBOX=true` in your `.env.local` so the checkout modal connects to `https://sandbox.payhere.lk/pay/checkout`.

---

## Environment Configuration (`.env.local`)

A committed template file is included in the project root:
```
env.local.example
```

Create your local configuration by copying this file to `.env.local`:

```bash
# On Linux / macOS / Git Bash:
cp env.local.example .env.local

# On Windows PowerShell:
Copy-Item env.local.example .env.local
```

### Required Variables

Edit `.env.local` with your local settings:

```env
# Backend API Base URL
NEXT_PUBLIC_API_URL=http://localhost:8080

# NextAuth Configuration
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=generate-a-strong-random-32-byte-string-here

# Google OAuth (Must match backend Google credentials)
GOOGLE_CLIENT_ID=your-google-oauth-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret

# Cloudinary Client-Side Uploads
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=ml_default

# PayHere Gateway Environment
NEXT_PUBLIC_PAYHERE_SANDBOX=true
```

### Environment Variable Reference

| Variable | Description | Example / Default |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Base URL of the running Spring Boot backend API | `http://localhost:8080` |
| `NEXTAUTH_URL` | Canonical URL of this frontend application | `http://localhost:3000` |
| `NEXTAUTH_SECRET` | Secret key used to encrypt and sign NextAuth session JWTs | Random 32+ char string |
| `GOOGLE_CLIENT_ID` | Google OAuth 2.0 Web Client ID | `xxx.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | Google OAuth 2.0 Web Client Secret | `GOCSPX-xxx` |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | Cloudinary cloud identifier for media hosting | `your-cloud-name` |
| `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET` | Unsigned upload preset enabled in Cloudinary | `ml_default` |
| `NEXT_PUBLIC_PAYHERE_SANDBOX` | Toggle between PayHere Sandbox (`true`) and Live (`false`) | `true` |

---

## Installation & Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/deelaka-ransilu/bridal-shop-frontend.git
   cd bridal-shop-frontend
   ```

2. **Install project dependencies:**
   ```bash
   npm install
   ```

3. **Verify backend connectivity:**
   Ensure the Spring Boot backend is running on `http://localhost:8080`. Verify with:
   ```bash
   curl http://localhost:8080/actuator/health
   ```

4. **Launch the development server:**
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

---

## Project Directory Structure

```
src/
├── app/                      # Next.js App Router (File-system routing)
│   ├── (public)/             # Public pages (home, about, contact, gallery, products, rent)
│   ├── admin/                # Administrative ERP portal (Protected: ADMIN)
│   │   ├── bookings/         # Appointment calendar, reviews, inquiries
│   │   ├── custom-orders/    # Bespoke order management
│   │   ├── customers/        # Customer profiles and measurement records
│   │   ├── dashboard/        # Administrative KPI metrics and revenue charts
│   │   ├── employees/        # Employee management and creation
│   │   ├── orders/           # Ready-to-wear orders and walk-in sales
│   │   ├── payments/         # Payment verification and refund processing
│   │   ├── products/         # Product catalog management
│   │   ├── rentals/          # Rental bookings and returns
│   │   ├── reports/          # Financial and revenue reports
│   │   └── settings/         # Admin portal settings
│   ├── api/                  # Next.js API Route Handlers
│   │   ├── auth/[...nextauth]/  # NextAuth authentication endpoints
│   │   └── proxy-auth/login/    # Same-origin auth proxy for HttpOnly cookies
│   ├── employee/             # Employee dressmaker portal (Protected: EMPLOYEE, ADMIN)
│   │   └── orders/           # Assigned production orders & milestone submission
│   ├── my/                   # Customer self-service portal (Protected: Logged-in Customer)
│   │   ├── appointments/     # Scheduled consultations and fittings
│   │   ├── custom-design/    # Custom gown requests, quotes, payments
│   │   ├── dashboard/        # Customer overview
│   │   ├── inquiries/        # Customer inquiries & responses
│   │   ├── measurements/     # Personal body measurements
│   │   ├── orders/           # Ready-to-wear order history & PDF receipts
│   │   └── rentals/          # Gown rentals and fitting status
│   ├── cart/                 # Shopping cart view
│   ├── checkout/             # Order checkout, cancel, and success callbacks
│   ├── login/                # Authentication page (Credentials & Google Sign-In)
│   ├── register/             # Customer registration
│   └── layout.tsx            # Global root layout with providers
├── components/               # Modular React UI components
│   ├── admin/                # Admin layout, production stepper, walk-in sales panel
│   ├── appointments/         # Booking forms, reschedule dialogs, time slot pickers
│   ├── cart/                 # Slide-out cart drawer, cart button
│   ├── checkout/             # Sri Lankan district selector, checkout form
│   ├── custom-design/        # Design request submission, quote approval forms
│   ├── home/                 # Luxury hero, carousels, testimonials, FAQ
│   ├── orders/               # Live order status trackers, receipt download buttons
│   ├── products/             # Product cards, gallery zoom, image uploader
│   ├── rentals/              # Rental date range pickers, return inspection forms
│   └── ui/                   # Reusable shadcn/ui components (Buttons, Modals, Inputs)
├── lib/                      # Core business logic and helpers
│   ├── actions/              # Next.js Server Actions ("use server") for forms
│   │   ├── catalog/          # Products, categories, gallery, rentals actions
│   │   ├── engagement/       # Appointments, inquiries, reviews actions
│   │   ├── orders/           # Orders, payments, refunds actions
│   │   ├── people/           # Customers and employee actions
│   │   └── production/       # Custom design and stage tracking actions
│   ├── api/                  # Authenticated HTTP API wrappers (server & client)
│   ├── auth.ts               # NextAuth configuration and token callbacks
│   ├── auth-guard.ts         # Server-side role guard for protected layouts
│   └── customer-display.ts   # Formatting helpers for customer names & phone numbers
├── types/                    # TypeScript interfaces mirroring backend DTOs
└── proxy.ts                  # Edge middleware refreshing tokens before SSR
```

---

## Authentication & Session Architecture

The application implements a robust **Dual-Token Architecture** combining Spring Boot's stateless security with NextAuth's session management:

```
[Browser Navigation]
        │
        ▼
[src/proxy.ts (Middleware)]
   ├── Reads NextAuth Session JWT
   ├── Checks Backend Access Token Expiry (exp - 60s buffer)
   ├── If near expiry:
   │     Calls Backend POST /api/auth/refresh (using HttpOnly refreshToken cookie)
   │     Merges new access token into session JWT & updates request Cookie header
   └── Forwards request to Server Component render
        │
        ▼
[Server Component / Server Action]
   ├── Verifies Role via src/lib/auth-guard.ts
   └── Executes backend API calls via apiRequestWithRefresh (src/lib/api/server.ts)
```

### 1. The Token Layers
- **Backend Tokens:** A short-lived JWT access token (15 minutes) and a rotating, database-persisted single-use refresh token stored in a secure `HttpOnly` cookie (`refreshToken`).
- **NextAuth Session:** A separate encrypted session JWT stored in `next-auth.session-token`. It encapsulates the backend's access token in the `backendToken` property, providing universal access via `getServerSession()` on the server and `useSession()` on the client.

### 2. Login Flow (`/login`)
- When a user logs in with email and password, the client calls `src/lib/api/auth.ts`'s `login()`.
- The request hits `/api/proxy-auth/login` (a same-origin Route Handler), which forwards the request to the backend's `/api/auth/login`.
- **Why the proxy route?** This ensures the backend's `Set-Cookie: refreshToken=...` header is written directly onto the frontend's domain, avoiding cross-domain third-party cookie blocking.
- The returned access token is then passed to NextAuth via `signIn("credentials", ...)`, creating the NextAuth session cookie.

### 3. Google OAuth Flow
- Google Sign-In skips the proxy route. NextAuth handles the OAuth handshake and, in its `signIn()` callback, calls the backend's `/api/auth/google` with the Google ID token.
- The callback writes the backend's `refreshToken` cookie and attaches the access token to the NextAuth session.

### 4. Proactive Edge Token Refresh (`src/proxy.ts`)
- Next.js prevents writing cookies during plain Server Component renders.
- To prevent expired token errors during SSR, `src/proxy.ts` runs on the edge before any `/admin`, `/employee`, or `/my` route loads.
- If the access token is within 60 seconds of expiration, `proxy.ts` invokes the backend's `/api/auth/refresh`, encodes the new access token into the NextAuth session, and updates the in-flight request headers so the target Server Component immediately receives the fresh token.

---

## Walk-in Sales (In-Store POS) System

For in-store boutique operations, staff can open the **Walk-in Sales Panel** from the Admin Portal (`/admin/orders`):

1. **Customer Step:** Search for an existing customer by name/email/phone, or register a new walk-in customer on the fly.
2. **Consultation / Order Type Step:**
   - **Direct Purchase:** Select gowns from inventory, choose sizes, and apply in-store discounts.
   - **Rental Booking:** Select rental gowns, check date availability, schedule fitting dates, and record the advance rental deposit.
   - **Bespoke Consultation:** Record custom dress requirements, occasion dates, and silhouette preferences.
3. **Measurements Step:** Enter or update the bride's body measurements directly on the spot.
4. **Payment Step:** Process immediate in-store cash payment, record card transaction reference, or issue a PayHere checkout link.

---

## Development Scripts & Commands

| Command | Description |
|---|---|
| `npm run dev` | Launch Next.js development server with Turbopack on `http://localhost:3000` |
| `npm run build` | Compile and build the production-optimized Next.js bundle |
| `npm run start` | Start the production server from the compiled `.next` build |
| `npm run lint` | Execute ESLint 9 checks across the codebase |

---

## Troubleshooting & FAQs

- **Cloudinary image uploads fail immediately:**
  - Verify that `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` is set in `.env.local`.
  - Check your Cloudinary Console > Settings > Upload > Upload Presets and verify that `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET` exists and is set to **Unsigned**.

- **Google Sign-In fails or returns `OAuthCallback` error:**
  - Verify that `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in `.env.local` match the backend configuration.
  - Check that `http://localhost:3000/api/auth/callback/google` is registered under **Authorized redirect URIs** in the Google Cloud Console.

- **PayHere modal does not open:**
  - Verify `NEXT_PUBLIC_PAYHERE_SANDBOX=true` in `.env.local`.
  - Ensure popup blockers in your browser are not suppressing the PayHere modal window.

- **User repeatedly logged out on page refresh:**
  - Check that `NEXTAUTH_SECRET` is set in `.env.local`.
  - Ensure the backend service is running and can be reached at `NEXT_PUBLIC_API_URL` to process token refreshes.

- **Blank data / Network errors across dashboard:**
  - Confirm the backend API is up and running on `http://localhost:8080`.
  - Verify that the database migrations have been completed on the backend.

---

## Production Deployment

This application is designed for optimized deployment on [Vercel](https://vercel.com):

1. Push your repository to GitHub / GitLab.
2. Import the project into Vercel.
3. Configure the Production Environment Variables in Vercel Project Settings:
   - `NEXT_PUBLIC_API_URL` (e.g. `https://api.blanchebridal.lk`)
   - `NEXTAUTH_URL` (e.g. `https://blanchebridal.lk`)
   - `NEXTAUTH_SECRET` (generate a unique production secret: `openssl rand -base64 32`)
   - `GOOGLE_CLIENT_ID` & `GOOGLE_CLIENT_SECRET` (add production domain to Google Console)
   - `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` & `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET`
   - `NEXT_PUBLIC_PAYHERE_SANDBOX=false` (when using approved live PayHere merchant account)
4. Deploy. Vercel automatically detects Next.js and configures edge caching and serverless functions.
