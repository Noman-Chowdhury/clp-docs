# Open questions

Agents must not guess these. Each answer becomes a doc change (see `CHANGES.md`).

| ID | Question | Ask | Blocks |
|---|---|---|---|
| OQ-01 | Partial delivery: if some items are ready and some not, deliver part? Charge for the second trip? | Client | REQ-DL-05 |
| OQ-02 | On the price list, does "**" mean "not offered" or "price on request"? "–"? | Client | BR-03 |
| OQ-03 | Curtains: confirm price per kuchi (slip "36x30" = 36 kuchi × 30 tk?) | Client | BR-04, item units |
| OQ-04 | Lost or damaged clothes: what compensation rule? | Client | Handover / claims (later) |
| OQ-05 | Slip: thermal print at the shop, WhatsApp only, or both? Printer model? | **Decided** (Noman, 10 Dec 2026): both. Print through the browser; paper width is a shop setting (`settings.slip_width_mm`: 58 or 80, default 58). Printer model not needed. | REQ-OR-05 |
| OQ-06 | Customer login by SMS OTP needs an SMS gateway (cost per SMS). Use OTP over WhatsApp later, or SMS now? Which provider? | Noman + client | REQ-AU-03 |
| OQ-07 | Do all delivery men have Android phones with data? | Client | REQ-NT-01, REQ-SY-02 |
| OQ-08 | Time slots for pickup (e.g. 9–12, 4–7)? | Client | TimeSlot seed |
| OQ-09 | Unclaimed orders: how long kept, any storage charge? | Client | Later |
| OQ-10 | Final hosting after build (stay on Noman's cPanel or client's own)? | Client | Deploy |
| OQ-11 | Login lockout (REQ-AU-01): what is the counter keyed on? | **Decided** (Noman, 10 Dec 2026): per account (normalized phone). 5 failures in 15 min → locked 15 min. Plus a per-IP limit of 20 login requests/min. | REQ-AU-01 |
| OQ-12 | Where does staff management (REQ-AU-02) live first? | **Decided** (Noman, 10 Dec 2026): API only in Slice 0; SCR-10 UI later, once designed. | REQ-AU-02, SCR-10 |
| OQ-13 | May the owner disable or demote themselves? | **Decided** (Noman, 10 Dec 2026): no → 422. | REQ-AU-02 |
| OQ-14 | Can a disabled staff member be re-enabled? | **Decided** (Noman, 10 Dec 2026): yes, disable is a toggle. | REQ-AU-02 |
| OQ-15 | How does new staff get a password? | **Decided** (Noman, 10 Dec 2026): owner sets it (min 8 chars) and tells them. Owner can reset it; a reset, role change or disable logs that user out. | REQ-AU-02 |
| OQ-16 | Phone format for login and storage? | **Decided** (Noman, 10 Dec 2026): Bangladesh mobile `01[3-9]XXXXXXXX`; `+880`/`880` prefix accepted and normalized to 11 digits. | REQ-AU-01, REQ-CU-* |
| OQ-17 | Login screen design (not on canvas) and session length ("survives app restart")? | **Decided** (Noman, 10 Dec 2026): login uses the Main artboard's colours and type (no separate canvas artboard); session 30 days, renewed on use. | REQ-AU-01 |
| OQ-18 | PHP 8.6 or 8.5? (ADR-002 allows 8.5) | **Decided** (Noman, 10 Dec 2026): PHP 8.5 everywhere (Docker, CI, cPanel) for now. No coverage driver (pcov, Xdebug) compiles on 8.6 yet, and the 80% coverage gate needs one. Revisit when pcov supports 8.6. | Docker, CI, deploy |
| OQ-19 | REQ-ST-06: what may the owner set the token start to? | **Decided** (Noman, 10 Dec 2026): any whole number ≥ 1 that is greater than the highest token already used on an order. So tokens are never reused (BR-01). | REQ-ST-06, BR-01 |
| OQ-20 | Time slots are on SCR-12 but not in REQ-ST-01..06. Build now? | **Decided** (Noman, 10 Dec 2026): no; slots ship with the pickup slice (REQ-PK-01) once OQ-08 is answered. | SCR-12, OQ-08 |
| OQ-21 | Limits for settings and prices? | **Decided** (Noman, 10 Dec 2026): price 1–99,999 tk; urgent 0–200 %; delivery charge 0–9,999 tk; turnaround 0–30 days; names ≤ 100 chars; slip footer ≤ 500 chars; logo PNG/JPG/WebP ≤ 1 MB. | REQ-ST-03..05 |
| OQ-22 | Walk-in order: how does the counter pick or create the customer? SCR-09 is not on the canvas. | **Decided** (Noman, 10 Dec 2026): a simple "Customer" step before SCR-02 in the Main artboard's colours and type: search by phone digits or House/Road/Block, pick a result or add a new customer; pick or add an address. Canvas artboard later. | REQ-CU-01, REQ-CU-02, REQ-OR-01 |
| OQ-23 | Does a walk-in customer who collects at the shop need an address? | **Decided** (Noman, 10 Dec 2026): yes, every order has an address (03). Only House is required. | REQ-CU-02, REQ-OR-01 |
| OQ-24 | Delivery charge on walk-in orders? Who sets `discount_tk`? | **Decided** (Noman, 10 Dec 2026): every order gets the shop's delivery charge (BR-06). `discount_tk` is stored as 0 and has no input until a discount requirement exists. | BR-06, BR-07, REQ-OR-01 |
| OQ-25 | REQ-OR-03 damage photo in the walk-in slice? | **Decided** (Noman, 10 Dec 2026): text only now; photo upload ships with the delivery-man counting slice. | REQ-OR-03 |
| OQ-26 | Customer search rules? | **Decided** (Noman, 10 Dec 2026): phone digits match anywhere in the stored number, 3+ digits; House, Road, Block each match exactly (case-insensitive), any may be empty; at least one search value; max 20 results, newest first. | REQ-CU-01 |
| OQ-27 | Quantity limits and sq ft rounding? | **Decided** (Noman, 10 Dec 2026): piece, kuchi, set: whole numbers 1–999; sq ft: 0.1–9,999.9 (one decimal, BR-04). Line total for sq ft rounded half up to whole taka (BR-02 says "rounded"). Max 100 lines per order. | BR-02, BR-04, REQ-OR-01 |
| OQ-28 | Address "area" default ('Bashundhara R/A' in 03) is shop-specific. Where does it come from? | **Decided** (Noman, 10 Dec 2026): a shop setting "default area" (owner admin), seeded as "Bashundhara R/A" for Laundry Room; the new-customer form pre-fills it. | REQ-CU-02, REQ-ST-05 |
| OQ-29 | How far can the delivery date be set (REQ-OR-04)? | **Decided** (Noman, 10 Dec 2026): today up to 60 days ahead (Asia/Dhaka). Default per BR-16. | REQ-OR-04, BR-16 |
| OQ-30 | 03 Order has both `note` and `damage_note`, but SCR-02 has one "Damage or note" field. Which column does it fill? | **Decided** (Noman, 10 Dec 2026): the SCR-02 field fills `note`; `damage_note` stays empty until the damage-photo slice (OQ-25) adds a separate damage entry. The damage photo is optional, never required to save an order. | REQ-OR-03 |
| OQ-31 | Walk-in orders are saved `received`, but SCR-05 has only Washing · Iron · Ready. Where do they wait? | **Decided** (Noman, 10 Dec 2026): a fourth tab "New" (received). A New card has "Start washing" and "Iron only" (06: iron-only skips washing). | REQ-PR-01 |
| OQ-32 | 06 allows `washing → ready` when the service needs no ironing, but services have no such flag. How is ironing skipped? | **Decided** (Noman, 10 Dec 2026): Washing cards show "Send to iron" (main) and a smaller "Ready, no iron". No catalog flag. | REQ-PR-01 |
| OQ-33 | Send slip / ready message on WhatsApp when the customer has no phone? | **Decided** (Noman, 10 Dec 2026): open WhatsApp with the text and no number (`wa.me/?text=`); the counter picks the chat. | REQ-OR-05, REQ-NT-02 |
| OQ-34 | What does the slip say? | **Decided** (Noman, 10 Dec 2026): shop name and phone, token, date, address, each line `item (service) qty × price = total`, urgent charge and delivery charge when > 0, total, delivery date, note, slip footer. Shop's default language, Latin digits. Same text for WhatsApp and print. | REQ-OR-05 |
| OQ-35 | What does the "ready" WhatsApp message say, and is it sent automatically? | **Decided** (Noman, 10 Dec 2026): "{shop}: order #{token} is ready. Total {total} tk." in the shop's default language. Sent by one tap on a Ready card (Phase 1 has no API, REQ-NT-02); never automatic. | REQ-PR-02, REQ-NT-02 |
| OQ-36 | "Overdue highlighted" (REQ-PR-01): which delivery dates are red? | **Decided** (Noman, 10 Dec 2026): before today = "Late", today = "Today", tomorrow = "Tomorrow" (canvas shows "Kal delivery" red), all red; later dates grey with the weekday. Shop timezone. | REQ-PR-01 |
| OQ-37 | Work board order and undo? | **Decided** (Noman, 10 Dec 2026): each tab sorted by delivery date, then token; 50 per page. No undo of a step: 06 has no backward transition. | REQ-PR-01 |
| OQ-38 | How do owner and counter reach the work board? | **Decided** (Noman, 10 Dec 2026): their bottom nav is Today · New order · Work · Profile ("My cash" stays for the delivery man). | REQ-PR-01, SCR-05 |
