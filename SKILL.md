---
name: aurelle-storefront-architecture
description: >-
  Compact full-stack Next.js App Router + PostgreSQL + Object Storage build
  playbook. Activate when scaffolding or upgrading e-commerce, catalog,
  booking, admin, or storefront apps—especially from short prompts—to enforce
  luxury UI discipline, transactional APIs, security hardening, and Playwright QA.
---

# Next.js + Postgres Storefront Blueprint

Drop-in architecture derived from Aurelle: **Next.js 15 App Router + React 19 + TypeScript + Tailwind + Neon/PostgreSQL (`pg`) + S3 (`files-sdk`)**. → Read [Tech Stack & Spec](./references/tech-stack-and-spec.md) for the full stack matrix, repository layout, `.env.local` contract, and API/QA specifications.

## 1. How Data Flows (Unified or Hybrid)

```text
Storefront UI (app/*, StorefrontProvider + localStorage)
 ├── Browse / Search / Wishlist / Cart Drawer / Zero-Pay Concierge Checkout
 └── EnquiryForm ──POST /api/enquiries──▶ PostgreSQL `enquiries`

Live Booking & Staff Portal (/track, /admin)
 ├── GET  /api/catalog      ──▶ `products` JOIN `variants` (active = true)
 ├── POST /api/orders       ──▶ Idempotent booking (`pg_advisory_xact_lock`, DB pricing, 10-digit code)
 ├── POST /api/tracking     ──▶ Public lookup by `tracking_code`
 └── /api/admin (+ /upload) ──▶ scrypt cookie auth, CRUD, stock state machine, S3 upload
```

> **Catalog choice:** For new stores, pick ONE source of truth cleanly: drive product detail + cart from PostgreSQL (`/api/catalog`) if live inventory matters everywhere, OR use `data/*.ts` static SSG for editorial speed + DB `/api/enquiries` & `/api/orders` for leads/bookings. Never mix display currencies accidentally (`formatUsd` vs integer paise `formatPrice`).

## 2. Automatic Quality Rules (Apply Even If Prompt Is Brief)

- **Design Tokens (`app/globals.css`, `tailwind.config.ts`):** Store colors as HSL triplets in `:root`. Use cohesive restraint (clean porcelain/gallery surface, deep primary brand tone, warm metallic accent, zero multi-stop gradients, crisp `rounded-xl`/`rounded-2xl` cards—never `rounded-3xl` or `rounded-[2rem]` blobs).
- **Layout & Navigation (`app/layout.tsx`):** Use `overflow-x: clip` (never `hidden`) on `html`/`body` so `sticky` headers work. Include `app/icon.svg` so `/favicon.ico` never 404s. Add `pb-16 lg:pb-0` when rendering fixed mobile bottom nav (`lg:hidden`).
- **Hydration & Persistence (`StorefrontProvider`):** Initialize `useState` empty on SSR; read/sync `localStorage` (`bag`, `wishlist`, `orders`, `account`) only after `hydrated = true` in `useEffect`.
- **Media Discipline:** On landing pages, render real listed-product photos linked to real product/collection routes. Zero dead links, empty `onClick`s, or unverified images.
- **API Hardening (`lib/http.mjs`, `lib/rate-limit.mjs`):** Guard every mutation with `assertSameOrigin`, strict `application/json`, `8192`-byte streaming size cap (`413`), uniform `OrderError` status mapping (`Cache-Control: no-store`), and Postgres sliding-bucket rate limits.
- **DB Integrity (`lib/db.mjs`, `lib/orders.mjs`):** Wrap multi-row writes in `transaction()`, serialize retries via `pg_advisory_xact_lock(hashtextextended(requestId, 0))` + `request_hash`, recompute prices server-side (`priceOrder`), and guard stock edits with optimistic `WHERE ... AND stock = $prev AND price = $prev`.
- **Testable Rules (`lib/rules.mjs`, `test/rules.test.mjs`):** Keep pure normalizers/state machines free of DB imports so `node --test` runs offline in `<1s`.

## 3. Build Order for a New Project

1. **Foundation:** `next.config.mjs` security headers + `app/globals.css` HSL tokens + `app/icon.svg` + `StorefrontProvider`. → Read [Frontend Reference](./references/frontend-and-design-system.md)
2. **Backend:** `db/schema.sql` + `lib/{db,http,rate-limit,rules,orders,enquiries,admin-auth,storage}.mjs` + `app/api/*` + `scripts/{database,admin}.mjs`. → Read [Backend Reference](./references/backend-db-and-api.md)
3. **Pages & Components:** Header mega-menu + search modal + cart drawer, responsive grids (`ProductCard` dual-image hover), `ProductDetailView` zoom/selectors/quote, `/checkout`, `/track`, `/admin`.
4. **Harden & Verify:** Run every gate below before finishing.

## 4. Mandatory Release Gate

```bash
npm test              # Pure unit tests (rules, auth, origin/size guards, uploads)
npx tsc --noEmit      # Strict TS check (0 errors)
npm run lint          # Next ESLint (0 warnings/errors)
npm run build         # Production build verifying all static & dynamic routes
```

Then run headless Playwright against `npm run start` (`375px`, `768px`, `1024px`, `1440px`, `1920px`):
- Assert `consoleErrors === 0`, `pageErrors === 0`, HTTP `>=400 === 0`.
- Assert `documentElement.scrollWidth <= window.innerWidth` on every route/viewport.
- Scroll pages and assert every `<img>` has `img.complete && img.naturalWidth > 0`.
- Exercise real interactions: mobile drawer, filter/sort, search, cart qty, checkout, enquiry POST.
