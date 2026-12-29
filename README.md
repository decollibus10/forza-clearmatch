# 🤝 FORZA ClearMatch

**FORZA ClearMatch is a web app for New Jersey small business owners who are comparing merchant cash advance offers, and for the brokers who help them.** A merchant cash advance (MCA) is a lump sum a business receives up front and pays back from its future sales.

FORZA ClearMatch is the focused product for **FORZA CAPITAL PARTNERS LLC**: an NJ-first MCA broker marketplace and merchant deal-room dashboard.

## 💡 Why it matters

Cash advance offers can be hard to compare, because fees are often shown as a "factor rate" instead of an interest rate. ClearMatch puts offers side by side and does the math, so a business owner can see what each offer really costs.

## ✅ What it does

- 📣 **Public landing pages** for visitors arriving from Meta and Google ads.
- 📊 **Merchant dashboard:** compare MCA offers side by side, track document status, follow renewals and payoffs, and get a second look at outside offers.
- 🧮 **Factor rate calculator** and an offer decoder that explain the cost of an offer.
- 🗂️ **Admin deal desk (internal):** review leads, shop deals to funders, enter offers, and publish or unpublish them.

## 💵 Offer

**FORZA ClearMatch** costs **$500/month**.

Merchants get a private MCA offer dashboard, deal shopping through funding partners, side-by-side comparison, offer math, file packaging, outside-offer review, and renewal/payoff tracking.

If a merchant funds through FORZA, FORZA may receive or retain a broker fee capped at **1% of the funded amount**.

## 🚀 How to run it

```bash
npm install
cp .env.example .env.local
cp .env.production.local.example .env.production.local
npm run dev
```

Open:

```text
http://localhost:3000
```

The app runs in demo mode until Supabase environment variables are added.
The public launch domain is:

```text
https://forza-funding.com
```

Paid funnel pages:

```text
/funnels/offer-dashboard-nj
/funnels/compare-mca-offers-nj
/funnels/mca-second-opinion-nj
/funnels/factor-rate-calculator-nj
```

## 🔧 For developers

### Tech stack

- Next.js App Router
- React
- Cloudflare Workers via OpenNext
- Supabase Auth with email magic links
- Supabase Postgres as the source of truth
- Supabase Storage for merchant documents
- Row Level Security on public tables and document objects

### Supabase

Start local Supabase:

```bash
npm run supabase:start
npm run supabase:status
npm run supabase:env
npm run supabase:reset
```

Then copy the local API URL and publishable key into `.env.local`.

To create an admin account:

1. Sign in through the app or create a user in Supabase Studio.
2. Run:

```sql
update public.profiles
set role = 'admin'
where user_id = '<auth-user-id>';
```

### Checks

```bash
npm run typecheck
npm run lint
npm run build
npm run env:check:deploy
npm run check:deploy
```

### Cloudflare Workers

The production target is Cloudflare Workers using `@opennextjs/cloudflare`.

```bash
cp .dev.vars.example .dev.vars
cp .env.production.local.example .env.production.local
npm run preview
npm run deploy
```

The Worker is configured in `wrangler.jsonc` for `forza-funding.com` and `www.forza-funding.com`.

Launch helpers:

```bash
npm run env:check
npm run smoke:local
npm run smoke:worker
npm run smoke:prod
```

### Ad engine

Add browser analytics IDs only when ready to test live tags:

```bash
NEXT_PUBLIC_GTM_ID=
NEXT_PUBLIC_GA4_MEASUREMENT_ID=
NEXT_PUBLIC_GOOGLE_ADS_ID=
NEXT_PUBLIC_META_PIXEL_ID=
```

Server-side Meta CAPI uses server-only env vars and skips safely when blank:

```bash
META_CAPI_ACCESS_TOKEN=
META_CAPI_GRAPH_API_VERSION=v24.0
META_CAPI_TEST_EVENT_CODE=
```

### Launch guardrails

- NJ-first until counsel approves broader state routing.
- Public forms collect business basics only.
- Sensitive documents are uploaded after login.
- Ads promote dashboard transparency and offer comparison, not guaranteed approval or instant funding.
- Counsel must review broker disclosures, paid-ad copy, commercial-financing obligations, privacy language, and document workflows before paid traffic.

---

🏷️ **Keywords:** fintech, merchant cash advance, MCA, small business funding, marketplace, deal room, Next.js, React, TypeScript, Supabase, Cloudflare Workers, SaaS
