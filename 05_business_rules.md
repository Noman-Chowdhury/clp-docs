# 05 — Business rules

Status: Draft v0.1 · 10 Dec 2026

| ID | Rule |
|---|---|
| BR-01 | **Token** is assigned when an order is first saved, in one of two series (OQ-113): washing orders `W00001`… from `shop.next_token`, iron-only orders `I00001`… from `shop.next_iron_token`. The number is incremented in the same DB transaction (row lock). Tokens are never reused, even if the order is cancelled. |
| BR-02 | **Line price** = `ItemPrice(item, service).price_tk`, copied into the line at save. Line total = qty × unit price, rounded to whole taka. |
| BR-03 | An item × service with no `ItemPrice` row cannot be ordered (on the price list shown as "**" or "–"). |
| BR-04 | Units: piece and set are whole numbers; kuchi whole numbers; sq ft may have one decimal. |
| BR-05 | **Urgent** adds `subtotal × urgent_percent / 100`, rounded up to whole taka. **Changed (CR-13):** urgent is replaced by Express, `express_extra_tk` of the line's service × billed pieces (OQ-101, OQ-105); orders saved before keep their urgent amount. Pieces: `piece`/`set` lines their billed quantity, a `sqft` or `kuchi` line 1; a service with no express amount adds 0 (OQ-105). |
| BR-06 | **Delivery charge** from settings (Laundry Room: 0). |
| BR-07 | `total = subtotal + urgent + delivery_charge − discount`; `due = total − sum(received payments)`. |
| BR-08 | A customer's **estimate** (pickup request) never becomes the bill. The bill is made from the count. |
| BR-09 | **Count at shop:** if any line's shop count ≠ home count, order → `count_mismatch` and the owner is notified. Processing cannot start until the owner resolves it. |
| BR-10 | Only the owner may edit lines after the order leaves `received` (in process or later). Every edit writes an `AuditLog` row. |
| BR-11 | **Delivered** requires a `Handover` (receiver type, name unless type = customer, qty handed) and a payment choice. |
| BR-12 | **Cash at delivery** adds to the delivery man's cash in hand for that day. |
| BR-13 | **bKash later** creates a `Payment` with status `pending`; the order is not paid until the owner confirms it. |
| BR-14 | **Due** keeps `due_tk` on the order and the customer's total due. |
| BR-15 | **Day-end expected cash** for a delivery man = sum of cash payments he collected that day. Difference = handed − expected; any non-zero difference needs a note. |
| BR-16 | Default due date = order date + `turnaround_days` (+ `iron_turnaround_days` for an iron-only order, OQ-88, OQ-90, CR-12); urgent = next day. **Changed (CR-13):** a date before the default is Express; earliest = washing next day, iron the same day when counted by `express_cutoff` (else next day) (OQ-105). |
| BR-17 | A delivery man sees only tasks assigned to him and only today's and overdue ones. |
| BR-18 | A customer sees only their own orders and pickup requests. |
| BR-19 | Every row read or written is scoped to the current `shop_id`; there is no API that lists across shops. |
| BR-20 | Times: stored UTC, business day boundaries in Asia/Dhaka (day-end = local calendar day). |
