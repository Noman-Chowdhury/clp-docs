# 06 — State transitions

Status: Draft v0.1 · 10 Dec 2026

Any transition **not** listed is forbidden and must return HTTP 409. Every allowed transition writes an `OrderEvent`. Tests must cover every allowed pair and a representative set of forbidden ones (see `clp/.claude/rules/testing.md`).

Roles: O owner · C counter · D delivery man (assigned) · U customer · S system.

## 1. PickupRequest

| From | To | Who | Condition |
|---|---|---|---|
| — | `requested` | U, O, C, D (his own, OQ-115) | Address required |
| `requested` | `assigned` | O, C, D (only to himself, OQ-115, OQ-117) | Delivery man chosen (creates pickup Task) |
| `assigned` | `assigned` | O, C | Reassign |
| `assigned` | `requested` | D (assignee) | He gives it up (OQ-117) |
| `assigned` | `converted` | D, O, C | Clothes counted → Order created |
| `requested`, `assigned` | `cancelled` | U (own, before converted), O, C | Reason required for O/C |

## 2. Order

| From | To | Who | Condition |
|---|---|---|---|
| — | `picked_up` | D, O, C | Counted at home (has ≥ 1 line) |
| — | `received` | O, C | Walk-in: counted at shop |
| `picked_up` | `received` | C, O | Shop count = home count on every line |
| `picked_up` | `count_mismatch` | S | Any line differs (BR-09) |
| `count_mismatch` | `received` | O | Owner accepts shop count (lines updated, audit) |
| `received` | `washing` | C, O, D | Not for an iron-only order (OQ-88) |
| `received` | `ironing` | C, O, D | Iron-only orders skip washing |
| `washing` | `ironing` | C, O, D | — |
| `ironing` | `ready` | C, O, D | Notify customer (NT-02) |
| `washing` | `ready` | C, O, D | Service needs no ironing |
| `washing` | `received` | C, O, D | One step back (OQ-120) |
| `ironing` | `washing` | C, O, D | One step back; an iron-only order goes to `received` (OQ-120) |
| `ready` | `ironing` | C, O, D | One step back; no open delivery task (OQ-120) |
| `ready` | `out_for_delivery` | O, C, D (takes it himself, OQ-117) | Delivery Task assigned |
| `out_for_delivery` | `delivered` | D | Handover + payment choice (BR-11) |
| `out_for_delivery` | `ready` | D, O | Failed delivery, reason required; or D gives it up (OQ-117) |
| `ready` | `delivered` | C, O | Collected at shop (Handover type customer) |
| `picked_up`, `received` | `cancelled` | O | Reason required; money refunded or released (OQ-74, OQ-75) |

`delivered` is final for the clothes. Money is tracked separately (payment status), so an order can be `delivered` and `unpaid`.

## 3. Order payment status (derived)

| State | When |
|---|---|
| `unpaid` | received payments = 0 |
| `partial` | 0 < received < total |
| `paid` | received ≥ total |

A `pending` bKash payment does not count as received until confirmed.

## 4. Payment

| From | To | Who | Condition |
|---|---|---|---|
| — | `received` | D, O, C | Cash, or owner-recorded bKash/Nagad/bank |
| — | `pending` | D, O, C | "bKash later" at delivery |
| `pending` | `received` | O | bKash reference entered |
| `pending` | `cancelled` | O | Not received; becomes due |

## 5. Task (pickup / delivery)

| From | To | Who | Condition |
|---|---|---|---|
| — | `assigned` | O, C, D (to himself, OQ-115, OQ-117) | — |
| `assigned` | `assigned` | O, C | Reassign (old assignee notified) |
| `assigned` | `done` | D (assignee) | Pickup: order saved. Delivery: order delivered |
| `assigned` | `failed` | D (assignee) | Reason required |
| `failed` | `assigned` | O, C, D (takes a failed delivery, OQ-117) | Reschedule |
| `cancelled` | `assigned` | O, C, D (to himself) | Work that was given up is taken again (OQ-117) |
| `assigned`, `failed` | `cancelled` | O, C, U (with the pickup), D (gives up his own, OQ-117) | Pickup task, when its pickup is cancelled (CR-10); a customer only with their own pickup (OQ-80) |

## Open
- Partial delivery (some lines ready, some not) — OQ-01.
