# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-06T07:23:31.397112+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13267`
* **In Expiration Window (8h - 168h):** `6037` (Bucket A: `66`, Bucket B: `337`, Bucket C: `5634`)
* **Passed Preliminary Two-Sided Quote Gate:** `951` (A: `10`, B: `60`, C: `881`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `951`
* **Passed Bucket Spread & Depth Gate:** `278` (A: `3`, B: `5`, C: `270`)
* **Passed Strike-vs-Oracle Tail Gate:** `275` (A: `0`, B: `5`, C: `270`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXECONSTATCPIYOY-26NOV-T3.8`](https://kalshi.com/markets/kxeconstatcpiyoy-26nov) — CPI year-over-year in Nov 2026? (Exactly 3.8%)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `50275` | Expires `103.61h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 26 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXAFCCLSPREAD-26DEC07WASITJ-ITJ2`](https://kalshi.com/markets/kxafcclspread-26dec07wasitj) — Al-Ittihad wins by more than 1.5 goals? (Al-Ittihad wins by more than 1.5 goals)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `12885` | Expires `36.61h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 4 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXECONSTATCPIYOY-26NOV-T3.8](https://kalshi.com/markets/kxeconstatcpiyoy-26nov) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 50275 | +20.48% | 103.61h |
| 2 | [KXAAAGASW-26DEC07-3.4800](https://kalshi.com/markets/kxaaagasw-26dec07) | BUCKET_B_MACRO_ENERGY_COMMODITY | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 63407 | +14.94% | 31.61h |
| 3 | [KXFEDDISSENT-26DEC-MICH](https://kalshi.com/markets/kxfeddissent-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 83c | **84c** | **11** (`$9.24`) | 8c | 41634 | +19.05% | 83.61h |
| 4 | [KXFOMCDISSENTCOUNT-26DEC-3](https://kalshi.com/markets/kxfomcdissentcount-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 67531 | +9.89% | 83.61h |
| 5 | [KXFEDDISSENT-26DEC-LISA](https://kalshi.com/markets/kxfeddissent-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 7c | 84c | **85c** | **11** (`$9.35`) | 9c | 34755 | +17.65% | 83.61h |
| 6 | [KXAFCCLSPREAD-26DEC07WASITJ-ITJ2](https://kalshi.com/markets/kxafcclspread-26dec07wasitj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 12885 | +20.48% | 36.61h |
| 7 | [KXLALIGA1HBTTS-26DEC07SEVMCF-BTTS](https://kalshi.com/markets/kxlaliga1hbtts-26dec07sevmcf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 26933 | +21.95% | 40.61h |
| 8 | [KXENGNLGAME-26DEC09GATHAL-GAT](https://kalshi.com/markets/kxengnlgame-26dec09gathal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 20303 | +21.95% | 87.36h |
| 9 | [KXAFCCLSPREAD-26DEC07PAKTRA-PAK2](https://kalshi.com/markets/kxafcclspread-26dec07paktra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 13402 | +19.05% | 34.36h |
| 10 | [KXFACUPGAME-26DEC07GUINOC-GUI](https://kalshi.com/markets/kxfacupgame-26dec07guinoc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 16956 | +19.05% | 39.11h |
| 11 | [KXLALIGATEAMTOTAL-26DEC07SEVMCF-MCF2](https://kalshi.com/markets/kxlaligateamtotal-26dec07sevmcf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 8313 | +21.95% | 39.61h |
| 12 | [KXLIGAMX2HTOTAL-26DEC06CDGMON-3](https://kalshi.com/markets/kxligamx2htotal-26dec06cdgmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 13099 | +21.95% | 22.72h |
| 13 | [KXEFLCHAMPIONSHIPSPREAD-26DEC08MILSHU-MIL2](https://kalshi.com/markets/kxeflchampionshipspread-26dec08milshu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 6303 | +20.48% | 64.36h |
| 14 | [KXEFLCHAMPIONSHIPTOTAL-26DEC08SWABOL-5](https://kalshi.com/markets/kxeflchampionshiptotal-26dec08swabol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 8845 | +21.95% | 64.36h |
| 15 | [KXTFF1LIGGAME-26DEC07IGDSIV-TIE](https://kalshi.com/markets/kxtff1liggame-26dec07igdsiv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 16295 | +21.95% | 33.61h |
| 16 | [KXISRNLGAME-26DEC07BYEMKJ-TIE](https://kalshi.com/markets/kxisrnlgame-26dec07byemkj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 35011 | +20.48% | 36.61h |
| 17 | [KXAFCCL1H-26DEC07HILAIN-AIN](https://kalshi.com/markets/kxafccl1h-26dec07hilain) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 2798 | +19.05% | 37.86h |
| 18 | [KXLIGUE1TEAMTOTAL-26DEC06OLMNIC-NIC3](https://kalshi.com/markets/kxligue1teamtotal-26dec06olmnic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 39597 | +14.94% | 15.36h |
| 19 | [KXSCOTTISHPREMSPREAD-26DEC07HIBRFC-RFC3](https://kalshi.com/markets/kxscottishpremspread-26dec07hibrfc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 14724 | +20.48% | 40.61h |
| 20 | [KXEFLCHAMPIONSHIPSPREAD-26DEC08WHUMID-MID2](https://kalshi.com/markets/kxeflchampionshipspread-26dec08whumid) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 5134 | +17.65% | 64.61h |
| 21 | [KXAFCCL1H-26DEC07QADSHM-SHM](https://kalshi.com/markets/kxafccl1h-26dec07qadshm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 2900 | +16.28% | 35.61h |
| 22 | [KXUELTOTAL-26DEC10CELOLY-5](https://kalshi.com/markets/kxueltotal-26dec10celoly) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 16950 | +21.95% | 110.36h |
| 23 | [KXAFCCLTOTAL-26DEC07QADSHM-6](https://kalshi.com/markets/kxafccltotal-26dec07qadshm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 14770 | +17.65% | 36.61h |
| 24 | [KXAFCCLTOTAL-26DEC07SADQUW-6](https://kalshi.com/markets/kxafccltotal-26dec07sadquw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 17922 | +14.94% | 38.86h |
| 25 | [KXSERIEA1HSPREAD-26DEC07FIOCAG-FIO2](https://kalshi.com/markets/kxseriea1hspread-26dec07fiocag) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 2191 | +16.28% | 40.36h |
