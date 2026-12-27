# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-27T05:35:25.256564+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `15357`
* **In Expiration Window (8h - 168h):** `7119` (Bucket A: `368`, Bucket B: `643`, Bucket C: `6108`)
* **Passed Preliminary Two-Sided Quote Gate:** `1160` (A: `140`, B: `110`, C: `910`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `1160`
* **Passed Bucket Spread & Depth Gate:** `189` (A: `59`, B: `1`, C: `129`)
* **Passed Strike-vs-Oracle Tail Gate:** `186` (A: `56`, B: `1`, C: `129`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXSNOWNYE-31DEC26-MKE`](https://kalshi.com/markets/kxsnownye-31dec26) — Will it snow in Milwaukee on New Year's Eve? (Milwaukee)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `81c` | Spread `3c` | Book Depth `11928` | Expires `129.41h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (81c No bid, 3c two-sided spread across 24 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2918-T83.49`](https://kalshi.com/markets/kxwti-26dec2918) — Will the WTI crude oil settlement price be above 83.49 USD/Bbl on Dec 29, 2026? (Above $83.49)  
  * **Action:** Buy No (Limit) @ **91c** x **10 contracts** (Risk `$9.10` to win `$0.90` / `+9.89%`)  
  * **Book:** Yes Bid `6c` / No Bid `90c` | Spread `4c` | Book Depth `2413` | Expires `65.91h`  
  * **Oracle Proof:** Independent longshot bid at 6c Yes (90c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXUAEPLGAME-26DEC29AINAJM-TIE`](https://kalshi.com/markets/kxuaeplgame-26dec29ainajm) — Tie is the result (Tie)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `15c` / No Bid `83c` | Spread `2c` | Book Depth `40545` | Expires `61.16h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (83c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXSNOWNYE-31DEC26-MKE](https://kalshi.com/markets/kxsnownye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 11928 | +21.95% | 129.41h |
| 2 | [KXRAINWPBM-26DEC-8](https://kalshi.com/markets/kxrainwpbm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 4985 | +20.48% | 143.41h |
| 3 | [KXHIGHLAX-26DEC27-T71](https://kalshi.com/markets/kxhighlax-26dec27) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 14647 | +12.36% | 38.41h |
| 4 | [KXSNOWNYE-31DEC26-CMH](https://kalshi.com/markets/kxsnownye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 12851 | +17.65% | 129.41h |
| 5 | [KXRAINORLM-26DEC-4](https://kalshi.com/markets/kxrainorlm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 6200 | +21.95% | 143.41h |
| 6 | [KXRAINNYE-31DEC26-MKE](https://kalshi.com/markets/kxrainnye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 7676 | +13.64% | 129.41h |
| 7 | [KXRAINNYCM-26DEC-10](https://kalshi.com/markets/kxrainnycm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 9751 | +14.94% | 129.41h |
| 8 | [KXRAINNYE-31DEC26-PIT](https://kalshi.com/markets/kxrainnye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 9c | 88c | **89c** | **11** (`$9.79`) | 3c | 5475 | +12.36% | 129.41h |
| 9 | [KXWTI-26DEC2918-T83.49](https://kalshi.com/markets/kxwti-26dec2918) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 2413 | +9.89% | 65.91h |
| 10 | [KXUAEPLGAME-26DEC29AINAJM-TIE](https://kalshi.com/markets/kxuaeplgame-26dec29ainajm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 40545 | +19.05% | 61.16h |
| 11 | [KXEFLL1TOTAL-26DEC29SHWMAT-5](https://kalshi.com/markets/kxefll1total-26dec29shwmat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 11515 | +21.95% | 66.16h |
| 12 | [KXEFLL1TOTAL-26DEC29PAMKD-5](https://kalshi.com/markets/kxefll1total-26dec29pamkd) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 11641 | +21.95% | 66.16h |
| 13 | [KXTORNADO-26DEC-100](https://kalshi.com/markets/kxtornado-26dec) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 20044 | +21.95% | 129.41h |
| 14 | [KXUAEPLGAME-26DEC30SAHITT-ITT](https://kalshi.com/markets/kxuaeplgame-26dec30sahitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 41925 | +20.48% | 82.33h |
| 15 | [KXUAEPLGAME-26DEC30JAZBNY-TIE](https://kalshi.com/markets/kxuaeplgame-26dec30jazbny) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 34161 | +21.95% | 85.16h |
| 16 | [KXUAEPLGAME-26DEC30ALWHAT-TIE](https://kalshi.com/markets/kxuaeplgame-26dec30alwhat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 33322 | +20.48% | 82.33h |
| 17 | [KXLIGAPORTUGALSPREAD-26DEC29CASFAM-FAM2](https://kalshi.com/markets/kxligaportugalspread-26dec29casfam) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 13802 | +21.95% | 65.16h |
| 18 | [KXEFLL1TOTAL-26DEC29STOHUD-5](https://kalshi.com/markets/kxefll1total-26dec29stohud) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 12653 | +21.95% | 66.16h |
| 19 | [KXNYTHEAD-26DEC-T2](https://kalshi.com/markets/kxnythead-26dec) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 5110 | +21.95% | 129.41h |
| 20 | [KXEFLL1GAME-26DEC29WIMLUT-WIM](https://kalshi.com/markets/kxefll1game-26dec29wimlut) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 31735 | +21.95% | 65.16h |
| 21 | [KXEFLL1TOTAL-26DEC29BROOXU-5](https://kalshi.com/markets/kxefll1total-26dec29brooxu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 14409 | +19.05% | 66.16h |
| 22 | [KXEFLCHAMPIONSHIPTOTAL-26DEC29SWAQPR-5](https://kalshi.com/markets/kxeflchampionshiptotal-26dec29swaqpr) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 23676 | +20.48% | 66.16h |
| 23 | [KXAINEURALESE-27](https://kalshi.com/markets/kxaineuralese-27) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 40599 | +20.48% | 129.41h |
| 24 | [KXEFLCHAMPIONSHIPTOTAL-26DEC29WBAPNE-5](https://kalshi.com/markets/kxeflchampionshiptotal-26dec29wbapne) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 25252 | +19.05% | 66.16h |
| 25 | [KXEGYPLGAME-26DEC29DEGASY-ASY](https://kalshi.com/markets/kxegyplgame-26dec29degasy) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 48188 | +19.05% | 60.41h |
