# 02 — Basic design (screens)

Status: Draft v0.1 · 10 Dec 2026 · Design canvas: https://claude.ai/artifact/GMW2aT1bhXFjsoc4PF4fJF

All screens are phone-first (390 px wide). Owner screens also work on a laptop.
Canvas artboard names are given in brackets.

## Staff app

### SCR-01 Today's tasks — delivery man [Main]
- Header: date, delivery man name, online/offline dot.
- Every role's Today also shows the "Install the app" card until the app is installed (OQ-119).
- Counters: pickups, deliveries, cash in hand. On the owner's and counter's Today they count all delivery men together (OQ-92).
- Task cards (pickup = blue, delivery = green): address, slot or token, amount due, call button, main action.
- A filter All / Pickups / Deliveries (with the number of each) narrows his tasks and the Open work list (OQ-118).
- Done tasks greyed with result ("Delivered · Guard Karim · Cash 820").
- An open pickup card shows "Delivery around {date}" (or "No delivery date yet") with "Change date": a date from the later of the pickup date and today, up to 60 days ahead; the customer gets a push (OQ-95, OQ-96). The staff Pickups card has the same control.
- A "My pickups" card opens his own Pickups screen: his open pickups on any day, with "Change date" and "Give up"; a pickup due today or earlier also has "Count clothes" and "Failed" (OQ-97, OQ-118).
- Bottom nav: Today, New order, My cash, Profile.
- Delivery man: "New order" = customer, then the pickup form for himself (OQ-115); "My cash" = money collected and not yet handed in, and past hand-ins (OQ-116).
- Reqs: REQ-PK-05, REQ-NT-01.

### SCR-02 Count clothes / new order [OrderNew]
- New order starts by picking the customer, then "Clothes here at the shop" (this screen) or "Send for pickup" (new pickup form, OQ-100).
- Header: title, token (assigned on save, shown as next number).
- Customer card: name · phone (if known), "Old/New", address, source + customer's estimate.
- Category tabs → service chips → item rows with − / + steppers; unit shown for kuchi / sq ft.
- Damage / note field (photo optional).
- Footer: item count, delivery date (pre-filled, changeable on a calendar; Express is a switch, off by default; off = normal date or later, on = the earliest express date or later, up to the day before the normal date, shows "Express · +{x} tk", OQ-105, OQ-121, in place of urgent; two rows, Washing and Iron, when the count will make two orders, OQ-89, OQ-90), total, Save.
- Home count (delivery man): "Deliver to" row, first the pickup address; "Change" picks another of the customer's addresses or adds a new one (OQ-104). Both orders of a split count get it.
- Reqs: REQ-OR-01..04, REQ-PK-02.

### SCR-03 Order saved [OrderDone]
- Confirmation, line items, total, delivery date, payment "at delivery", note. A split count shows both orders (tokens), each with its slip (OQ-89).
- "Deliver to" card: the delivery address with "Change" (owner, counter) until the order is delivered or cancelled: pick another of the customer's addresses or add one (OQ-104).
- Actions: send slip on WhatsApp, print slip, next task.
- Reqs: REQ-OR-05.

### SCR-04 Count check at shop — counter [ShopCheck]
- Orders arriving from delivery men; for each, per-line shop count vs home count.
- Match → "Send to work". Mismatch → flagged, owner informed.
- Reqs: REQ-CK-01, REQ-CK-02.

### SCR-05 Work board — counter [Process]
- Tabs: New · Washing · Ironing · Ready (with counts; New = `received`, OQ-31). Cards: token, lines, note, delivery date (overdue red, OQ-36).
- One main action per card to move to the next step. New: "Start washing" / "Iron only". Washing: "Send to iron" / "Ready, no iron" (OQ-32). Ready: "Send ready message" (WhatsApp, OQ-35).
- Every move first asks "Token {token}: {from} → {to}. Sure?" (OQ-120). Each card shows its current stage (chip plus New → Washing → Ironing → Ready, the current one filled) and "Move back one step" (Washing → New, Ironing → Washing, Ready → Ironing while no delivery task is open). The delivery man also has this board (New, Washing, Ironing).
- Reqs: REQ-PR-01, REQ-PR-02.

### SCR-06 Deliver — delivery man [Delivery]
- Token, delivery address (OQ-104), count, amount. The delivery task card shows the delivery address (a map link, when there is one, uses it too) with "Change" for the assigned delivery man. The ready cards on the work board show it too.
- "Who received": Customer / Guard / Neighbour / Family + name.
- Payment: Cash / bKash later / Due, with what happens next.
- Preview of the WhatsApp message to the customer. Button: Delivered. Secondary: Failed (reason).
- Reqs: REQ-DL-02..04, REQ-PY-01, REQ-NT-02.

### SCR-07 Day-end — owner [DayEnd]
- Tiles: orders today, delivered, cash received, bKash pending.
- Per delivery man: handed in / expected, match or difference.
- bKash pending list with "Received" action.
- Customer due total → due list.
- Reqs: REQ-DE-01..03, REQ-PY-03.

