# Open questions

Agents must not guess these. Each answer becomes a doc change (see `CHANGES.md`).

| ID | Question | Ask | Blocks |
|---|---|---|---|
| OQ-01 | Partial delivery: if some items are ready and some not, deliver part? Charge for the second trip? | Client | REQ-DL-05 |
| OQ-02 | On the price list, does "**" mean "not offered" or "price on request"? "–"? | Client | BR-03 |
| OQ-03 | Curtains: confirm price per kuchi (slip "36x30" = 36 kuchi × 30 tk?) | Client | BR-04, item units |
| OQ-04 | Lost or damaged clothes: what compensation rule? | Client | Handover / claims (later) |
| OQ-05 | Slip: thermal print at the shop, WhatsApp only, or both? Printer model? | Client | REQ-OR-05 |
| OQ-06 | Customer login by SMS OTP needs an SMS gateway (cost per SMS). Use OTP over WhatsApp later, or SMS now? Which provider? | Noman + client | REQ-AU-03 |
| OQ-07 | Do all delivery men have Android phones with data? | Client | REQ-NT-01, REQ-SY-02 |
| OQ-08 | Time slots for pickup (e.g. 9–12, 4–7)? | Client | TimeSlot seed |
| OQ-09 | Unclaimed orders: how long kept, any storage charge? | Client | Later |
| OQ-10 | Final hosting after build (stay on Noman's cPanel or client's own)? | Client | Deploy |
