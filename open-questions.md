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
