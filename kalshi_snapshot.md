# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-05T07:35:51.283461+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12853`
* **In Expiration Window (8h - 168h):** `5932` (Bucket A: `66`, Bucket B: `337`, Bucket C: `5529`)
* **Passed Preliminary Two-Sided Quote Gate:** `825` (A: `10`, B: `69`, C: `746`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `825`
* **Passed Bucket Spread & Depth Gate:** `181` (A: `3`, B: `4`, C: `174`)
* **Passed Strike-vs-Oracle Tail Gate:** `179` (A: `1`, B: `4`, C: `174`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHLAX-26DEC05-B69.5`](https://kalshi.com/markets/kxhighlax-26dec05) — Will the maximum temperature be 69-70° on Dec 5, 2026? (69° to 70°)  
  * **Action:** Buy No (Limit) @ **93c** x **10 contracts** (Risk `$9.30` to win `$0.70` / `+7.53%`)  
  * **Book:** Yes Bid `6c` / No Bid `92c` | Spread `2c` | Book Depth `14258` | Expires `36.4h`  
  * **Oracle Proof:** NWS KLAX forecast high (2026-12-05) is 65.0F; bracket 69.0F-70.0F sits +4.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC0814-T85.49`](https://kalshi.com/markets/kxwti-26dec0814) — Will the WTI crude oil settlement price be above 85.49 USD/Bbl on Dec 8, 2026? (Above $85.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `21274` | Expires `83.9h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXMLS1HTOTAL-26DEC06VANSJ-3`](https://kalshi.com/markets/kxmls1htotal-26dec06vansj) — Over 2.5 1H goals scored (Over 2.5 1H goals scored)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `3471` | Expires `43.9h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 4 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHLAX-26DEC05-B69.5](https://kalshi.com/markets/kxhighlax-26dec05) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 92c | **93c** | **10** (`$9.30`) | 2c | 14258 | +7.53% | 36.4h |
| 2 | [KXWTI-26DEC0814-T85.49](https://kalshi.com/markets/kxwti-26dec0814) | BUCKET_B_MACRO_ENERGY_COMMODITY | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 21274 | +21.95% | 83.9h |
| 3 | [KXECONSTATCORECPIYOY-26NOV-T2.7](https://kalshi.com/markets/kxeconstatcorecpiyoy-26nov) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 92c | **93c** | **10** (`$9.30`) | 2c | 38799 | +7.53% | 127.4h |
| 4 | [KXFOMCDISSENTCOUNT-26DEC-3](https://kalshi.com/markets/kxfomcdissentcount-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 54372 | +9.89% | 107.4h |
| 5 | [KXFOMCDISSENTCOUNT-26DEC-2](https://kalshi.com/markets/kxfomcdissentcount-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 90c | **91c** | **10** (`$9.10`) | 5c | 48693 | +9.89% | 107.4h |
| 6 | [KXMLS1HTOTAL-26DEC06VANSJ-3](https://kalshi.com/markets/kxmls1htotal-26dec06vansj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 3471 | +21.95% | 43.9h |
| 7 | [KXAFCCLGAME-26DEC07HILAIN-TIE](https://kalshi.com/markets/kxafcclgame-26dec07hilain) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 60287 | +21.95% | 61.65h |
| 8 | [KXLALIGAGAME-26DEC09RVCATH-RVC](https://kalshi.com/markets/kxlaligagame-26dec09rvcath) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 84986 | +21.95% | 110.4h |
| 9 | [KXFACUPGAME-26DEC07GUINOC-GUI](https://kalshi.com/markets/kxfacupgame-26dec07guinoc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 18677 | +19.05% | 62.9h |
| 10 | [KXRT-VIO-42](https://kalshi.com/markets/kxrt-vio) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 79381 | +19.05% | 55.4h |
| 11 | [KXSERIECGAME-26DEC07SSMGIU-GIU](https://kalshi.com/markets/kxseriecgame-26dec07ssmgiu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 22180 | +21.95% | 63.15h |
| 12 | [KXSCOTTISHPREMSPREAD-26DEC07HIBRFC-RFC3](https://kalshi.com/markets/kxscottishpremspread-26dec07hibrfc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 5252 | +21.95% | 64.4h |
| 13 | [KXUELSPREAD-26DEC10RSCTSG-TSG2](https://kalshi.com/markets/kxuelspread-26dec10rsctsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 13891 | +21.95% | 134.15h |
| 14 | [KXAFCCLGAME-26DEC07QADSHM-TIE](https://kalshi.com/markets/kxafcclgame-26dec07qadshm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 25365 | +20.48% | 59.4h |
| 15 | [KXSERIEAFTTS-26DEC06ACMPAR-PAR](https://kalshi.com/markets/kxserieaftts-26dec06acmpar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 762 | +21.95% | 39.15h |
| 16 | [KXLIGUE1TEAMTOTAL-26DEC06OLMNIC-NIC3](https://kalshi.com/markets/kxligue1teamtotal-26dec06olmnic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 9044 | +19.05% | 39.15h |
| 17 | [KXETHD-26DEC1117-T1579.99](https://kalshi.com/markets/kxethd-26dec1117) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 438827 | +20.48% | 158.49h |
| 18 | [KXSERIEATEAMTOTAL-26DEC06JUVUDI-UDI2](https://kalshi.com/markets/kxserieateamtotal-26dec06juvudi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 4931 | +21.95% | 36.4h |
| 19 | [KXSERIEA1HSCORE-26DEC06ACMPAR-ACM2PAR0](https://kalshi.com/markets/kxseriea1hscore-26dec06acmpar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 3185 | +19.05% | 39.15h |
| 20 | [KXUECLSPREAD-26DEC10RFCATA-ATA3](https://kalshi.com/markets/kxueclspread-26dec10rfcata) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 5502 | +21.95% | 134.15h |
| 21 | [KXUELSPREAD-26DEC10CELOLY-OLY3](https://kalshi.com/markets/kxuelspread-26dec10celoly) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 15379 | +21.95% | 134.15h |
| 22 | [KXLIGUE1TEAMTOTAL-26DEC06RENSTB-STB3](https://kalshi.com/markets/kxligue1teamtotal-26dec06renstb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 4161 | +16.28% | 35.65h |
| 23 | [KXUELSPREAD-26DEC10JAGCRY-CRY3](https://kalshi.com/markets/kxuelspread-26dec10jagcry) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 14685 | +21.95% | 134.15h |
| 24 | [KXLIGAMXTOTAL-26DEC06CDGMON-5](https://kalshi.com/markets/kxligamxtotal-26dec06cdgmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 33319 | +14.94% | 46.52h |
| 25 | [KXLIGUE11HSCORE-26DEC06OLMNIC-OLM0NIC1](https://kalshi.com/markets/kxligue11hscore-26dec06olmnic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 3304 | +16.28% | 39.15h |
