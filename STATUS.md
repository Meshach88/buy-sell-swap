# BuySellSwap: project status

What is done and what still needs doing, for the API (`api/`) and the web app (`web/`).

**Keep this file current.** Any change that finishes, adds or drops an item updates this file in the same change. Tick the box, move the item, or add a new one. Also update the date and the test counts below.

_Last updated: 2026-12-24_

| | API | Web |
|---|---|---|
| Tests | 95 passing (`php artisan test`) | 20 passing (`npm test`) |
| Submodule commit | `41ec2c7` | `12d58c8` |

Design screens live in `design/bss-canvas/`. The prefixes are: `Mc` mobile customer, `Ms` mobile seller, `Wc` web customer, `Ws` web seller, `Wa` web admin.

---

## Done

### Phase 0 and 1: foundation and accounts
- [x] Monorepo with `api` and `web` as git submodules
- [x] Design system, tokens and UI kit (`web/src/components/ui`, `/design` page)
- [x] Full database schema, including tables for the features not built yet
- [x] **API:** register (in a database transaction), phone code verify and resend, login, logout, `/me`, roles (customer, seller, admin, super_admin)
- [x] **Web:** landing page, login, sign-up choice, buyer and seller sign-up, code verification

### Phase 1: catalogue
- [x] **API:** categories, product models, listing search (filter by city, condition and price), listing detail, seller storefront with reviews, delivery zones
- [x] **API:** seller listing CRUD: create, edit, publish, upload images, delete
- [x] **Web:** home, search, listing detail, storefront

### Phase 2: ordering and payments
- [x] **API:** cart, addresses (list and create), checkout (records commission), Paystack payment start and verify, Paystack webhook (checks the signature), soft deletes on orders and payments
- [x] **API:** buyer orders list and detail, buyer confirms delivery (releases the held payment, completes the order)
- [x] **API:** seller order flow: accept → pack → hand to rider → mark delivered
- [x] **Web:** cart, checkout, Paystack callback, orders list, order tracking
- [x] **Web:** seller dashboard shell, seller orders list and order detail

### Seller listings
- [x] **API:** seller inventory filters by status and title search, with tab counts in `meta.status_counts`; fetch one listing; delete a photo; at most 8 photos per listing
- [x] **API:** IMEI accepted on create and edit, stored encrypted with a hash for duplicate checks, never returned (`has_imei` only)
- [x] **API:** changing stock moves a published listing between live and out of stock
- [x] **API:** `/me` includes the seller's `commission_rate_bps` for the payout preview
- [x] **Web:** Inventory page `/sell/inventory` with tabs, search, pagination, and publish/delete for drafts (`WsInventory`, `MsStock`)
- [x] **Web:** New and edit listing form `/sell/listings/new`, `/sell/listings/:id/edit`: model search, variant chips, condition, battery, IMEI, photos, description, price, stock, warranty, swap, live preview and payout breakdown (`WsNewListing`, `MsNew1`–`MsNew4`)
- [x] **Web:** `api()` helper sends `FormData` for file uploads

### Deploy
- [x] Nginx, Supervisor worker and deploy script for the VPS
- [x] Production builds point at `https://api.buysellswap.online/api`

---

## To do

### Blocks going live
- [ ] **Deploy:** `deploy/deploy.sh` must run `git submodule update --init --recursive` after `git pull`. Without it, deploys don't pick up new api or web code.
- [ ] **API:** connect a real SMS provider for phone codes (Termii, Africa's Talking…). `OtpService::send` only logs the code today.
- [ ] **Deploy:** make sure `php artisan storage:link` has been run on the VPS, or listing photos won't load. `deploy.sh` doesn't do it.

### Seller listings: follow-ups
- [ ] **API + Web:** remove or unpublish a live listing. Only drafts can be deleted; the API error already tells sellers to "remove" live ones.
- [ ] **API:** device check for used devices before they go live (`pending_review`, `verification_status`). Publishing sets them live straight away today.
- [ ] **API + Web:** "Request a model" when a seller can't find theirs in the catalogue (the form only mentions it)
- [ ] **API:** check IMEI against a blacklist service and flag duplicates via `imei_hash`
- [ ] **Web:** reorder photos and tag each one (front, back, IMEI screen…; `listing_images.kind`)

### Phase 3: money
- [ ] **API:** settlements and seller payouts when a held payment is released (`settlements`, `settlement_lines`, e.g. Paystack transfers)
- [ ] **API:** scheduled job to auto-release held payments N days after delivery if the buyer doesn't confirm
- [ ] **API:** scheduled job to expire or cancel unpaid orders
- [ ] **API + Web:** order cancellation (buyer and seller). The seller "Cancel order" button is a stub.
- [ ] **API + Web:** seller earnings (`WsEarnings`, `MsEarnings`)
- [ ] **API + Web:** seller overview / home stats (`WsOverview`, `MsHome`)

### Phase 4: trust
- [ ] **API + Web:** seller verification (KYC) and onboarding (`WsVerification`, `WsOnboarding`, `MsKyc`, `verification_records`)
- [ ] **API + Web:** buyers write reviews after delivery (`McReview`). Reviews are read-only today.
- [ ] **API + Web:** seller reviews page (`WsReviews`)
- [ ] **API + Web:** return requests and disputes with messages (`McProblem`, `return_requests`, `disputes`, `dispute_messages`). The "Report a problem" button is a stub.
- [ ] **API:** audit log writes (`audit_logs`)

### Buyer account
- [ ] **API + Web:** saved listings (`McSaved`, `saved_listings`)
- [ ] **API + Web:** edit and delete addresses (only list and create exist)
- [ ] **API + Web:** notifications (`McAlerts`)
- [ ] **Web:** account settings, help and support
- [ ] **API + Web:** password reset

### Seller account
- [ ] **API + Web:** store profile editing (`WsProfile`)
- [ ] **Web:** seller settings

### Logistics
- [ ] **API + Web:** riders and shipments with real delivery tracking (`riders`, `shipments`). Today the delivery steps are just seller button clicks.

### Phase 5: admin (nothing built)
- [ ] **API:** admin route group behind `role:admin|super_admin`
- [ ] **Web:** admin shell and overview (`WaOverview`)
- [ ] Sellers and seller review (`WaSellers`, `WaSellerReview`, `WaVerification`)
- [ ] Customers (`WaCustomers`)
- [ ] Catalogue, listings, inventory, inspection (`WaCatalogue`, `WaListings`, `WaInventory`, `WaInspection`)
- [ ] Orders, payments, settlements (`WaOrders`, `WaPayments`, `WaSettlements`)
- [ ] Disputes and returns (`WaDisputes`, `WaReturns`)
- [ ] Logistics (`WaLogistics`)
- [ ] Promotions (`WaPromotions`, `promotions`)
- [ ] Reports (`WaReports`)

### Housekeeping
- [ ] Replace the default template READMEs in `api/` and `web/`, or point them to the root README
- [ ] Decide on the uncommitted `package-lock.json` change in `web/`
- [ ] Set up real mail (`MAIL_MAILER=log` today) and move slow work onto queue jobs
