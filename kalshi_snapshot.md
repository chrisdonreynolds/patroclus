# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-25T05:51:18.971688+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13621`
* **In Expiration Window (8h - 168h):** `3257` (Bucket A: `86`, Bucket B: `454`, Bucket C: `2717`)
* **Passed Preliminary Two-Sided Quote Gate:** `402` (A: `9`, B: `109`, C: `284`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `402`
* **Passed Bucket Spread & Depth Gate:** `43` (A: `4`, B: `7`, C: `32`)
* **Passed Strike-vs-Oracle Tail Gate:** `40` (A: `1`, B: `7`, C: `32`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXLOWTNYC-26DEC25-B31.5`](https://kalshi.com/markets/kxlowtnyc-26dec25) — Will the minimum temperature be 31-32° on Dec 25, 2026? (31° to 32°)  
  * **Action:** Buy No (Limit) @ **88c** x **11 contracts** (Risk `$9.68` to win `$1.32` / `+13.64%`)  
  * **Book:** Yes Bid `11c` / No Bid `87c` | Spread `2c` | Book Depth `2350` | Expires `38.14h`  
  * **Oracle Proof:** NWS KNYC forecast low (2026-12-25) is 36.0F; bracket 31.0F-32.0F sits -4.0F below forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2918-T82.99`](https://kalshi.com/markets/kxwti-26dec2918) — Will the WTI crude oil settlement price be above 82.99 USD/Bbl on Dec 29, 2026? (Above $82.99)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `12c` / No Bid `84c` | Spread `4c` | Book Depth `1999` | Expires `113.64h`  
  * **Oracle Proof:** Independent longshot bid at 12c Yes (84c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXNOTE10Y-26DEC31-T5.09`](https://kalshi.com/markets/kxnote10y-26dec31) — Will the yield of 10-year U.S. treasury notes be above 5.09 on Dec 31, 2026? (5.1% or above)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `81c` | Spread `3c` | Book Depth `41299` | Expires `157.14h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (81c No bid, 3c two-sided spread across 8 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXLOWTNYC-26DEC25-B31.5](https://kalshi.com/markets/kxlowtnyc-26dec25) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 2350 | +13.64% | 38.14h |
| 2 | [KXWTI-26DEC2918-T82.99](https://kalshi.com/markets/kxwti-26dec2918) | BUCKET_B_MACRO_ENERGY_COMMODITY | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 1999 | +17.65% | 113.64h |
| 3 | [KXWTI-26DEC2818-T82.49](https://kalshi.com/markets/kxwti-26dec2818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 2063 | +14.94% | 89.64h |
| 4 | [KXWTI-26DEC2918-T83.49](https://kalshi.com/markets/kxwti-26dec2918) | BUCKET_B_MACRO_ENERGY_COMMODITY | 7c | 89c | **90c** | **11** (`$9.90`) | 4c | 1990 | +11.11% | 113.64h |
| 5 | [KXWTI-26DEC2818-T82.99](https://kalshi.com/markets/kxwti-26dec2818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 91c | **92c** | **10** (`$9.20`) | 4c | 2000 | +8.7% | 89.64h |
| 6 | [KXAAAGASEOYNJ-26DEC31-3.7000](https://kalshi.com/markets/kxaaagaseoynj-26dec31) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 91c | **92c** | **10** (`$9.20`) | 7c | 5148 | +8.7% | 153.14h |
| 7 | [KXNOTE10Y-26DEC31-T5.09](https://kalshi.com/markets/kxnote10y-26dec31) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 41299 | +21.95% | 157.14h |
| 8 | [KXIDNSLGAME-26DEC28SAMMAU-MAU](https://kalshi.com/markets/kxidnslgame-26dec28sammau) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 38072 | +21.95% | 81.14h |
| 9 | [KXUAEPLGAME-26DEC29AINAJM-TIE](https://kalshi.com/markets/kxuaeplgame-26dec29ainajm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 30478 | +20.48% | 108.89h |
| 10 | [KXEGYPLGAME-26DEC29DEGASY-ASY](https://kalshi.com/markets/kxegyplgame-26dec29degasy) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 42408 | +19.05% | 108.14h |
| 11 | [KXZECMAXMON-ZEC-26DEC31-111000](https://kalshi.com/markets/kxzecmaxmon-zec-26dec31) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 13151 | +19.05% | 167.14h |
| 12 | [KXEFLCHAMPIONSHIPGAME-26DEC29MIDBOL-TIE](https://kalshi.com/markets/kxeflchampionshipgame-26dec29midbol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 24637 | +19.05% | 112.89h |
| 13 | [KXINXMAXMON-26DEC31-754000](https://kalshi.com/markets/kxinxmaxmon-26dec31) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 42484 | +21.95% | 159.14h |
| 14 | [KXISRPLGAME-26DEC29BEIBNS-BNS](https://kalshi.com/markets/kxisrplgame-26dec29beibns) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 17645 | +14.94% | 111.14h |
| 15 | [KXEGYPLGAME-26DEC28AHLITT-ITT](https://kalshi.com/markets/kxegyplgame-26dec28ahlitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 41280 | +9.89% | 87.14h |
| 16 | [KXEFLCHAMPIONSHIPGAME-26DEC29NORCHA-CHA](https://kalshi.com/markets/kxeflchampionshipgame-26dec29norcha) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 26615 | +17.65% | 112.89h |
| 17 | [KXNYCBILLIONAIRES-26-120](https://kalshi.com/markets/kxnycbillionaires-26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 47750 | +21.95% | 153.14h |
| 18 | [KXZECMAXMON-ZEC-26DEC31-112000](https://kalshi.com/markets/kxzecmaxmon-zec-26dec31) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 43200 | +17.65% | 167.14h |
| 19 | [KXRT-ART-90](https://kalshi.com/markets/kxrt-art) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 86c | **87c** | **11** (`$9.57`) | 5c | 106159 | +14.94% | 81.14h |
| 20 | [KXEFLCHAMPIONSHIPGAME-26DEC29WBAPNE-PNE](https://kalshi.com/markets/kxeflchampionshipgame-26dec29wbapne) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 85c | **86c** | **11** (`$9.46`) | 5c | 29104 | +16.28% | 112.89h |
| 21 | [KXEFLCHAMPIONSHIPGAME-26DEC29MIDBOL-BOL](https://kalshi.com/markets/kxeflchampionshipgame-26dec29midbol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 29496 | +9.89% | 112.89h |
| 22 | [KXKORISLIIGAGAME-26DEC281130BISHSE-BIS](https://kalshi.com/markets/kxkorisliigagame-26dec281130bishse) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 80c | **82c** | **12** (`$9.84`) | 10c | 7300 | +21.95% | 85.64h |
| 23 | [KXUAEPLGAME-26DEC29AINAJM-AJM](https://kalshi.com/markets/kxuaeplgame-26dec29ainajm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 23133 | +14.94% | 108.89h |
| 24 | [KXRT-ANG-30](https://kalshi.com/markets/kxrt-ang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 91c | **92c** | **10** (`$9.20`) | 4c | 240437 | +8.7% | 81.14h |
| 25 | [KXZECY-27JAN0100-T9999999](https://kalshi.com/markets/kxzecy-27jan0100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 86c | **87c** | **11** (`$9.57`) | 5c | 60310 | +14.94% | 167.23h |
