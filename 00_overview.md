# 00 — Overview

Status: Draft v0.1 · 10 Dec 2026

## Product

A mobile-first system that replaces the receive slip, the cash khata and WhatsApp/phone task lists of a laundry shop with one system. Orders, clothes counts, delivery hand-overs and money are recorded at every step.

First client: **Laundry Room**, Bashundhara R/A, Dhaka. Built for one shop first, **SaaS-ready** (many shops later without a rewrite, see `adr/ADR-001`).

## How the client's shop works today

- All work in-house (wash, dry clean, iron). No outside vendor.
- Most clothes are picked up from and delivered to customers' homes. Pickup and delivery are free.
- 1–5 delivery men. Work is given to them over WhatsApp or phone.
- Clothes are counted at the customer's home **or** at the shop, depending on the situation.
- A paper receive slip: token number (pre-printed sequence), date, address (Floor / House / Road / Block), item, qty, price, total. Name and mobile are often blank.
- Delivery man collects cash; at day-end the slips are copied into a khata.
- If the customer is not home, clothes are left with the guard or a neighbour; payment then comes later by bKash. The customer calls; the owner checks bKash immediately.
- Price list: 3 categories (Household, Men, Women) × 4 services (Laundry Wash, Dry Clean, Steam Iron, Iron & Hanger). Some items are priced per *kuchi* (curtain) or per sq ft (carpet).

## Users

| Role | Uses it for |
|---|---|
| Owner | Everything: orders, prices, delivery men, money, reports, settings |
| Counter | Taking orders at the shop, checking counts, moving work forward, marking ready |
| Delivery man | Own pickup/delivery list, counting at the home, hand-over, collecting money |
| Customer | Asking for pickup, listing clothes (estimate), tracking an order, seeing the bill |

## Scope by phase

- **Phase 1 (this build):** order, token, pickup/delivery tasks, counting at home and at shop, processing status, hand-over, cash/bKash/due, day-end settlement, customer pickup request and tracking, one-tap WhatsApp messages, settings (prices, services, staff), Bangla + English.
- **Phase 2:** WhatsApp Business API (auto pickup request by bot, automatic status messages, delivery group).
- **Phase 3:** expenses, monthly profit/loss, packages/offers, Play Store app.
- **Phase 4:** many branches, SaaS onboarding and billing.

## Principles

1. **Nothing hardcoded that a shop would change:** prices, services, items, staff, delivery charge, urgent %, slip format live in settings.
2. **Every hand-over is recorded:** who had the clothes, how many, and where the money went.
3. **Mobile-first, one hand:** delivery men use the app with one hand, on the street, on a weak network.
4. **Offline-tolerant:** a delivery man's actions queue on the phone and sync when the network returns.
5. **Tenant-safe from day one:** every business row carries `shop_id`.

## Glossary

| Term | Meaning |
|---|---|
| Token | The order number on the slip, sequential **per shop** (e.g. #353) |
| Pickup request | A customer's ask to collect clothes; becomes an order once clothes are counted |
| Kuchi | A curtain pleat; curtains are priced per kuchi |
| Hand-over | Giving clothes to someone (customer, guard, neighbour, family) at delivery |
| bKash pending | Customer said they will pay by bKash; owner has not confirmed receipt yet |
| Baki / due | Money owed by a customer |
| Day-end settlement | Comparing what each delivery man should hand in with what he handed in |
