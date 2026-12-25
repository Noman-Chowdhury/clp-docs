# 01 — Requirements (Phase 1)

Status: Draft v0.1 · 10 Dec 2026

Format: `REQ-<area>-<nn>` — story — acceptance criteria. Priority: **M** must (Phase 1), **S** should (Phase 1 if time), **L** later phase.

Areas: AU auth/roles · ST settings · CU customer · PK pickup · OR order · CK count check · PR processing · DL delivery · PY payment · DE day-end · NT notification · RP report · SY system.

## AU — Auth and roles

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-AU-01 | As staff, I log in with phone + password. | Wrong password 5× in 15 min → locked 15 min. Session survives app restart. | M |
| REQ-AU-02 | As owner, I add, disable and set the role of staff. | Roles: Owner, Counter, Delivery man. A disabled user is logged out at next request. | M |
| REQ-AU-03 | As a customer, I log in with my phone number and a one-time code. | Code valid 5 min, 3 tries. New phone → new customer linked to the shop. On hold: phone + 4-digit PIN for now (OQ-107). | M |
| REQ-AU-04 | Everyone sees only their shop's data and only what their role allows. | See `07_role_permission.md`. Cross-shop access returns 404. | M |

## ST — Settings (owner)

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-ST-01 | Manage categories (Household, Men, Women…). | Add, rename, reorder, hide. | M |
| REQ-ST-02 | Manage services (Laundry Wash, Dry Clean, Steam Iron, Iron & Hanger…). | Add, rename, reorder, hide. | M |
| REQ-ST-03 | Manage items and their price per service. | Item × service price; empty = service not offered for that item. Unit: piece, kuchi, sq ft, set. | M |
| REQ-ST-04 | Set delivery charge, urgent surcharge %, default turnaround days. | Defaults: delivery free, urgent 50%, 2 days. **Changed (CR-13):** urgent % → Express amount per service, Express cut-off and ready-by times (OQ-101, OQ-105). | M |
| REQ-ST-05 | Set shop profile: name, address, phone, logo, slip footer text. | Shown on slip and customer app. | M |
| REQ-ST-06 | Set token start number. | Next token continues from it; never reused. | M |

## CU — Customers

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-CU-01 | Find a customer by phone or address. | Search by phone digits or House/Road/Block. | M |
| REQ-CU-02 | Create a customer with only an address. | Name and phone optional. Address: Floor, House, Road, Block, Area, note. | M |
| REQ-CU-03 | See a customer's orders and due. | List newest first; total due shown. | M |
| REQ-CU-04 | A customer can have more than one address. | One marked default. | S |

## PK — Pickup

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-PK-01 | As a customer, I ask for a pickup with address, time slot and note. | Slots from settings. Creates a pickup request. | M |
| REQ-PK-02 | As a customer, I may list clothes and quantities as an estimate. | Shows estimated total; labelled "final after counting". Optional. | M |
| REQ-PK-03 | As owner/counter, I create a pickup for a customer who called or messaged. | Same data as REQ-PK-01. | M |
| REQ-PK-04 | As owner/counter, I assign a pickup to a delivery man. | Delivery man notified (NT). Can reassign. | M |
| REQ-PK-05 | As a delivery man, I see my pickups and deliveries for today. | Sorted by slot; shows address, phone (tap to call), customer's estimate and note. | M |

## OR — Order

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-OR-01 | As a delivery man at the home (or counter at the shop), I count clothes into an order. | Choose category → service → item → qty. Total computed. Token assigned on save. | M |
| REQ-OR-02 | Order shows whose it is. | Customer name/phone if known, address, source (app / call / walk-in), customer's estimate. | M |
| REQ-OR-03 | Record damage or notes per order. | Free text; optional photo. | M |
| REQ-OR-04 | Set delivery date and urgent flag. | Default = today + turnaround days. Urgent adds surcharge (BR-05). **Changed (CR-13):** urgent → Express, per piece (OQ-101, OQ-105). | M |
| REQ-OR-05 | Send the slip to the customer on WhatsApp in one tap, or print it. | Opens WhatsApp with slip text prefilled; print via browser (58/80 mm). | M |
| REQ-OR-06 | Edit an order before processing starts. | After "in process", only owner may edit; every edit logged. | M |
| REQ-OR-07 | Cancel an order with reason. | Only before processing; owner only after pickup. | M |

