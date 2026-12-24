# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-24T05:57:04.434714+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11688`
* **In Expiration Window (8h - 168h):** `1091` (Bucket A: `84`, Bucket B: `335`, Bucket C: `672`)
* **Passed Preliminary Two-Sided Quote Gate:** `141` (A: `14`, B: `93`, C: `34`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `141`
* **Passed Bucket Spread & Depth Gate:** `13` (A: `3`, B: `4`, C: `6`)
* **Passed Strike-vs-Oracle Tail Gate:** `11` (A: `1`, B: `4`, C: `6`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXLOWTNYC-26DEC24-B51.5`](https://kalshi.com/markets/kxlowtnyc-26dec24) — Will the minimum temperature be 51-52° on Dec 24, 2026? (51° to 52°)  
  * **Action:** Buy No (Limit) @ **89c** x **11 contracts** (Risk `$9.79` to win `$1.21` / `+12.36%`)  
  * **Book:** Yes Bid `9c` / No Bid `88c` | Spread `3c` | Book Depth `2548` | Expires `38.05h`  
  * **Oracle Proof:** NWS KNYC forecast low (2026-12-24) is 57.0F; bracket 51.0F-52.0F sits -5.0F below forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2818-T82.49`](https://kalshi.com/markets/kxwti-26dec2818) — Will the WTI crude oil settlement price be above 82.49 USD/Bbl on Dec 28, 2026? (Above $82.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `81c` | Spread `3c` | Book Depth `4895` | Expires `113.55h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (81c No bid, 3c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXEGYPLGAME-26DEC28MOKAQS-AQS`](https://kalshi.com/markets/kxegyplgame-26dec28mokaqs) — Abo Qair Semads wins (Abo Qair Semads)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `42968` | Expires `108.05h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXLOWTNYC-26DEC24-B51.5](https://kalshi.com/markets/kxlowtnyc-26dec24) | BUCKET_A_WEATHER_ATMOSPHERIC | 9c | 88c | **89c** | **11** (`$9.79`) | 3c | 2548 | +12.36% | 38.05h |
| 2 | [KXWTI-26DEC2818-T82.49](https://kalshi.com/markets/kxwti-26dec2818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 4895 | +21.95% | 113.55h |
| 3 | [KXWTI-26DEC2818-T82.99](https://kalshi.com/markets/kxwti-26dec2818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 4025 | +13.64% | 113.55h |
| 4 | [KXEGYPLGAME-26DEC28MOKAQS-AQS](https://kalshi.com/markets/kxegyplgame-26dec28mokaqs) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 42968 | +21.95% | 108.05h |
| 5 | [KXRT-ANG-32](https://kalshi.com/markets/kxrt-ang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 80161 | +17.65% | 105.05h |
| 6 | [KXRT-ANG-35](https://kalshi.com/markets/kxrt-ang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 4c | 94c | **95c** | **10** (`$9.50`) | 2c | 154048 | +5.26% | 105.05h |
| 7 | [KXEGYPLGAME-26DEC28AHLITT-ITT](https://kalshi.com/markets/kxegyplgame-26dec28ahlitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 84c | **85c** | **11** (`$9.35`) | 10c | 24444 | +17.65% | 111.05h |
| 8 | [KXENGNLGAME-26DEC28FYLGAT-GAT](https://kalshi.com/markets/kxengnlgame-26dec28fylgat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 81c | **82c** | **12** (`$9.84`) | 13c | 14182 | +21.95% | 108.05h |
| 9 | [KXOPENSOURCESHARE-24DEC26-T65P0](https://kalshi.com/markets/kxopensourceshare-24dec26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 84c | **85c** | **11** (`$9.35`) | 14c | 4864 | +17.65% | 33.05h |
