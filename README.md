# SaaS Market

A modern marketplace for buying and selling profitable micro-SaaS applications and AI tools. Built with Next.js 15, TypeScript, Tailwind CSS, Shadcn UI, and Supabase.

## Deploy to Vercel / Cloudflare Pages

**If this project is in a subfolder** (e.g. repo root is `SaaS-Market-Place` and project is in `saas-marketplace/`):
- **Vercel:** Settings → General → Root Directory → `saas-marketplace`
- **Cloudflare Pages:** Build configuration → Root directory → `saas-marketplace`

```bash
git add .
git commit -m "fix deploy"
git push
```

Then connect your GitHub repo at [vercel.com/new](https://vercel.com/new) or Cloudflare Pages dashboard.

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The app works immediately in **demo mode** with mock data — no database required.

## Demo Mode vs Live Mode

| Mode | How it works | When to use |
|------|-------------|-------------|
| **Demo** | Uses local mock data | Development, demos, portfolio |
| **Live** | Queries Supabase | Production with real data |

The app automatically uses demo mode when Supabase environment variables are missing.

## Tech Stack

- **Framework:** Next.js 15 (App Router, React 19)
- **Language:** TypeScript
- **Styling:** Tailwind CSS 4, Shadcn UI
- **Animations:** Framer Motion
- **Tables:** TanStack React Table
- **Charts:** Recharts (dynamically imported, SSR-safe)
- **Database:** Supabase (PostgreSQL)
- **Validation:** Zod
- **Deployment:** Vercel

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── actions/            # Server actions (form submissions)
│   ├── app/[id]/           # App profile page (server component)
│   ├── leaderboard/        # Leaderboard page
│   └── sell/               # Sell your app page
├── components/
│   ├── charts/             # Recharts wrappers (client-only)
│   ├── dashboard/          # Metric cards
│   ├── layout/             # Navbar, Footer
│   ├── marketplace/        # Table, Filters, Featured, Discovery
│   ├── pages/              # Client content components
│   ├── ui/                 # Shadcn UI primitives
│   └── valuation/          # AI Valuation card
├── lib/
│   ├── config.ts           # Demo/live mode detection
│   ├── content.ts          # Centralized UI strings (i18n-ready)
│   ├── data.ts             # Mock data (demo mode)
│   ├── db.ts               # Unified data layer (Supabase or mock)
│   ├── format.ts           # Number/currency formatters
│   ├── types.ts            # Frontend TypeScript types
│   ├── valuation.ts        # AI valuation engine (rule-based)
│   └── supabase/
│       ├── client.ts       # Browser Supabase client
│       ├── server.ts       # Server Supabase client
│       ├── queries.ts      # Typed query functions
│       └── types.ts        # Database row types
supabase/
├── schema.sql              # Full database schema + RLS
└── seed.sql                # Realistic seed data (12 founders, 30 apps)
```

## Supabase Setup

### 1. Create a Supabase Project

Go to [supabase.com](https://supabase.com) and create a new project.

### 2. Run the Schema

In the Supabase SQL editor, run `supabase/schema.sql` to create all tables, indexes, and RLS policies.

### 3. Seed the Database

Run `supabase/seed.sql` in the SQL editor to populate with realistic demo data.

### 4. Configure Environment Variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Fill in your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Find these in: **Supabase Dashboard → Project Settings → API**

## Vercel Deployment

### 1. Push to GitHub

```bash
git init && git add . && git commit -m "Initial commit"
gh repo create my-saas-market --public --source=. --push
```

### 2. Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repo
3. Add environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Deploy

The app deploys and works without these variables (demo mode), but add them to connect to live data.

### What to Configure in Vercel Dashboard

| Variable | Required | Notes |
|----------|----------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | For live data | Public, safe for browser |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | For live data | Public anon key with RLS |
| `SUPABASE_SERVICE_ROLE_KEY` | Not yet | Server-only, for admin ops |

## Troubleshooting

### 404 NOT_FOUND on Vercel

1. **Root Directory:** If your repo has the project in a subfolder (e.g. `saas-marketplace/`), set **Settings → General → Root Directory** to that folder name.
2. **Node.js Version:** Set **Settings → General → Node.js Version** to **20.x**.
3. **Build Logs:** Check **Deployments → [latest] → Build Logs** for errors.
4. **Redeploy:** After changing settings, use **Redeploy** from the deployment menu.

### Build succeeds but no live data appears

- Check that `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are set in Vercel
- Verify the Supabase project is active and not paused
- Check browser console for `[supabase]` error messages
- Make sure you ran `seed.sql` to populate the database

### RLS blocking inserts

If form submissions fail with permission errors:
- Verify RLS policies exist by running `SELECT * FROM pg_policies` in SQL editor
- Ensure the `app_submissions` and `offers` tables have "Anon insert" policies
- Re-run the RLS section of `schema.sql` if needed

### Missing environment variables

The app logs this to the server console:
```
[SaaS Market] Running in demo mode — Supabase env vars not set. Using mock data.
```
This is expected when running without Supabase. Set the env vars to switch to live mode.

### Empty tables after schema creation

Run `supabase/seed.sql` after `supabase/schema.sql`. The schema only creates the structure; seed data is separate.

### Hydration errors

All dynamic content (dates, charts) uses either `suppressHydrationWarning` or `next/dynamic` with `ssr: false`. If you add new dynamic content, use the same pattern.

## Key Architecture Decisions

- **Server components for data fetching:** Pages are server components that fetch data and pass to client content components. This enables Supabase queries without exposing logic to the browser.
- **Graceful fallback:** Every data function checks `isDemoMode()` and returns mock data when Supabase is unavailable. No crashes on missing config.
- **Deterministic mock data:** Mock history uses a seeded PRNG for consistent server/client rendering.
- **Content centralization:** All UI strings live in `src/lib/content.ts` for easy i18n/CMS migration.
- **Zod validation:** Server actions validate all inputs with Zod schemas before touching the database.

## AI Valuation Engine

The rule-based valuation system scores apps on 6 factors:

1. **Revenue Quality** — MRR strength
2. **Growth Trajectory** — Month-over-month trend
3. **User Engagement** — Active-to-total user ratio
4. **Churn Health** — Customer retention
5. **Market Category** — Demand for the category
6. **Trust & Verification** — Whether metrics are verified

Output: estimated value, revenue multiple, confidence score, top drivers, risk factors, and price assessment (undervalued / fair / overvalued).

Structured for easy replacement with a real ML model later.
