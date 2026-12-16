# Backend, PostgreSQL & API Cheatsheet

## 1. Environment & Bootstrap

`.env.local`:
- `DATABASE_URL` (pooled), `DATABASE_URL_UNPOOLED` (DDL/seed), `APP_ORIGIN` (HTTPS origin in prod)
- `ADMIN_EMAIL` + `ADMIN_PASSWORD_HASH` (generated via `npm run admin -- you@domain.com`)
- `AWS_ENDPOINT_URL_S3`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (only if `/api/admin/upload` enabled)

Run `npm run db:setup` (`scripts/database.mjs` using `db/schema.sql`) and verify `GET /api/health` returns `200`.

## 2. Database Core (`db/schema.sql`, `lib/db.mjs`)

- `products (id PK, name, category, metal, description, image, images jsonb, active, created_at)`
- `variants (sku PK, product_id FK CASCADE, label, weight_grams, price int > 0, stock int >= 0, active)`
- `orders (id uuid PK, request_id uuid UNIQUE, request_hash, tracking_code UNIQUE, customer_name, phone, address, fulfillment ['delivery'|'pickup'], status, payment_status, total bigint, shipment_reference, note, created_at)`
- `order_items (order_id FK, sku FK, item_name, quantity 1..5, unit_price, PK(order_id, sku))` + `order_events` audit log
- `enquiries (id uuid PK, request_id uuid UNIQUE, reference_code UNIQUE, customer_name, email, phone, interest, message, source, status, created_at)`
- `rate_limits (scope, bucket, hits, PK(scope, bucket))` + `admin_sessions (token_hash PK, expires_at)`

Reuse singleton `pg.Pool` on `globalThis` (`max: 8` pooled, `max: 2` unpooled) + `transaction(work)` helper (`BEGIN`/`COMMIT`/`ROLLBACK`).

## 3. Request Guard & Rate Limiting (`lib/http.mjs`, `lib/rate-limit.mjs`)

Every `POST` handler starts with `await requestBody(request)`:
1. `assertSameOrigin`: exact match against `APP_ORIGIN` (plus `http://localhost|127.0.0.1` in non-production).
2. Require `content-type: application/json` (`415`).
3. Stream reader aborting past `8192` bytes (`413`).
4. `failure(error)` returns `OrderError` HTTP status with `Cache-Control: no-store`, hiding unexpected DB stack traces behind `503`.

Rate limit via fixed time buckets in SQL:
```sql
INSERT INTO rate_limits (scope, bucket, hits) VALUES ($1, $2, 1)
ON CONFLICT (scope, bucket) DO UPDATE SET hits = rate_limits.hits + 1 WHERE rate_limits.hits < $3
```

## 4. Transactional Order, Enquiry & Admin Contracts

- **`POST /api/orders` (`lib/orders.mjs:placeOrder`):**
  1. Pure `normalizeOrder` + SHA-256 `request_hash`.
  2. Advisory lock `pg_advisory_xact_lock(hashtextextended(requestId, 0))`: return stored receipt if `request_hash` matches, `409` if tampered.
  3. Server `priceOrder` re-fetches active `variants` and rejects mismatched price or stock (`409`).
  4. Insert `orders` (10-digit random `tracking_code`) + `order_items`.
- **`POST /api/enquiries` (`lib/enquiries.mjs:createEnquiry`):** Normalize email/bounds, deduplicate by `request_id`, assign `ENQ-XXXXXX`.
- **Admin Auth (`lib/admin-auth.mjs`):** Constant-time email SHA-256 + `scrypt` (`salt:hash`) via `timingSafeEqual`; store SHA-256 of 32-byte `base64url` session token in `admin_sessions`; set `httpOnly`, `sameSite: 'strict'`, `path: '/api/admin'`.
- **Admin Ops (`lib/orders.mjs`):** Enforce state machine `nextStatus`, decrement/restore stock atomically, guard edits with `WHERE sku = $1 AND stock = $4 AND price = $5` (`409` on race), soft-archive (`active = false`) if SKU appears in `order_items`, and clean unused S3 objects.
- **Image Uploads (`/api/admin/upload`, `lib/storage.mjs`):** Same-origin + admin cookie check, allow `jpeg/png/webp/avif` up to `5 MB`, max `6` files/product, UUID object keys.
