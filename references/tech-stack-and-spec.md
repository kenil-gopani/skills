# Tech Stack & Technical Specification

Canonical stack and engineering specification for storefronts built with the **Aurelle** blueprint.

---

## 1. Tech Stack

| Layer | Technology | Role & Notes |
| --- | --- | --- |
| **Framework** | Next.js 15 (App Router) | Hybrid SSG (`generateStaticParams`) + dynamic routes + Route Handlers (`app/api/*`) |
| **UI Runtime** | React 19 | Client context (`StorefrontProvider`), `<Suspense>` boundaries for `/search` |
| **Language** | TypeScript + ESM (`.mjs`) | Strict TS (`npx tsc --noEmit`) for app/UI; ESM `.mjs` under `lib/` & `scripts/` for direct `node --test` / CLI execution |
| **Styling** | Tailwind CSS + CSS Variables | Space-separated HSL channels in `app/globals.css` (`:root`) for native opacity modifiers (`bg-primary/85`) |
| **Typography** | Self-hosted `.woff2` (`public/fonts/`) | `Inter` (body), `Inter Tight` (`font-display`), `Cormorant Garamond` italic (`.accent`) |
| **Database** | Neon / PostgreSQL (`pg`) | Raw parameterized SQL via singleton `pg.Pool` (`max: 8` pooled, `max: 2` unpooled); no heavy ORM |
| **Object Storage** | S3-compatible (`files-sdk`) | Product image uploads via `/api/admin/upload` with UUID object keys & orphan cleanup |
| **Auth & Crypto** | Node `crypto` (`scrypt`, `sha256`, `timingSafeEqual`) | Constant-time admin login, `httpOnly`/`sameSite: 'strict'` session cookies stored hashed in `admin_sessions` |
| **Unit Testing** | Node.js built-in test runner (`node --test`) | Offline pure logic tests (`test/rules.test.mjs`) running in `<1s` with zero DB dependency |
| **Lint & Typecheck** | Next ESLint + `tsc --noEmit` | Zero warnings/errors mandatory before release |
| **E2E / Visual QA** | Headless Playwright | Multi-viewport (`375px`, `768px`, `1024px`, `1440px`, `1920px`) DOM, media, network & interaction checks |

---

## 2. Repository Layout Specification

```text
├── app/
│   ├── globals.css              # HSL tokens (:root) + subtle keyframes (page-enter, toast-in)
│   ├── icon.svg                 # Prevents /favicon.ico 404s
│   ├── layout.tsx               # Root shell (overflow-x: clip on html/body, pb-16 lg:pb-0 for mobile nav)
│   ├── page.tsx                 # Landing storefront (real listed products only)
│   ├── categories/              # Collection index
│   ├── category/[slug]/         # Static category views + /[shape] sub-routes
│   ├── product/[slug]/          # ProductDetailView + inline EnquiryForm
│   ├── search/                  # <Suspense>-wrapped live ?q= search
│   ├── wishlist/, checkout/, account/
│   ├── track/, admin/           # Live DB-backed order tracking & staff portal
│   ├── gallery/, ring-size-guide/, buying-guide/, blog/[slug]/, contact/, about/, *policy/
│   └── api/
│       ├── health/              # GET readiness probe (200)
│       ├── catalog/             # GET active products JOIN variants
│       ├── orders/              # POST idempotent booking
│       ├── tracking/            # POST lookup by tracking_code
│       ├── enquiries/           # POST deduplicated customer enquiry
│       └── admin/               # Auth, order/catalog CRUD, + /upload (S3)
├── db/
│   └── schema.sql               # DDL for products, variants, orders, order_items, order_events, enquiries, rate_limits, admin_sessions
├── lib/
│   ├── db.mjs                   # Singleton pg.Pool + transaction(work)
│   ├── http.mjs                 # requestBody(), assertSameOrigin(), OrderError, failure()
│   ├── rate-limit.mjs           # Postgres fixed-bucket rate limiter
│   ├── rules.mjs                # Pure normalizers, pricing rules, state machines (DB-free)
│   ├── orders.mjs               # placeOrder, admin state transitions, optimistic stock/price updates
│   ├── enquiries.mjs            # createEnquiry + ENQ-XXXXXX ref generation
│   ├── admin-auth.mjs           # scrypt verification + session token hashing
│   └── storage.mjs              # S3 upload/cleanup helpers (files-sdk)
├── scripts/
│   ├── database.mjs             # npm run db:setup (applies db/schema.sql)
│   └── admin.mjs                # npm run admin -- <email> (generates ADMIN_PASSWORD_HASH)
├── test/
│   └── rules.test.mjs           # Pure unit tests (rules, auth, origin/size guards, uploads)
├── public/fonts/                # Self-hosted .woff2 assets
├── next.config.mjs              # Security headers
└── tailwind.config.ts           # HSL token bindings + font families
```

---

## 3. Environment & Runtime Configuration

