# 09 — Requirements traceability (RTM)

Status: Draft v0.1 · 10 Dec 2026

Filled in as work proceeds. The code reviewer checks that every requirement touched by a PR has its row updated. API and test IDs are added when they exist.

| Req | Screen | Rules / States | API | Tests | Status |
|---|---|---|---|---|---|
| REQ-AU-01 | Login (OQ-17) | OQ-11, OQ-16, CR-03 | `POST /api/v1/auth/login`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me` | back `tests/Feature/Auth/LoginTest.php`, `tests/Feature/Auth/LoginLockoutTest.php`, `tests/Unit/Auth/PhoneNumberTest.php`, `tests/Feature/Shop/BelongsToShopTest.php`; front `src/features/auth/LoginScreen.test.tsx`, `src/features/today/TodayScreen.test.tsx`, `src/App.test.tsx`; e2e `e2e/tests/auth.spec.ts` | In review |
| REQ-AU-02 | SCR-10 (API only, OQ-12) | 07 "Staff", OQ-13..15 | `GET/POST /api/v1/staff`, `PATCH /api/v1/staff/{id}/role`, `PATCH /api/v1/staff/{id}/active`, `PUT /api/v1/staff/{id}/password` | back `tests/Feature/Auth/StaffTest.php`, `tests/Feature/Auth/ActiveUserTest.php`, `tests/Feature/Shop/SetupTest.php` | In review |
| REQ-AU-03 | Customer login | — | | | Not started (OQ-06) |
| REQ-AU-04 | all | BR-17..19, 07 | | | Not started |
| REQ-ST-01..06 | SCR-11, SCR-12 (Filament `/admin`) | BR-01, BR-03, BR-04, CR-04, OQ-19..21 | `GET /api/v1/price-list`; settings via Filament | back `tests/Feature/Catalog/*` (PriceList, SetItemPrices, ImportPriceList, CatalogPolicy), `tests/Feature/Shop/ShopSettingsTest.php`, `tests/Feature/Shop/TokenStartTest.php`, `tests/Feature/Admin/*` (AdminAccess, AdminLogin, CatalogAdmin, ShopSettingsPage), `tests/Unit/Catalog/UnitTest.php`. ST-06 "highest used token" is 0 until orders exist; REQ-OR-01 must replace `TokenSequence::highestUsed()` | In review |
| REQ-CU-01..03 | SCR-09, SCR-02 | — | | | Not started |
| REQ-PK-01..02 | SCR-21 | 06 §1, BR-08 | | | Not started |
| REQ-PK-03..04 | SCR-08 | 06 §1, §5 | | | Not started |
| REQ-PK-05 | SCR-01 | BR-17 | | | Not started |
| REQ-OR-01..04 | SCR-02 | BR-01..07, BR-16, 06 §2 | | | Not started |
| REQ-OR-05 | SCR-03 | — | | | Not started |
| REQ-OR-06..07 | SCR-08 | BR-10, 06 §2 | | | Not started |
| REQ-CK-01..02 | SCR-04 | BR-09, 06 §2 | | | Not started |
| REQ-PR-01..02 | SCR-05 | 06 §2 | | | Not started |
| REQ-DL-01..04 | SCR-06 | BR-11, 06 §2, §5 | | | Not started |
| REQ-PY-01..04 | SCR-06, SCR-07 | BR-12..14, 06 §3, §4 | | | Not started |
| REQ-DE-01..03 | SCR-07 | BR-15, BR-20 | | | Not started |
| REQ-NT-01..02 | SCR-01, 03, 06 | — | | | Not started |
| REQ-RP-02 | SCR-09 | BR-14 | | | Not started |
| REQ-SY-01..06 | all | BR-19, BR-20 | | | Not started |
