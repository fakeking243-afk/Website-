# Build Plan — Tamil Textile Mart

## Phase Status

| Phase | Scope | Status |
|---|---|---|
| 1 | Project setup + UI system (theme, layout, base components) | ✅ done (this delivery) |
| 2 | Database + Prisma schema + seed | ✅ schema included, seed script next |
| 3 | Authentication (email/mobile, OTP, JWT/session) | ✅ done (this delivery) |
| 4 | Product + Categories | ✅ done (this delivery) |
| 5 | Search + Filters | ✅ done (this delivery) |
| 6 | Cart + Wishlist | ✅ done (this delivery) |
| 7 | Checkout | ✅ done (this delivery) |
| 8 | Payment (Razorpay-ready abstraction) | ✅ done (this delivery) |
| 9 | Orders | ✅ done (this delivery) |
| 10 | Admin Panel | ✅ done (this delivery) |
| 11 | Inventory (race-condition-safe stock) | ⏳ next |
| 12 | Reviews + Coupons | ⏳ |
| 13 | SEO (metadata, structured data, sitemap) | ⏳ |
| 14 | Security + Testing | ⏳ |
| 15 | Production deployment | ⏳ |

## What's in this delivery

### Phase 1 — UI shell
- `package.json`, `tsconfig.json`, `next.config.js`, `tailwind.config.ts`
- `config/theme.ts`, `config/site.ts` — centralized, swappable branding/nav/category data
- `app/layout.tsx`, `app/globals.css`, `app/page.tsx`
- `components/layout/`, `components/home/`, `components/ui/`
- `types/index.ts`

### Phase 2 — Database
- `prisma/schema.prisma` — full data model, now including `PasswordResetToken`
- `prisma/seed.ts` — roles, a placeholder Super Admin (random generated password,
  printed once at seed time — never hard-coded), categories, sizes

### Phase 3 — Authentication
- `lib/db.ts` — Prisma client singleton
- `lib/auth/password.ts` — bcrypt hashing + strength check
- `lib/auth/jwt.ts` — session token sign/verify (fails loudly if `AUTH_SECRET` missing)
- `lib/auth/session.ts` — httpOnly/secure/sameSite cookie helpers
- `lib/auth/otp.ts` — OTP generation/verification (SMS provider stubbed, clearly
  marked `TODO: ADD CREDENTIALS`, never fakes a "sent" SMS)
- `lib/auth/reset-token.ts` — password-reset tokens, only the hash is stored
- `lib/rate-limit.ts` — sliding-window limiter on signup/login/OTP/reset endpoints
- `lib/validation/auth.ts` — zod schemas for every auth input
- `middleware.ts` — protects `/account`, `/checkout`, `/admin`; role-checks admin routes
- API routes: `app/api/auth/{signup,login,logout,otp/send,otp/verify,forgot-password,reset-password}/route.ts`
- UI pages: `app/(auth)/{login,signup,forgot-password}/page.tsx`
- `components/auth/{LoginForm,SignupForm,ForgotPasswordForm}.tsx`

**Security choices worth knowing about:**
- Login/signup/forgot-password all return identical generic errors regardless of
  whether the account exists — prevents user enumeration.
- Reset tokens are stored as SHA-256 hashes only; the raw token is never persisted.
- Rate limiting is in-memory (single-instance) — swap for Redis/Upstash before
  deploying with more than one server instance.
- OTP delivery is a stub until real SMS credentials are added; it will not
  silently pretend to have sent a text.

### Phase 4 — Product + Categories
- `lib/services/product.ts` — all product/category DB queries (filters, sort,
  pagination) in one place, reused by both API routes and server components
- `lib/mappers/product.ts` — converts Prisma rows to the UI's `ProductCardData`
- API: `app/api/products/route.ts` (list, filterable/sortable/paginated, hard
  page-size cap to prevent abuse), `app/api/products/[slug]/route.ts` (detail),
  `app/api/categories/route.ts`
