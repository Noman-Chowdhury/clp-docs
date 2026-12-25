# 03 — Domain model

Status: Draft v0.1 · 10 Dec 2026

Conventions: every business table has `id` (ULID), `shop_id` (FK, indexed), `created_at`, `updated_at`. Money is an **integer in taka** (`*_tk`). Times stored UTC, shown Asia/Dhaka. Soft delete only where noted.

## Entities

### Shop (tenant)
`name, phone, address_text, logo_path, slip_footer, timezone ('Asia/Dhaka'), locale_default ('bn'|'en'), next_token (int, W series), next_iron_token (int, I series, OQ-113), delivery_charge_tk, urgent_percent (old orders only, CR-13), turnaround_days, iron_turnaround_days (default 1, OQ-90, CR-12), express_cutoff (time, default 10:00, OQ-105), express_ready_by (time, default 12:00, OQ-105), settings (json)`
- `settings.default_area`: pre-filled area for new addresses (OQ-28; Laundry Room: 'Bashundhara R/A').
- `settings.slip_width_mm`: 58 or 80, default 58; printed slip width (OQ-05).
- `settings.banner_paths`: up to 5 landing page banner images on the public disk, in order (OQ-106, CR-14).
- `settings.map_url`: a map link (https) shown on the landing page; empty = no map (OQ-106, CR-14).
- `settings.how_steps`: the owner's "How it works" texts, 3 entries of `{bn, en}`, each up to 200 characters; empty = the standard text (OQ-127, CR-30).
- `host`: the shop's web address for the customer app (subdomain or own domain, unique, OQ-78, CR-11).

### User (staff)
`shop_id, name, phone (unique across all shops, CR-03), password_hash, role ('owner'|'counter'|'delivery'), is_active, locale`
- Staff log in with phone + password and no shop choice, so the phone identifies the shop. Phone stored normalized as `01XXXXXXXXX` (OQ-16).

### Customer
`shop_id, name?, phone? (unique per shop when present), note?, created_via ('app'|'staff'), pin_hash?`
- Has many `CustomerAddress`, `Order`. Login only when phone present: phone + 4-digit PIN (`pin_hash`, null until set; OQ-107), or a code over WhatsApp when that login is on; then a session on the shop's address (OQ-77, OQ-78, CR-11).

### Offer
`shop_id, title_en, title_bn?, body_en?, body_bn?, details_en?, details_bn? (text, up to 2000, OQ-129), image_path, ends_on? (date), is_active, sort`
- Shown on the landing page hero while active and not past `ends_on` (shop calendar), up to 5 by `sort` (OQ-110).

### CustomerOtp
`phone, code_hash, expires_at, attempts, used_at?` — one login code (OQ-77). A new code for the phone ends the old one. Not tied to a customer: the customer is found or made when the code is right (OQ-79).

### CustomerAddress
`customer_id, floor?, house, road?, block?, area (default from `shop.settings.default_area`, OQ-28), landmark?, note?, is_default`

### Category
`name_en, name_bn?, sort, is_active`

### Service
`name_en, name_bn?, sort, is_active, skips_washing (bool, default false; ironing-only services, OQ-88, CR-12), express_extra_tk? (extra taka a piece for Express; empty = no express, OQ-101, CR-13)`

### Item
`category_id, name_en, name_bn?, unit ('piece'|'kuchi'|'sqft'|'set'), sort, is_active`

- `name_bn` is optional for Category, Service and Item; the UI falls back to `name_en` (CR-04). Nothing is deleted; `is_active = false` hides it.

### ItemPrice
`item_id, service_id, price_tk` — unique (`item_id`, `service_id`). No row = service not offered for that item.

### TimeSlot
`label_en, label_bn, start_time, end_time, sort, is_active`

### PickupRequest
`customer_id, address_id, slot_id?, requested_date, note?, estimate (json: [{item_id, service_id, item_name_en, item_name_bn, service_name_en, service_name_bn, qty, price_tk}] — names and price copied when asked, so later price or name changes do not alter it; never the bill, BR-08, OQ-80), source ('app'|'phone'|'whatsapp'|'walkin'), status (see 06), order_id? (set when counted; the washing order when the count split, OQ-89), delivery_date? (estimate, OQ-91, CR-12; the customer picks it in the app, a date before the normal date is express, OQ-105)`

