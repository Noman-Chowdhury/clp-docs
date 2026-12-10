# ADR-001 — Start with one shop, SaaS-ready

Date: 10 Dec 2026 · Status: Accepted

## Decision
Build for Laundry Room first, but structure the system so many shops can use it later without a rewrite.

## Do now
- `shop_id` on every business table; a `BelongsToShop` global scope sets and filters it.
- Shop settings (prices, services, charges, slip text, token start) in the database, never in code.
- Token sequence per shop.
- A user belongs to a shop; roles are per shop.
- Tenant-boundary tests from the first module.
- File paths include `shop_id`.

## Do later (SaaS phase)
Self sign-up, subscriptions and billing, super-admin panel, subdomains, per-shop limits.

## Why
Adding `shop_id` later means changing every table, query and test plus a data migration. Adding it now costs almost nothing.
