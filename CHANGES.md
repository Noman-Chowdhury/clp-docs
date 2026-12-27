# Changes

Requirements will change (client feedback, pilot). That is expected. Every change follows the same path so docs, code and tests stay in step.

## Flow

1. **Write a CR** below: what, why, who asked, date.
2. **Update the docs** it touches (requirements, rules, states, roles, screens). Mark removed items `Removed (CR-nn)`; never reuse IDs.
3. **Update `09_rtm.md`** rows for the affected requirements (status → Changed).
4. **Implement with the normal flow** in `clp` (implement → tests → code-reviewer → PR). The PR names the CR.
5. **Demo to the client**, then mark the CR Done.

Small wording or UI-only changes: a one-line CR is enough.

## Log

| CR | Date | Change | Asked by | Docs touched | Status |
|---|---|---|---|---|---|
| CR-01 | 10 Dec 2026 | Customer can list clothes and quantities when asking for pickup (estimate only) | Noman | 01 (REQ-PK-02), 02 (SCR-21), 05 (BR-08) | In docs |
| CR-02 | 10 Dec 2026 | Order/count screen shows whose order it is (customer card) | Noman | 01 (REQ-OR-02), 02 (SCR-02) | In docs |
| CR-03 | 10 Dec 2026 | Staff phone is unique across all shops (was per shop), so phone + password login finds the shop without a shop choice | Noman | 03 (User), open-questions (OQ-11..17) | In docs |
| CR-04 | 10 Dec 2026 | Bangla names (`name_bn`) optional for category, service and item; UI falls back to English (client price list is English only) | Noman | 03 (Category, Service, Item), open-questions (OQ-19..21) | In docs |
| CR-05 | 10 Dec 2026 | New shop setting "default area" (`settings.default_area`), pre-fills Area on new addresses | Noman | 03 (Shop, CustomerAddress), open-questions (OQ-28) | In docs |
| CR-06 | 10 Dec 2026 | New shop setting "slip width" (`settings.slip_width_mm`, 58 or 80 mm); work board gets a "New" tab; Washing cards can skip ironing | Noman | 02 (SCR-05), 03 (Shop), open-questions (OQ-05, OQ-31, OQ-32) | In docs |
| CR-07 | 10 Dec 2026 | Offline queue for delivery-man actions moves to its own slice (REQ-SY); delivery and payment ship online only. Part cash at delivery (rest due). Counter's shop cash is settled like a delivery man's. Task gets `fail_note`; Payment status adds `cancelled` | Noman | 03 (Task, Payment), open-questions (OQ-39..42), clp `.claude/rules/coding.md` note | In docs |
| CR-08 | 11 Dec 2026 | Old-due payments are spread over orders through a new `PaymentAllocation` entity. The delivery man may collect old due (cash) from his own tasks' customers. `CashSettlement` covers counters too and records `since` (previous hand-in); several hand-ins a day | Noman | 03 (Payment, PaymentAllocation, CashSettlement), 07 (collect old due, day-end), open-questions (OQ-52..61) | In docs |
| CR-09 | 11 Dec 2026 | Pickups made by staff, home count, shop check and push: an order line's billed count is `qty_shop` when set, else `qty_home`; new `PushSubscription` entity; `Task` gets `pickup_request_id` and `slot_id` (pickup tasks); `PickupRequest.order_id` set when counted; delivery men may mark a pickup task failed | Noman | 03 (OrderLine, Task, PushSubscription), 07 (pickup fail, notifications), open-questions (OQ-08, OQ-64..70) | In docs |
| CR-10 | 11 Dec 2026 | Order edit and cancel: new `Refund` entity (money given back when an order is cancelled, OQ-75); `Task` gets status `cancelled` (a pickup's task when the pickup is cancelled); owner may edit an order in any status except `count_mismatch` and `cancelled`, including after delivery (OQ-72) | Noman | 03 (Refund, Task), 06 §5, 07 (edit, cancel, refund, find), open-questions (OQ-63, OQ-71..76) | In docs |
| CR-11 | 11 Dec 2026 | Customer app: customers log in with a WhatsApp code (OQ-06) — `Customer` can sign in, new `CustomerOtp` entity; `Shop` gets `host` (its web address, OQ-78); customer pickup requests carry an estimate; owners and counters get a push for a new app request | Noman | 02 (customer login, profile), 03 (Shop, Customer, CustomerOtp), 07 (customer rows), open-questions (OQ-06, OQ-77..82) | In docs |
| CR-12 | 12 Dec 2026 | Iron and washing apart: `Service.skips_washing`; a count with both kinds is saved as two orders with two tokens (OQ-89); `Shop.iron_turnaround_days` and the iron default delivery date (BR-16); `PickupRequest.delivery_date` (staff estimate); owner/counter Today lists all delivery men's tasks | Noman (shop feedback after the staging check) | 02 (SCR-01, SCR-02, SCR-03), 07 (all tasks today), 03 (Service, Shop, PickupRequest, Order), 05 (BR-16), 06 §2, open-questions (OQ-86..91) | In docs |
| CR-13 | 18 Dec 2026 | Shop feedback: Bangla "দোকান" → "আউটলেট" (OQ-102); after a delivery the owner gets a push and the customer gets WhatsApp only when someone else took the clothes (OQ-103); `Order.delivery_address_id`, changeable by staff and customer until delivered (OQ-104); urgent replaced by per-piece Express, `Service.express_extra_tk` (OQ-101, details OQ-105) | Noman (shop) | 01 (REQ-OR-04, REQ-NT-02), 03 (Order, Service), 05 (BR-05), open-questions (OQ-101..105) | In docs |
| CR-14 | 19 Dec 2026 | Public landing page at `/` (SCR-30); staff app moves to `/staff` with redirects from the old paths; price list public; `Shop.settings.banner_paths` (up to 5 images) and `settings.map_url` (OQ-106) | Noman | 02 (SCR-30), 03 (Shop), open-questions (OQ-106) | In docs |
| CR-15 | 20 Dec 2026 | Customer login: phone + 4-digit PIN while the WhatsApp code is on hold (`Customer.pin_hash`, owner resets in admin; OQ-107); staff Profile tab (OQ-108); owner admin Staff page (OQ-109); landing offers slider, `Offer` (OQ-110) | Noman (shop) | 01 (REQ-AU-03), 02 (SCR-10, SCR-13, SCR-14, SCR-19, SCR-30), 03 (Customer, Offer), 07, open-questions (OQ-107..110) | In docs |
| CR-16 | 20 Dec 2026 | Product name shown as "Laundry Room" (not "CLP"), built-in default logo replaced by the owner's upload (OQ-111); price list updated from the client's PDF of 18 Dec (OQ-112) | Noman (shop) | 02 (all headers, admin), open-questions (OQ-111, OQ-112), 09 | In docs |
| CR-17 | 20 Dec 2026 | Two token series: `W00001` washing, `I00001` iron only (`Order.token_series`, `Shop.next_iron_token`; OQ-113) | Noman (shop) | 03 (Order, Shop), 05 (BR-01), open-questions (OQ-113) | In docs |
| CR-18 | 20 Dec 2026 | Owner admin dashboard and drag-and-drop order board (OQ-114) | Noman (shop) | 02 (owner admin), open-questions (OQ-114) | In docs |
| CR-19 | 20 Dec 2026 | Delivery man adds orders (own pickup) and sees "My cash" (OQ-115, OQ-116) | Noman (shop) | 02 (bottom nav), 07, open-questions | In docs |
| CR-20 | 20 Dec 2026 | Delivery men take open pickups and deliveries themselves (OQ-117) | Noman (shop) | 06, 07, open-questions | In docs |
| CR-21 | 21 Dec 2026 | Delivery man: count clothes from "My pickups"; pickup/delivery filter on Today (OQ-118) | Noman (shop) | 02, open-questions | In docs |
| CR-22 | 21 Dec 2026 | "Install the app" card on Today and the customer's Home (OQ-119) | Noman (shop) | 02, open-questions | In docs |
| CR-23 | 25 Dec 2026 | Status moves ask "Sure?", show the current stage, can go one step back, and the delivery man moves status too (OQ-120) | Noman (shop) | 02, 06, 07, open-questions | In docs |
| CR-24 | 25 Dec 2026 | Express is a switch, no longer worked out from the date alone (OQ-121) | Noman (shop) | 02, open-questions | In docs |
| CR-25 | 25 Dec 2026 | Customer pickup estimate: service first, search, one row per item (OQ-122) | Noman (shop) | 02, open-questions | In docs |
| CR-26 | 25 Dec 2026 | Friendlier customer clothes picker (for whom, grouped, plain price) and Express chosen before the date (OQ-123) | Noman (shop) | 02, open-questions | In docs |
| CR-27 | 25 Dec 2026 | Brand colors from the logo (no yellow); refreshed website and Today screen; Express switch hidden when not offered (OQ-124) | Noman (shop) | 02, open-questions | In docs |
| CR-28 | 25 Dec 2026 | Desktop layout for the staff and customer panels (OQ-125) | Noman (shop) | 02, open-questions | In docs |
| CR-29 | 25 Dec 2026 | Landing banners replace the default hero and show whole (OQ-126) | Noman (shop) | 02, open-questions | In docs |
| CR-30 | 25 Dec 2026 | The owner can change the "How it works" texts (OQ-127) | Noman (shop) | 02, open-questions | In docs |
| CR-31 | 25 Dec 2026 | Offer pictures without shade; a page for each offer (OQ-128, OQ-129) | Noman (shop) | 02, 03, 09, open-questions | In docs |
| CR-32 | 25 Dec 2026 | Owner admin in English by default, with a Bangla switch (OQ-130) | Noman (shop) | 02, 09, open-questions | In docs |
| CR-33 | 27 Dec 2026 | Moving logo watermark behind the website and the customer app (OQ-131) | Noman (shop) | 02, 09, open-questions | In docs |