### Order
`token_series (W|I, OQ-113), token (int, unique per shop and series), customer_id, address_id, delivery_address_id (first = address_id; changeable until delivered, OQ-104, CR-13), pickup_request_id?, status (see 06), is_urgent (old orders, CR-13), is_express (OQ-101, OQ-105), due_date, normal_due_date? (BR-16 date for this order; a due date before it is express, OQ-105), note?, damage_note?, subtotal_tk, urgent_tk (old orders), express_tk (BR-05, CR-13), delivery_charge_tk, discount_tk, total_tk, paid_tk, due_tk (= total − paid), payment_status ('unpaid'|'partial'|'paid'), counted_by (user), counted_at, counted_where ('home'|'shop')`
- One count with washing and iron-only lines is saved as two orders (two tokens, OQ-89, CR-12); a home count links the pickup to the washing order.

### OrderLine
`order_id, item_id, service_id, unit, qty_home (int|decimal for sqft), qty_shop?, unit_price_tk (copied at save), line_total_tk, express_extra_tk? (the service's express amount, copied at save, OQ-105)`
- Price is **copied** into the line; later price changes never change old orders.
- Billed count = `qty_shop` when set (shop check or the owner's final count, OQ-68, OQ-69), else `qty_home` (CR-09).

### Task (pickup or delivery job)
`type ('pickup'|'delivery'), pickup_request_id? | order_id?, assigned_to (user), scheduled_date, slot_id?, status ('assigned'|'done'|'failed'|'cancelled', see 06 §5), fail_reason? ('not_home'|'phone_off'|'wrong_address'|'other'), fail_note?, done_at?`

### Handover
`order_id, task_id, receiver_type ('customer'|'guard'|'neighbour'|'family'), receiver_name?, qty_handed, photo_path?, at`

### Payment
`order_id? (null for old-due collection), customer_id, method ('cash'|'bkash'|'nagad'|'bank'), kind ('advance'|'at_delivery'|'due_collection'), amount_tk, status ('received'|'pending'|'cancelled'), collected_by (user)?, bkash_ref?, confirmed_by?, confirmed_at?`

### PaymentAllocation (CR-08)
`payment_id, order_id, amount_tk` — how a received old-due payment (`order_id` empty) is spread over orders, oldest first (OQ-52, OQ-61). An order's paid amount = its own received payments + its allocations.

### Refund (CR-10)
`order_id, customer_id, payment_id?, method ('cash'|'bkash'|'nagad'|'bank'), amount_tk, reason?, refunded_by (user, owner), refunded_at` — money given back when an order is cancelled (OQ-75). The owner's money: not part of any hand-in (OQ-58); shown on day-end as "Refunded today".

### CashSettlement (day-end)
`user_id (delivery man or counter), date, since? (previous hand-in time), expected_tk, handed_tk, difference_tk, note?, received_by (owner)` — several a day (OQ-54, OQ-58).

### PushSubscription (CR-09)
`user_id?, customer_id?, audience (staff | customer), endpoint (unique per shop and audience), p256dh, auth, user_agent?` — one per device that turned notifications on (REQ-NT-01, OQ-70): a staff member's, or a customer's in the customer app (OQ-96). A phone used for both has one row for each; each goes to whoever of that kind saved it last. Removed when the push service says it is gone, or on logout.

### OrderEvent (history)
`order_id, from_status, to_status, by_user?, by_customer?, at, data (json)` — append-only.

### AuditLog
`actor_type, actor_id, action, subject_type, subject_id, before (json), after (json), at, ip` — append-only.

## Key relations

```
Shop 1─* User, Customer, Category, Service, Item, Order, …
Customer 1─* CustomerAddress, PickupRequest, Order, Payment
PickupRequest 0..1─1 Order
Order 1─* OrderLine, Task, Handover, Payment, OrderEvent
Item *─* Service through ItemPrice
```

## Indexes (minimum)
- `orders (shop_id, status, due_date)`, `orders (shop_id, token_series, token)` unique
- `tasks (shop_id, assigned_to, scheduled_date, status)`
- `payments (shop_id, status, method)`
- `customers (shop_id, phone)`; `customer_addresses (house, road, block)`
