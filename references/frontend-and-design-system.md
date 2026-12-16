# Frontend & Design System Cheatsheet

## 1. Design Tokens & Card Rules (`app/globals.css`, `tailwind.config.ts`)

Expose CSS variables as space-separated HSL channels for native opacity support (`bg-primary/85`):
```css
:root {
  --background: 30 25% 99%;   --foreground: 345 14% 12%;
  --card: 0 0% 100%;          --secondary: 30 18% 95%;
  --primary: 336 33% 19%;     --brand: 336 33% 24%;
  --gold: 30 42% 45%;         --border: 30 18% 88%;
  --radius: 0.75rem;
}
```
- **Typography:** Self-host `.woff2` in `public/fonts/` (`Inter` body, `Inter Tight` `font-display`, `Cormorant Garamond` italic `.accent`).
- **Component Polish:** Max card radius `rounded-xl` / `rounded-2xl`. Add subtle animations (`page-enter`, `toast-in`, dual-photo hover crossfade on `ProductCard`). Always provide interactive feedback (toasts, skeletons, empty states, form errors).

## 2. Core Routes & Responsibilities

- **`/`:** Hero featuring listed flagship product + direct link, trust marquee, bento category grid, filter tiles, New Arrivals grid, interactive craftsmanship steps, spotlight CTA, comparison band, testimonial carousel, journal, FAQ accordion.
- **`/categories`, `/category/[slug]`, `/category/[slug]/[shape]`:** Generate static paths (`generateStaticParams`). Filter by cut/attribute, origin toggle, dynamic metal `<select>`, price/name sort, 3/4-column density switch.
- **`/product/[slug]`:** Thumbnail gallery + hover/modal zoom (`ProductDetailView`), variant/origin/metal/size selectors, `Add to Cart`, `Buy Now`, Wishlist toggle, share copy, WhatsApp deep link, collapsible inline `EnquiryForm` (`POST /api/enquiries`).
- **`/search` (`<Suspense>`):** Query param `?q=` live search + collection pills + sort.
- **`/wishlist`, `/checkout`, `/account`:** Client state synced with `StorefrontProvider`. Checkout supports zero-payment booking/inquiry receipts and salon pickup vs. courier validation.
- **`/track`, `/admin`:** Direct PostgreSQL clients (`/api/catalog`, `/api/orders`, `/api/tracking`, `/api/admin`, `/api/admin/upload`).
- **Static trust & tools:** `/gallery` (keyboard lightbox `ArrowLeft`/`ArrowRight`/`Escape`), `/ring-size-guide` (mm converter), `/buying-guide`, `/blog/[slug]`, `/contact`, `/about`, `*policy`, `/icon.svg`.

## 3. Hydration-Safe Client Context (`StorefrontProvider.tsx`)

```tsx
const [hydrated, setHydrated] = useState(false);
useEffect(() => { /* parse localStorage keys safely; setHydrated(true) */ }, []);
useEffect(() => { if (hydrated) localStorage.setItem(KEY, JSON.stringify(state)); }, [state, hydrated]);
```
Keys: `bag`, `wishlist`, `orders`, `account`, `accounts`. Expose `bagOpen`, `searchOpen`, `accountModalOpen`, `notify(text, tone)` (auto-dismiss in `3.2s`), and guarded quantity bounds (`1..10`).
