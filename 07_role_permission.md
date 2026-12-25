# 07 — Role permissions

Status: Draft v0.1 · 10 Dec 2026

✓ allowed · own = only own records / assigned tasks · — denied (API returns 403; other shop's data returns 404).

| Action | Owner | Counter | Delivery man | Customer |
|---|---|---|---|---|
| Log in | ✓ | ✓ | ✓ | ✓ (phone + PIN, OQ-107, or WhatsApp code, OQ-77; on their shop's address, OQ-78) |
| Own profile: password, language (OQ-108) | ✓ | ✓ | ✓ | — |
| View dashboard / day-end | ✓ | — | — | — |
| Settings: shop, charges, slots, token | ✓ | — | — | — |
| Price list: view | ✓ | ✓ | ✓ | ✓ |
| Landing page and price list: view (SCR-30; anyone, no login, OQ-106) | ✓ | ✓ | ✓ | ✓ |
| Price list: edit | ✓ | — | — | — |
| Staff: add / role / disable / reset password (admin, OQ-109) | ✓ | — | — | — |
| Customer: reset PIN (admin, OQ-107) | ✓ | — | — | — |
| Offers: add / change / hide (admin, OQ-110) | ✓ | — | — | — |
| Customer: create / view / search, add address | ✓ | ✓ | ✓ (OQ-115) | own |
| Customer: edit | ✓ | ✓ | — | own (name, addresses) |
| Pickups list: view (OQ-64, OQ-97) | ✓ | ✓ | own pickup tasks | — |
| Pickup request: create | ✓ | ✓ | assigned to himself only (OQ-115) | own |
| Pickup request: assign / reassign | ✓ | ✓ | — | — |
| Open work: see, take, give up (OQ-117) | — | — | ✓ (give up: own) | — |
| Pickup request: cancel | ✓ | ✓ | — | own, before converted (no reason, OQ-80) |
| Pickup task: mark failed (OQ-67) | — | — | own | — |
| Pickup request: change estimated delivery date (OQ-95) | ✓ | ✓ | own pickup tasks, before counted | — |
| Turn on push notifications (OQ-70, OQ-96) | ✓ | ✓ | ✓ | own device |
| Order: create (count) | ✓ | ✓ | own pickup tasks | — |
| Order: view | ✓ | ✓ | own tasks | own |
| Order: find by token, view history (OQ-76) | ✓ | ✓ | — | — |
| Order: edit lines before processing (OQ-71..73) | ✓ | ✓ | own, until shop check | — |
| Order: edit lines after processing starts, incl. after delivery (OQ-72) | ✓ | — | — | — |
| Order: cancel, refund money on it (OQ-74, OQ-75) | ✓ | — | — | — |
| Order: change delivery address, until delivered or cancelled; a new address is saved to the customer (OQ-104) | ✓ | ✓ | at home count and the order he counted until the shop check; orders on his delivery task | own |
| Count check at shop | ✓ | ✓ | — | — |
| Resolve count mismatch | ✓ | — | — | — |
| Move processing status, one step back included (OQ-120) | ✓ | ✓ | ✓ | — |
| Assign delivery | ✓ | ✓ | — | — |
| Deliver (handover) | ✓ | ✓ (at shop) | own tasks | — |
| Record cash / bKash-later / due at delivery | ✓ | ✓ | own tasks | — |
| Confirm bKash pending | ✓ | — | — | — |
| Record advance / collect old due | ✓ | ✓ (bKash, Nagad, bank → pending) | own tasks' customers, cash (CR-08) | — |
| Day-end: record cash received (from delivery men and counters) | ✓ | — | — | — |
| See own cash in hand | ✓ | — | own | — |
| See all delivery men's tasks today (OQ-87, CR-12) | ✓ | ✓ | — | — |
| Customer due screen (orders, due) | ✓ | ✓ | — | own |
| Reports, due list | ✓ | due list only | — | own due |
| Audit log | ✓ | — | — | — |

Implementation: Laravel Policies per model + a `BelongsToShop` global scope. Every row of this table needs a feature test per role (see testing rules).