- `app/category/[slug]/page.tsx` — category listing page (server component,
  breadcrumb, subcategory chips, sort dropdown, pagination)
- `app/products/[slug]/page.tsx` — product detail page with image gallery,
  size/color selectors, price/discount display, JSON-LD structured data for SEO
- `components/product/{ProductGrid,ProductGallery,ProductVariantSelector,SortDropdown}.tsx`
- `CategoryGrid` and the home page are now DB-backed instead of static config
- `prisma/seed.ts` extended with 4 realistic sample products (saree, shirt,
  bedsheet) with images, variants, and stock, so Phase 4 is demonstrable end to end

**Note:** the "Add to Cart" button on the product page calls `/api/cart/items`,
which doesn't exist until Phase 6 — it's wired now so no further UI changes
are needed once that route ships; it will 404 until then.

### Phase 5 — Search + Filters
- `lib/services/search.ts` — search suggestions (live DB query) + filter option
  aggregation (only shows brand/size/color/fabric options that actually exist
  in the catalog, scoped to a category when given one)
- API: `app/api/search/suggestions/route.ts`, `app/api/search/filters/route.ts`
- `components/search/SearchBar.tsx` — debounced live suggestions, recent
  searches (localStorage), popular searches
- `components/search/HeaderSearchToggle.tsx` — wires SearchBar into the header
- `components/search/FilterSidebar.tsx` — size/color/brand/fabric/price/rating/
  in-stock filters, all synced to URL query params (shareable/bookmarkable
  filtered URLs, no client state library needed)
- `app/search/page.tsx` — search results page with a proper "no results" empty
  state (spec §19/§35)
- `/category/[slug]` page now renders `FilterSidebar` alongside the grid

**Known gap flagged honestly:** "Popular searches" is a static curated list
for now — real popularity needs a query-log table + aggregation job, which
isn't built yet. It's marked clearly in the code so it isn't mistaken for
live analytics.

### Phase 6 — Cart + Wishlist
- `lib/services/cart.ts` — all cart math (subtotal, discount, delivery, tax,
  grand total) computed server-side from live DB prices, never trusting a
  client-sent price; ownership checks on every update/remove
- `lib/services/wishlist.ts` — add/remove/move-to-cart, the move using a
  Prisma transaction so cart-add and wishlist-remove can't go out of sync
- `lib/auth/require-session.ts` — shared 401 helper for protected API routes
- API: `app/api/cart/route.ts` (GET), `app/api/cart/items/route.ts` (POST —
  this is the endpoint the product page was already calling since Phase 4),
  `app/api/cart/items/[itemId]/route.ts` (PATCH quantity/save-for-later,
  DELETE), `app/api/wishlist/route.ts`, `app/api/wishlist/items/[itemId]/route.ts`
  (DELETE, POST ?action=move-to-cart)
- `app/cart/page.tsx` + `components/cart/CartView.tsx` — live quantity
  controls, save-for-later, remove, order summary with free-delivery threshold
- `app/wishlist/page.tsx` + `components/wishlist/WishlistView.tsx` — move to
  cart, remove, out-of-stock indicator
- `ProductCard` is now a client component with working wishlist heart +
  quick "Add to Cart"; both redirect to `/login?redirect=...` if logged out

**Note:** delivery charge (₹79, free above ₹999) and 0% tax are placeholder
business rules — real values should come from admin settings in Phase 10;
clearly commented in `lib/services/cart.ts` so they're easy to find and swap.

### Phase 7 — Checkout
- `lib/services/address.ts` + `lib/validation/address.ts` — full address CRUD,
  ownership checks, automatic default-address promotion on delete
- API: `app/api/addresses/route.ts`, `app/api/addresses/[addressId]/route.ts`
  (PATCH, DELETE, `?action=set-default`)
- `lib/services/order-number.ts` — generates `TEX-YYYYMMDD-00001`
- `lib/services/coupon.ts` — validates code, dates, min order value, usage
  limits (per-coupon and per-user) against the live cart total