### SCR-08..12 Owner management (not on canvas yet)
- SCR-08 Orders list + search + filters.
- SCR-09 Customers list + detail (orders, due).
- SCR-10 Staff (add, role, disable, reset password) — owner admin page (OQ-109).
- SCR-13 Profile (staff): own name, phone, role; change password; language; logout (OQ-108).
- SCR-14 Offers — owner admin page: picture, title, text, end date, show/hide, order (OQ-110). Customers (owner admin): find by phone, reset PIN (OQ-107). Also a long text in Bangla and English for the offer's own page (OQ-129).
- Owner admin language: English, with an "English / বাংলা" switch in the top bar, remembered per browser (OQ-130).
- Dashboard and order board — owner admin (OQ-114): today's figures, orders per step, late and mismatch orders; drag a card to the next work-board step.
- SCR-11 Price list (category × item × service × unit) — built with Filament.
- SCR-12 Settings (shop profile, delivery charge, turnaround days, Express cut-off and ready-by times (OQ-105), slots, token start, the landing page's banners, map link and "How it works" texts (OQ-127)). Each service has its Express amount a piece (OQ-101).

## Customer app

The customer app is at `/c` on the shop's web address (OQ-78). The staff app is at `/staff` (OQ-106).

### SCR-19 Login (customer)
- Now (OQ-107): phone → "Next" → the 4-digit PIN, or on a phone with no PIN yet "Set a PIN" (typed twice) → Home. "Forgot PIN? Ask the shop" (the owner resets it). Locked for 15 minutes after 5 wrong PINs.
- On hold (OQ-107, setting `CUSTOMER_LOGIN=otp`): phone number → "Send code" → 6-digit code from WhatsApp → Home. Resend after a minute (OQ-77).
- Reqs: REQ-AU-03.

### SCR-20 Home [CustHome]
- "Pickup chai" main action, active orders with progress, past orders, price list, WhatsApp shop.
- The open pickup card shows the date, slot, address, the delivery man coming, the estimate, and "Delivery around {date}" (OQ-93).
- Status words: a pickup with a delivery man and an order out for delivery both show "In progress" ("চলমান", OQ-99).
- An "Install the app" card above it (OQ-119): one tap on Android Chrome, the steps on iPhone Safari, nothing elsewhere or once installed; "Not now" hides it on that phone.
- A "Turn on notifications" card ("Turn on" / "Not now"; "Not now" is remembered on this phone) until the phone has notifications on; hidden when the phone cannot do push or the shop has no push keys (OQ-96).
- Reqs: REQ-PK-01, REQ-CU-03.

### SCR-21 Ask for pickup [CustPickup]
- Address (saved, changeable), day, delivery date on a calendar (normal date pre-filled; an earlier date shows "Express" with each service's extra a piece, and the estimated extra when there is an estimate, OQ-105), optional item estimate: service buttons first ("What should we clean?"), a "for whom" row, a search box, items grouped under Men, Women… with a plain price and steppers, the estimated total in the footer (OQ-122, OQ-123). Express is a switch above the delivery date (OQ-121, OQ-123), and the estimated total ("final after counting"), note. No time slot for now (OQ-98).
- Reqs: REQ-PK-01, REQ-PK-02. Details: OQ-80.

### SCR-22 Track order [CustTrack]
- Timeline: requested → picked up (count, by whom) → checked at shop → in process → ready → delivered.
- The "in process" step reads "Washing and ironing" ("ধোয়া আর আয়রন"); for an iron-only order (OQ-88: every line's service skips washing) it reads "Ironing" ("আয়রন").
- "Deliver to" with "Change" until delivered or cancelled: another of my addresses or a new one (OQ-104).
- Bill lines and total; payment info; WhatsApp shop.
- Reqs: REQ-NT-02, REQ-PY-01.
- Details: OQ-81.

### SCR-23 Profile (customer)
- Name, addresses (add, change, default), language, logout (OQ-82).
- Reqs: REQ-CU-04.

## Landing page

### SCR-30 Landing page (public)
- At `/` on the shop's web address, no login (OQ-106). The staff app is at `/staff`; the customer app at `/c`.
- Looks like a full website, not an app screen (Noman, 19 Dec 2026). Desktop and phone layouts.
- Top bar: shop name and area, links to the sections (desktop), language switch.
- Hero: a headline about the service, a short line, "Request pickup" (→ customer pickup form) and "See prices"; "Free pickup and delivery" when the delivery charge is 0; washing and iron days. When the owner set banner images they replace the hero: the pictures whole in a slider, with the two buttons and the days in a strip under them (OQ-126); else the headline with a drawn picture of clothes. Running offers (OQ-110) make the hero a slider: the hero first, then one slide per offer: the picture whole with no shade, and under it the "till" date, title, text, "Request pickup" and "Details" (OQ-128).
- How it works (3 steps; the owner can change each step's text in admin, OQ-127); pickup times.
- Price list: one category at a time (buttons), as a table of item × service (only the services the category has a price for; "–" where none); a search box finds an item in every category.
- Contact band: address, call, WhatsApp, map link; footer with © and a small "Staff login" link.
- On a phone, "Request pickup" stays at the bottom once the hero's button has scrolled away.
- Language switch bn/EN. Loading skeleton; "Shop not found" for an unknown address.
- Reqs: REQ-CU-03. Details: OQ-106.
- Look (OQ-124): the logo's blues only, no yellow; the hero closes with the logo's water lines.

### SCR-31 Offer page (public)
- At `/offers/{id}` (OQ-129), no login: shop name (home) and language switch; the offer's picture, last day, title, short text and long text; "Request pickup", WhatsApp and phone; back to the website.
- An offer that is hidden, ended or unknown: "This offer is not running any more".
- Loading, error and "Shop not found" as on SCR-30. Reqs: REQ-CU-03.

## Shared UI rules
- Colors come from the shop's logo blues; no yellow or amber anywhere (OQ-124).
- Background of the website and the customer app (OQ-131): a soft sky tint with the shop's logo drifting faintly behind the content; still with reduced motion; none on the staff app.
- From 1024 px wide (OQ-125): staff panel with a side menu, customer panel with a top menu, the screen in a centred column; below that, the phone layout.
- Touch targets ≥ 44 px; primary action bottom, thumb reach.
- Numbers in Latin digits by default (setting for Bangla digits later).
- Loading: skeletons, never blank screens. Actions: optimistic, with undo where safe.
- Offline banner when no network; queued actions show "will sync".
