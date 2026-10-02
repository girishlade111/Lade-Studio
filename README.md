# Lade-Studio

**Lade-Studio** is a full-stack e-commerce studio web app built with **Next.js 15**, **Supabase**, and **Genkit AI** — product catalog, cart, checkout with Razorpay, wishlists, reviews, custom-design studio, and an admin dashboard. (Scaffolded in Firebase Studio.)

## Features

- Product catalog with categories, product pages, search
- Cart, checkout, and order flow (Razorpay payment integration)
- Supabase auth (email/password, password reset) + user accounts
- Wishlist, product reviews with image upload
- Custom-design studio with AI artwork suggestions (Genkit flows)
- Admin dashboard (orders, products, cancellation reasons, RLS fixes)
- Blog, about, and account pages
- SQL schema/migration scripts for the Supabase database included (`*.sql` at repo root)

## Tech Stack

- Next.js 15.3 + React 18 + TypeScript
- Tailwind CSS + shadcn-style Radix UI components
- Supabase (Postgres, Auth, Storage, RLS)
- Genkit AI (`@genkit-ai/googleai`, `@genkit-ai/next`) for AI flows
- Firebase client SDK, Razorpay checkout
- Recharts for dashboard charts

## Quick Start

Requires a Supabase project (URL + anon key + service-role key) and a Razorpay key ID:

```bash
git clone https://github.com/girishlade111/Lade-Studio.git
cd Lade-Studio
npm install --legacy-peer-deps
```

Create `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
NEXT_PUBLIC_RAZORPAY_KEY_ID=...
```

Then run the SQL files in `supabase/` / root against your Supabase project (schema + RLS policies), seed the DB, and start:

```bash
npm run db:seed
npm run dev -- --turbopack
```

Build: `npm run build` · `npm start`

## Project Structure

```
.
├── src/app/            # Next.js App Router routes (products, cart, checkout, auth, admin)
├── src/ai/flows/       # Genkit AI flows (e.g. artwork suggestions)
├── src/components/     # UI components
├── scripts/            # DB seed script (tsx)
├── supabase/           # Supabase config
├── *.sql               # Schema migrations / RLS fixes (run in order)
└── docs/blueprint.md   # Original app blueprint
```

## Deploy Notes

Dynamic app — needs the env vars above at deploy time. Not statically exportable (Supabase client + Genkit server flows). Deploy to a Node host (Vercel/Netlify/Firebase App Hosting) with the secrets configured.

---

Built by Girish Lade — https://ladestack.in