### `.env.local` Contract

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Pooled PostgreSQL connection string (`pg.Pool` `max: 8`) |
| `DATABASE_URL_UNPOOLED` | Yes | Direct PostgreSQL connection string (`max: 2`) for DDL/seeding via `scripts/database.mjs` |
| `APP_ORIGIN` | Prod | Exact HTTPS origin enforced by `assertSameOrigin` (`http://localhost` / `127.0.0.1` allowed in non-prod) |
| `ADMIN_EMAIL` | Yes | Staff login email compared via SHA-256 + `timingSafeEqual` |
| `ADMIN_PASSWORD_HASH` | Yes | `salt:hash` generated via `npm run admin -- you@domain.com` |
| `AWS_ENDPOINT_URL_S3` | Optional | S3-compatible endpoint (required only when `/api/admin/upload` is enabled) |
| `AWS_ACCESS_KEY_ID` | Optional | Object storage access key |
| `AWS_SECRET_ACCESS_KEY` | Optional | Object storage secret key |

### Required `package.json` Scripts

- `npm run dev` — Local Next.js dev server
- `npm run build` — Production build verifying all static and dynamic routes
- `npm run start` — Production server (target for Playwright release QA)
- `npm run lint` — Next.js ESLint (`0` warnings/errors)
- `npm test` — `node --test` against `test/*.test.mjs`
- `npm run db:setup` — Executes `scripts/database.mjs` against `db/schema.sql`
- `npm run admin` — Executes `scripts/admin.mjs` to hash admin credentials

---

## 4. API & Security Specification

### Request Hardening (`lib/http.mjs`)

Every mutating `POST` / admin handler parses input through `await requestBody(request)`:

1. **Origin Check (`assertSameOrigin`):** Rejects cross-origin requests unless matching `APP_ORIGIN` (or `localhost` / `127.0.0.1` outside production).
2. **Content-Type Guard:** Enforces `application/json` (`415 Unsupported Media Type`).
3. **Payload Cap:** Streaming body reader aborts past `8192` bytes (`413 Payload Too Large`).
4. **Error Mapping (`failure(error)`):** Maps domain `OrderError` status codes (`400`, `401`, `409`, `413`, `415`, `429`) with `Cache-Control: no-store`; masks unexpected DB/internal failures behind `503`.

### Endpoint Contracts

| Endpoint | Method | Auth | Key Guarantees |
| --- | --- | --- | --- |
| `/api/health` | `GET` | Public | Returns `200` when app & DB connectivity are healthy |
| `/api/catalog` | `GET` | Public | Joins active `products` and active `variants` |
| `/api/orders` | `POST` | Public + Same-Origin | `normalizeOrder` -> SHA-256 `request_hash` -> `pg_advisory_xact_lock(hashtextextended(requestId, 0))` -> idempotent replay or `409` on hash mismatch -> server `priceOrder` -> 10-digit `tracking_code` |
| `/api/tracking` | `POST` | Public + Same-Origin | Rate-limited lookup by `tracking_code` |
| `/api/enquiries` | `POST` | Public + Same-Origin | Rate-limited, normalized email/bounds, deduplicated by `request_id`, issues `ENQ-XXXXXX` |
| `/api/admin` | `POST` / CRUD | Admin Cookie | `scrypt` login, `path: '/api/admin'` `httpOnly` `sameSite: 'strict'` cookie, state-machine validated transitions, optimistic SKU `WHERE sku = $1 AND stock = $4 AND price = $5` (`409` on race), soft-archive when referenced by `order_items` |
| `/api/admin/upload` | `POST` | Admin Cookie + Same-Origin | Allows `jpeg`/`png`/`webp`/`avif` up to `5 MB`, max `6` files/product, UUID S3 keys |

---

## 5. Data & UI Invariants

- **Single Source of Truth:** Choose either PostgreSQL (`/api/catalog`) for live inventory across PDP/cart, OR `data/*.ts` SSG for editorial speed with DB-backed `/api/enquiries` & `/api/orders`.
- **Currency Consistency:** Never mix display formatters (`formatUsd` vs integer paise `formatPrice`) across catalog, cart, and order receipts.
- **Hydration Safety:** `StorefrontProvider` initializes empty state on SSR and reads/syncs `localStorage` (`bag`, `wishlist`, `orders`, `account`, `accounts`) only after `hydrated === true` in `useEffect`. Quantity is clamped to `1..10` (`1..5` per order item line in `order_items`).
- **UI Restraint:** Max card radius `rounded-xl` / `rounded-2xl` (no `rounded-3xl` or `rounded-[2rem]`), zero multi-stop gradients, real product media with verified routes, and interactive feedback (`notify(text, tone)` auto-dismissed at `3.2s`, skeletons, empty states).

---

## 6. Mandatory Release Verification Spec

1. **Static & Unit Gate:**
   - `npm test` (offline `<1s` pure rule/auth/guard/upload tests pass)
   - `npx tsc --noEmit` (`0` TypeScript errors)
   - `npm run lint` (`0` ESLint warnings or errors)
   - `npm run build` (clean production build)
2. **Headless Playwright Gate (against `npm run start`):**
   - Viewports: `375px`, `768px`, `1024px`, `1440px`, `1920px`.
   - Runtime health: `consoleErrors === 0`, `pageErrors === 0`, HTTP responses `>= 400` count `=== 0`.
   - Layout integrity: `documentElement.scrollWidth <= window.innerWidth` on every route and viewport.
   - Media integrity: after scrolling, every `<img>` satisfies `img.complete && img.naturalWidth > 0`.
   - Interactive flows: mobile drawer toggle, category filter/sort, `/search`, cart quantity update, `/checkout` submission, and `EnquiryForm` `POST /api/enquiries`.