## CK — Count check at shop

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-CK-01 | As counter, I re-count an order brought by a delivery man. | Per line shop count vs home count. | M |
| REQ-CK-02 | Mismatch is flagged to the owner. | Order goes to `count_mismatch`; owner resolves (accept new count / investigate). | M |

## PR — Processing

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-PR-01 | Move an order through washing → ironing → ready. | One tap per step; board grouped by step; overdue highlighted. | M |
| REQ-PR-02 | Marking ready notifies the customer and puts the order on the delivery list. | See NT. | M |

## DL — Delivery

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-DL-01 | Assign a ready order to a delivery man (or customer collects at shop). | Delivery man notified. | M |
| REQ-DL-02 | At delivery, record who received: customer, guard, neighbour, family + name. | Required before "delivered". | M |
| REQ-DL-03 | Confirm count handed over. | Count shown; delivery man confirms. | M |
| REQ-DL-04 | Failed delivery: record reason and reschedule. | Reasons: not home, phone off, address wrong, other. | M |
| REQ-DL-05 | Partial delivery (some items not ready). | **Open question OQ-01.** | L |

## PY — Payment

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-PY-01 | Record payment at delivery: cash, bKash later, or due. | Cash → delivery man's cash in hand. bKash later → bKash pending list. Due → customer due. | M |
| REQ-PY-02 | Record advance at order time. | Any method; reduces amount due. | M |
| REQ-PY-03 | Owner confirms a pending bKash payment. | Enter last digits of TrxID or sender number; order becomes paid. | M |
| REQ-PY-04 | Collect a customer's old due later. | Partial allowed. | M |

## DE — Day-end

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-DE-01 | See per delivery man: cash expected vs cash handed in. | Difference highlighted. | M |
| REQ-DE-02 | Owner records cash received from a delivery man. | Settlement saved with difference and note. | M |
| REQ-DE-03 | See today: orders, delivered, cash, bKash pending, total due. | One screen. | M |

## NT — Notifications

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-NT-01 | Delivery man gets a push notification for a new or changed task. | Web Push on the PWA. | M |
| REQ-NT-02 | One-tap WhatsApp message to customer: slip, ready, delivered (with who received). | Opens WhatsApp (wa.me) with text prefilled. No API in Phase 1. **Changed (CR-13):** "delivered" only when someone other than the customer took the clothes; the owner gets a push for every delivery (OQ-103). | M |
| REQ-NT-03 | Automatic WhatsApp messages and bot pickup. | Phase 2. | L |

## RP — Reports

| ID | Story | Acceptance | P |
|---|---|---|---|
| REQ-RP-01 | Orders and collection by day and date range. | Filter by delivery man, service. | S |
| REQ-RP-02 | Customer due list. | Sorted by amount/oldest. | M |

## SY — System qualities

| ID | Requirement | P |
|---|---|---|
| REQ-SY-01 | Bangla and English UI, switchable per user (the owner admin: per browser, English first, OQ-130). | M |
| REQ-SY-02 | PWA installable; delivery man actions work offline and sync later. | M |
| REQ-SY-03 | Every state change and money action is audit-logged (who, when, before/after). | M |
| REQ-SY-04 | Main screens interactive in < 2.5 s on a mid-range Android over 4G; taps respond < 100 ms (optimistic UI). | M |
| REQ-SY-05 | Daily database backup, kept 14 days. | M |
| REQ-SY-06 | Times shown in Asia/Dhaka; money in whole taka. | M |
