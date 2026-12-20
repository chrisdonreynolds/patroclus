# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-20T04:51:23.743605+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11098`
* **In Expiration Window (8h - 168h):** `3742` (Bucket A: `268`, Bucket B: `377`, Bucket C: `3097`)
* **Passed Preliminary Two-Sided Quote Gate:** `517` (A: `94`, B: `91`, C: `332`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `517`
* **Passed Bucket Spread & Depth Gate:** `93` (A: `44`, B: `1`, C: `48`)
* **Passed Strike-vs-Oracle Tail Gate:** `90` (A: `41`, B: `1`, C: `48`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXSNOWCHRISTMAS-25DEC26-DEN`](https://kalshi.com/markets/kxsnowchristmas-25dec26) — Will it snow in Denver on Christmas? (Denver)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `4625` | Expires `154.14h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 24 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2218-T82.99`](https://kalshi.com/markets/kxwti-26dec2218) — Will the WTI crude oil settlement price be above 82.99 USD/Bbl on Dec 22, 2026? (Above $82.99)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `14c` / No Bid `82c` | Spread `4c` | Book Depth `18973` | Expires `66.64h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (82c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXRT-DUNE-77`](https://kalshi.com/markets/kxrt-dune) — Dune: Part Three Rotten Tomatoes score? (Above 77)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `121001` | Expires `34.14h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 9 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXSNOWCHRISTMAS-25DEC26-DEN](https://kalshi.com/markets/kxsnowchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 4625 | +20.48% | 154.14h |
| 2 | [KXSNOWCHRISTMAS-25DEC26-BOS](https://kalshi.com/markets/kxsnowchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 7376 | +21.95% | 154.14h |
| 3 | [KXRAINCHRISTMAS-25DEC26-DTW](https://kalshi.com/markets/kxrainchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 9118 | +19.05% | 154.14h |
| 4 | [KXSNOWXMASDEN-25DEC26-0](https://kalshi.com/markets/kxsnowxmasden-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 2035 | +21.95% | 154.14h |
| 5 | [KXSNOWXMASEVE-24DEC26-STL](https://kalshi.com/markets/kxsnowxmaseve-24dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 1447 | +14.94% | 130.14h |
| 6 | [KXSNOWXMASBOS-25DEC26-0](https://kalshi.com/markets/kxsnowxmasbos-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 3769 | +21.95% | 154.14h |
| 7 | [KXRAINCHRISTMAS-25DEC26-LAX](https://kalshi.com/markets/kxrainchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 8828 | +16.28% | 154.14h |
| 8 | [KXSNOWXMASDC-25DEC26-0](https://kalshi.com/markets/kxsnowxmasdc-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 2377 | +14.94% | 154.14h |
| 9 | [KXWTI-26DEC2218-T82.99](https://kalshi.com/markets/kxwti-26dec2218) | BUCKET_B_MACRO_ENERGY_COMMODITY | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 18973 | +20.48% | 66.64h |
| 10 | [KXRT-DUNE-77](https://kalshi.com/markets/kxrt-dune) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 121001 | +20.48% | 34.14h |
| 11 | [KXIDNSLGAME-26DEC22MALSLE-SLE](https://kalshi.com/markets/kxidnslgame-26dec22malsle) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 23083 | +20.48% | 54.64h |
| 12 | [KXSCOCHAMPGAME-26DEC23ARBINV-ARB](https://kalshi.com/markets/kxscochampgame-26dec23arbinv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 31577 | +21.95% | 89.64h |
| 13 | [KXUAEPLGAME-26DEC23AJMWAS-TIE](https://kalshi.com/markets/kxuaeplgame-26dec23ajmwas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 22454 | +21.95% | 85.73h |
| 14 | [KXLIGAPORTUGALTOTAL-26DEC22BRAACV-5](https://kalshi.com/markets/kxligaportugaltotal-26dec22braacv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 13178 | +19.05% | 65.89h |
| 15 | [KXNATGASW-26DEC2417-T3.399](https://kalshi.com/markets/kxnatgasw-26dec2417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 39305 | +19.05% | 113.14h |
| 16 | [KXLALIGA2HSPREAD-26DEC21ATHRBB-ATH2](https://kalshi.com/markets/kxlaliga2hspread-26dec21athrbb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 10052 | +21.95% | 43.14h |
| 17 | [KXSAUDIPLTOTAL-26DEC21ITJSHA-6](https://kalshi.com/markets/kxsaudipltotal-26dec21itjsha) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 12630 | +13.64% | 40.14h |
| 18 | [KXETHD-26DEC2517-T1679.99](https://kalshi.com/markets/kxethd-26dec2517) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 527799 | +17.65% | 137.23h |
| 19 | [KXEFLL1TOTAL-26DEC22MATLEY-5](https://kalshi.com/markets/kxefll1total-26dec22matley) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 15205 | +21.95% | 66.89h |
| 20 | [KXSILVERW-26DEC2413-T44.99](https://kalshi.com/markets/kxsilverw-26dec2413) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 19766 | +12.36% | 109.89h |
| 21 | [KXWODIMATCH-26DEC221700BANNZL-BAN](https://kalshi.com/markets/kxwodimatch-26dec221700bannzl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 88c | **89c** | **11** (`$9.79`) | 3c | 58362 | +12.36% | 73.14h |
| 22 | [KXLUBGAME-26DEC221715LARNAC-LAR](https://kalshi.com/markets/kxlubgame-26dec221715larnac) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 6670 | +8.7% | 68.39h |
| 23 | [KXEGYPLGAME-26DEC23SMOPYR-SMO](https://kalshi.com/markets/kxegyplgame-26dec23smopyr) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 34348 | +17.65% | 88.14h |
| 24 | [KXVTBGAME-26DEC221100SAMCMO-SAM](https://kalshi.com/markets/kxvtbgame-26dec221100samcmo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 7141 | +9.89% | 62.14h |
| 25 | [KXEGYPLGAME-26DEC23MASGOU-GOU](https://kalshi.com/markets/kxegyplgame-26dec23masgou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 34527 | +17.65% | 85.14h |
