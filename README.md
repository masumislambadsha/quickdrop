# QuickDrop — Courier & Logistics Platform

Book a parcel, pay online and follow it from pickup to doorstep. QuickDrop gives customers, couriers and operations staff their own workspaces on top of one shipment pipeline.

**Live:** [quickdrop-frontend-dun.vercel.app](https://quickdrop-frontend-dun.vercel.app) · **Backend:** [quickdrop-backend](https://github.com/masumislambadsha/quickdrop-backend) · **API docs:** [Postman](https://documenter.getpostman.com/view/55365742/2sBYAvvqVg) · **Demo video:** [watch](https://drive.google.com/file/d/1GrM2DSxG6AnjdOTTcu2upC6_znClRDaO/view?usp=sharing)

| Home | Public parcel tracking |
| --- | --- |
| ![QuickDrop home page](docs/screenshots/home.jpg) | ![Track a parcel without logging in](docs/screenshots/track.jpg) |

## The problem

Small courier businesses often run on phone calls and spreadsheets: customers can't see where a parcel is, courier jobs are handed out by message, and payments are matched up by hand. QuickDrop puts booking, payment, courier assignment and tracking in one system, with a public tracking page that works with just a tracking number.

## Features

- **Public tracking** with every milestone, no account needed
- **3-step booking wizard** with Stripe Checkout (test mode)
- **Courier workspace:** delivery queue, status updates and a delivery confirmation code
- **Admin workspace:** analytics, shipments, deliveries, users (roles and blocking), payments and audit reports
- **One-click demo login** for each role

This repo is the Next.js frontend. The API (Express + Prisma + PostgreSQL + Stripe) lives in [quickdrop-backend](https://github.com/masumislambadsha/quickdrop-backend).

## Stack

- Next.js 16 (App Router) + TypeScript (strict) + Tailwind CSS v4
- TanStack Query (server state) + Zustand (auth tokens, persisted) + `ofetch` API client
- React Hook Form + Zod validation (mirrors backend schemas)
- Recharts (admin analytics), Sonner (toasts), Lucide icons
- Route guard via `src/proxy.ts` + client-side `AuthGuard` / `RoleGuard`

## Getting started

```bash
npm install
cp .env.example .env.local
# .env.local must define:
#   NEXT_PUBLIC_API_BASE_URL=https://courier-and-logistics.vercel.app/api/v1
#   (local backend: http://localhost:5000/api/v1)
#   NEXT_PUBLIC_FRONTEND_URL=http://localhost:3000
#   NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=<your-cloud>
#   NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=<unsigned-preset>
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Demo logins (one-click on `/login`)

| Role     | Email                    | Password       | Lands on     |
| -------- | ------------------------ | -------------- | ------------ |
| Admin    | `admin@quickdrop.com`    | `Admin@1234`   | `/admin`     |
| Customer | `customer@quickdrop.com` | `Customer@1234`| `/dashboard` |
| Courier  | `courier@quickdrop.com`  | `Courier@1234` | `/courier`   |

## Key flows

- **Public tracking:** `/track?tn=QD-XXXXXX` — no login required.
- **Book & pay:** `/dashboard/shipments/new` (3-step wizard) → Stripe Checkout (test mode) →
  `/payment/success?session_id=...` or `/payment/cancel`.
- **Courier:** `/courier` queue → `/courier/deliveries/[id]` status updates + confirm code.
- **Admin:** `/admin` analytics → shipments, deliveries, users (role/block), payments, audit reports.

## Scripts

```bash
npm run dev     # development server
npm run build   # production build (must stay green)
npm start       # serve production build
npm run lint    # biome check
npm run format  # biome format --write
```

## Deploy (Vercel)

1. Push this folder as its own repo (`main` branch).
2. Import on Vercel → Framework preset **Next.js**, Root Directory `frontend/` if monorepo.
3. Environment variables:
   - `NEXT_PUBLIC_API_BASE_URL=https://courier-and-logistics.vercel.app/api/v1`
   - `NEXT_PUBLIC_FRONTEND_URL=https://quickdrop-frontend-dun.vercel.app`
   - `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`, `NEXT_PUBLIC_CLOUDINARY_API_KEY`,
     `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET`
4. Deploy, then add the Vercel frontend URL to the backend `FRONTEND_URL` env (CORS + Stripe
   `success_url`/`cancel_url` derive from it).
5. Verify live: one-click demo logins for all 3 roles + one Stripe test-card payment end to end.

## Security note

> Never put `STRIPE_SECRET_KEY` or any secret in frontend env files. Stripe is driven
> server-side by the backend; the frontend only follows `stripeSessionUrl` redirects.
