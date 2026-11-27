# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-27T08:18:09.644748+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11528`
* **In Expiration Window (8h - 168h):** `2953` (Bucket A: `60`, Bucket B: `92`, Bucket C: `2801`)
* **Passed Preliminary Two-Sided Quote Gate:** `300` (A: `9`, B: `31`, C: `260`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `300`
* **Passed Bucket Spread & Depth Gate:** `109` (A: `5`, B: `20`, C: `84`)
* **Passed Strike-vs-Oracle Tail Gate:** `106` (A: `2`, B: `20`, C: `84`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXLOWTNYC-26NOV27-T44`](https://kalshi.com/markets/kxlowtnyc-26nov27) — Will the minimum temperature be <44° on Nov 27, 2026? (43° or below)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `12c` / No Bid `81c` | Spread `7c` | Book Depth `11144` | Expires `35.7h`  
  * **Oracle Proof:** NWS KNYC forecast low (2026-11-27) is 47.0F; strike below 44.0F sits -3.0F into the lower tail.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV3014-T88.49`](https://kalshi.com/markets/kxwti-26nov3014) — Will the WTI crude oil settlement price be above 88.49 USD/Bbl on Nov 30, 2026? (Above $88.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `51873` | Expires `83.2h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXLALIGA2GAME-26NOV29ALMGIJ-GIJ`](https://kalshi.com/markets/kxlaliga2game-26nov29almgij) — Gijon wins (Gijon)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `35863` | Expires `62.7h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXLOWTNYC-26NOV27-T44](https://kalshi.com/markets/kxlowtnyc-26nov27) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 11144 | +21.95% | 35.7h |
| 2 | [KXHIGHCHI-26NOV27-B49.5](https://kalshi.com/markets/kxhighchi-26nov27) | BUCKET_A_WEATHER_ATMOSPHERIC | 9c | 89c | **90c** | **11** (`$9.90`) | 2c | 12974 | +11.11% | 35.7h |
| 3 | [KXWTI-26NOV3014-T88.49](https://kalshi.com/markets/kxwti-26nov3014) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 51873 | +21.95% | 83.2h |
| 4 | [KXJOBLESSCLAIMS-26DEC03-200000](https://kalshi.com/markets/kxjoblessclaims-26dec03) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 29533 | +19.05% | 150.68h |
| 5 | [KXWTI-26NOV3014-T88.99](https://kalshi.com/markets/kxwti-26nov3014) | BUCKET_B_MACRO_ENERGY_COMMODITY | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 14579 | +17.65% | 83.2h |
| 6 | [KXWTI-26NOV2714-T87.99](https://kalshi.com/markets/kxwti-26nov2714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 38295 | +12.36% | 11.2h |
| 7 | [KXWTI-26NOV2714-T88.49](https://kalshi.com/markets/kxwti-26nov2714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 38324 | +6.38% | 11.2h |
| 8 | [KXSEPHORACCD-27NOV26-T38](https://kalshi.com/markets/kxsephoraccd-27nov26) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 80c | **82c** | **12** (`$9.84`) | 10c | 1408 | +21.95% | 164.68h |
| 9 | [KXJOBLESSCLAIMS-26DEC03-205000](https://kalshi.com/markets/kxjoblessclaims-26dec03) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 92c | **93c** | **10** (`$9.30`) | 3c | 10762 | +7.53% | 150.68h |
| 10 | [KXURBNCCD-27NOV26-T2](https://kalshi.com/markets/kxurbnccd-27nov26) | BUCKET_B_MACRO_ENERGY_COMMODITY | 8c | 82c | **83c** | **12** (`$9.96`) | 10c | 1374 | +20.48% | 164.68h |
| 11 | [KXLALIGA2GAME-26NOV29ALMGIJ-GIJ](https://kalshi.com/markets/kxlaliga2game-26nov29almgij) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 35863 | +21.95% | 62.7h |
| 12 | [KXBRASILEIROTOTAL-26NOV29ATLVDG-5](https://kalshi.com/markets/kxbrasileirototal-26nov29atlvdg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 18517 | +19.05% | 66.2h |
| 13 | [KXF1FASTPIT-QATA26-RAC](https://kalshi.com/markets/kxf1fastpit-qata26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 10894 | +20.48% | 61.7h |
| 14 | [KXROML1GAME-26NOV29RAPBOT-BOT](https://kalshi.com/markets/kxroml1game-26nov29rapbot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 24082 | +20.48% | 60.7h |
| 15 | [KXF1FP3FASTLAP-QATA26-RUS](https://kalshi.com/markets/kxf1fp3fastlap-qata26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 7392 | +21.95% | 36.2h |
| 16 | [KXLALIGA2GAME-26NOV30OVIRCC-RCC](https://kalshi.com/markets/kxlaliga2game-26nov30ovircc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 34716 | +17.65% | 86.2h |
| 17 | [KXBRASILEIROSPREAD-26NOV29ATLVDG-VDG2](https://kalshi.com/markets/kxbrasileirospread-26nov29atlvdg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 15410 | +19.05% | 66.2h |
| 18 | [KXBRASILEIROSPREAD-26NOV29ATLVDG-ATL2](https://kalshi.com/markets/kxbrasileirospread-26nov29atlvdg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 15264 | +19.05% | 66.2h |
| 19 | [KXBRASILEIROSPREAD-26NOV29CFCFLA-FLA3](https://kalshi.com/markets/kxbrasileirospread-26nov29cfcfla) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 10948 | +16.28% | 62.7h |
| 20 | [KXBRASILEIROTOTAL-26NOV29CFCFLA-5](https://kalshi.com/markets/kxbrasileirototal-26nov29cfcfla) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 17495 | +20.48% | 62.7h |
| 21 | [KXLIGAMXSPREAD-26NOV29CDGPAC-CDG3](https://kalshi.com/markets/kxligamxspread-26nov29cdgpac) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 18142 | +17.65% | 68.81h |
| 22 | [KXEREDIVISIESPREAD-26NOV29NIJTWE-TWE3](https://kalshi.com/markets/kxeredivisiespread-26nov29nijtwe) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 18460 | +17.65% | 62.7h |
| 23 | [KXBUNDESLIGASPREAD-26NOV29BVBLEV-LEV2](https://kalshi.com/markets/kxbundesligaspread-26nov29bvblev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 60407 | +16.28% | 62.2h |
| 24 | [KXUKRPLGAME-26NOV30SHABUK-TIE](https://kalshi.com/markets/kxukrplgame-26nov30shabuk) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 12692 | +21.95% | 82.7h |
| 25 | [KXBRASILEIROTOTAL-26NOV29VITSAN-5](https://kalshi.com/markets/kxbrasileirototal-26nov29vitsan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 6002 | +17.65% | 62.7h |