- `lib/services/payment.ts` — provider-agnostic abstraction; COD handled
  end-to-end now, online methods recorded as PENDING with a clear
  `TODO: ADD CREDENTIALS` marker for the real gateway call (Phase 8) — it
  never fakes a successful charge
- `lib/services/order.ts` — **the key transaction-safe piece**: creates the
  order inside a single DB transaction that takes a row lock
  (`SELECT ... FOR UPDATE`) on each product's inventory row before checking
  and reserving stock, so two concurrent checkouts for the last unit can
  never both succeed (spec §23's race-condition requirement, implemented for
  real, not just commented)
- API: `app/api/checkout/route.ts` (rate-limited against double-submit),
  `app/api/coupons/validate/route.ts`, `app/api/orders/[orderNumber]/route.ts`
  (ownership-checked order lookup)
- `app/checkout/page.tsx` + `components/checkout/{CheckoutFlow,AddressForm}.tsx`
  — 3-step flow (Address → Order Summary → Payment) with a persistent price
  sidebar that never disagrees with the cart page, since both read the same
  underlying totals logic
- `app/checkout/confirmation/[orderNumber]/page.tsx` — order confirmation
  with items, address, and payment status (COD shown as "to be collected on
  delivery" rather than a fake "paid")

**Note:** the confirmation page links to `/account/orders`, which is built in
Phase 9.

### Phase 8 — Payment
- `lib/services/payment.ts` — replaced the Phase 7 stub with real Razorpay
  REST integration: `createRazorpayOrder` (Basic-auth REST call, no SDK
  needed), `verifyPaymentSignature` (client-callback HMAC check),
  `verifyWebhookSignature` (webhook HMAC check) — all three fail safe
  (return null/false) when credentials aren't configured, never fake success
- `lib/payment/razorpay-client.ts` — loads `checkout.js` on demand (only on
  the payment step, not site-wide) and wraps its callback API in a promise
- `app/api/payments/verify/route.ts` — client-driven confirmation: checks
  order ownership, checks the Razorpay order id actually matches this order's
  payment record, verifies the signature, and is idempotent if the webhook
  already confirmed it first
- `app/api/payments/webhook/route.ts` — **the authoritative path**: reads
  the raw request body (required for HMAC — `req.json()` would break the
  signature check), verifies `X-Razorpay-Signature`, handles
  `payment.captured` (→ order CONFIRMED) and `payment.failed` (→ order
  CANCELLED + reserved stock released back to available), idempotent against
  Razorpay's at-least-once delivery
- `components/checkout/CheckoutFlow.tsx` now opens the real Razorpay widget
  for online methods, verifies before showing confirmation, and — importantly
  — tells the customer plainly if online payment isn't available yet
  (missing credentials) rather than silently treating the order as paid
- `.env.example` documents the webhook URL to configure in the Razorpay dashboard

**Two independent confirmation paths, by design:** the browser calling
`/api/payments/verify` is convenient but not guaranteed (tab could close
mid-payment); the webhook is server-to-server and authoritative. Both paths
are idempotent so whichever arrives first "wins" safely.

### Phase 9 — Orders
- `lib/services/order-history.ts` — list/detail (ownership-checked) and
  `cancelOrderForUser`: only allowed while PENDING/CONFIRMED/PROCESSING,
  releases reserved stock back to available in the same transaction, and
  marks payment REFUNDED if money had actually been captured (the real
  refund call to the gateway is an admin action in Phase 10, not automatic)
- `app/api/orders/[orderNumber]/cancel/route.ts`
- `app/account/orders/page.tsx` — order list with thumbnails, status badge, total
- `app/account/orders/[orderNumber]/page.tsx` — visual status timeline
  (`components/account/OrderStatus.tsx`), items, address, payment, cancel button
- `app/account/orders/[orderNumber]/invoice/page.tsx` — printable invoice
  (browser "Print / Save as PDF" — no server PDF dependency added; the same
  markup could feed a headless-Chrome PDF step later if a downloadable file
  is required instead of browser-print)
- `app/account/page.tsx` — account dashboard shell (the `/account` link in
  the header has existed since Phase 1 but had nowhere to go until now)
- `app/account/addresses/page.tsx` + `components/account/AddressManager.tsx`
  — full address list/add/edit/delete/set-default UI, built now since the
  Phase 7 backend already supported all of it

**Known gap flagged honestly:** Notifications, Coupons (customer-facing
listing), and Account Settings tiles are on the dashboard's roadmap but not
built yet — they follow the same pattern as Addresses and are natural to add
alongside Phase 10's admin equivalents so the data shapes stay consistent.

### Phase 10 — Admin Panel
- **Separate admin auth**, on purpose: admins live in the `Admin` table (not
  `User`), get their own JWT cookie (`textile_admin_session`,
  `lib/auth/admin-session.ts`), own login page (`/admin/login`), and own
  rate limit — a customer session can never be mistaken for admin access
- `middleware.ts` now branches: `/admin/*` checks the admin cookie and role,
  everything else checks the customer cookie as before
- `components/layout/SiteChrome.tsx` — hides the customer Header/Footer on
  `/admin/*` routes without restructuring the whole `app/` tree into route
  groups (documented as a pragmatic tradeoff, not a permanent architecture)
- `app/admin/(dashboard)/layout.tsx` — sidebar + session check, scoped via a
  route group so `/admin/login` itself isn't wrapped by it (no redirect loop)
- `lib/auth/require-admin.ts` — per-resource RBAC (`products`, `inventory`,
  `orders`, `shipping`, `customers`, `coupons`, `settings`) checked on every
  admin API route, matching the Super Admin / Product Manager / Order
  Manager / Customer Support roles from the schema and seed script
- `lib/services/admin-dashboard.ts` + dependency-free `SimpleBarChart` —
  total/today's sales, orders, pending/cancelled counts, customers, products,
  low-stock/out-of-stock counts, 7-day sales trend, top products
- `lib/services/admin-product.ts` — full CRUD; delete is smart about it
  (hard-deletes only if the product has no order history, otherwise disables
  it instead, since order items reference the product by foreign key)
- `app/admin/(dashboard)/products/{page,new/page,[id]/edit/page}.tsx` +
  `components/admin/{AdminProductList,ProductForm}.tsx` — search, status
  filter, enable/disable, delete, add/edit form
- `lib/services/admin-order.ts` — status changes follow an explicit forward-
  only transition map (no jumping DELIVERED → PENDING); marking DELIVERED
  converts reserved stock to sold stock; marking CANCELLED releases reserved
  stock — the same inventory discipline as checkout, applied on the admin side
- `app/admin/(dashboard)/orders/{page,[orderNumber]/page}.tsx` +
  `components/admin/{AdminOrderList,AdminOrderManagementPanel}.tsx` — search/
  filter, status transitions, tracking number entry, refund recording (again
  honestly gated: without `PAYMENT_KEY` it records the refund in our DB but
  says plainly that it hasn't moved real money)

**Known gaps flagged honestly:** Customer management, Coupon admin CRUD, and
Store Settings (spec §25, §20, §42) aren't built yet — they're the natural
next admin screens and follow the exact same list/detail/RBAC pattern
established here. Product image upload is still a URL-input field, not a
real file picker, until cloud storage credentials are configured.

## Next reply will contain
Phase 11 (Inventory): a dedicated admin inventory view (SKU-level available/
reserved/sold, low-stock alerts, bulk stock adjustment), and — since the
race-condition-safe reservation logic was already built in Phase 7/9/10 —
this phase focuses on the admin-facing visibility and manual adjustment
tools rather than re-doing concurrency handling. Say "continue" to proceed
in order, or name a different phase.
