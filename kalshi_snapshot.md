# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-13T13:17:50.493814+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12953`
* **In Expiration Window (8h - 168h):** `4979` (Bucket A: `54`, Bucket B: `122`, Bucket C: `4803`)
* **Passed Preliminary Two-Sided Quote Gate:** `592` (A: `8`, B: `29`, C: `555`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `592`
* **Passed Bucket Spread & Depth Gate:** `128` (A: `2`, B: `2`, C: `124`)
* **Passed Strike-vs-Oracle Tail Gate:** `126` (A: `0`, B: `2`, C: `124`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1414-T78.49`](https://kalshi.com/markets/kxwti-26dec1414) — Will the WTI crude oil settlement price be above 78.49 USD/Bbl on Dec 14, 2026? (Above $78.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `80056` | Expires `30.2h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXHUNNB1GAME-26DEC14FTCPUS-PUS`](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) — Puskas Akademia wins (Puskas Akademia)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `34429` | Expires `32.2h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26DEC1414-T78.49](https://kalshi.com/markets/kxwti-26dec1414) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 80056 | +21.95% | 30.2h |
| 2 | [KXWTI-26DEC1514-T78.99](https://kalshi.com/markets/kxwti-26dec1514) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 19086 | +21.95% | 54.2h |
| 3 | [KXHUNNB1GAME-26DEC14FTCPUS-PUS](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 34429 | +21.95% | 32.2h |
| 4 | [KXSERIECGAME-26DEC14LATLIV-LIV](https://kalshi.com/markets/kxseriecgame-26dec14latliv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 25844 | +21.95% | 33.45h |
| 5 | [KXSERIEATEAMTOTAL-26DEC14JUVMON-MON2](https://kalshi.com/markets/kxserieateamtotal-26dec14juvmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 11530 | +21.95% | 33.45h |
| 6 | [KXCZEFLGAME-26DEC14FCZVIK-FCZ](https://kalshi.com/markets/kxczeflgame-26dec14fczvik) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 50045 | +16.28% | 29.7h |
| 7 | [KXCOPPAITALIASPREAD-26DEC15BFCPAL-BFC3](https://kalshi.com/markets/kxcoppaitaliaspread-26dec15bfcpal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 7815 | +20.48% | 58.7h |
| 8 | [KXSCOCHAMPGAME-26DEC15DUNMOR-TIE](https://kalshi.com/markets/kxscochampgame-26dec15dunmor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 11240 | +20.48% | 57.45h |
| 9 | [KXCOPPAITALIAGAME-26DEC15BFCPAL-PAL](https://kalshi.com/markets/kxcoppaitaliagame-26dec15bfcpal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 19708 | +17.65% | 57.7h |
| 10 | [KXUKRPLGAME-26DEC14KARKRY-KRY](https://kalshi.com/markets/kxukrplgame-26dec14karkry) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 33700 | +16.28% | 29.7h |
| 11 | [KXEFLL1SPREAD-26DEC15BARMKD-BAR2](https://kalshi.com/markets/kxefll1spread-26dec15barmkd) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 7404 | +19.05% | 58.45h |
| 12 | [KXSERIEA1HTOTAL-26DEC14ATAGEN-3](https://kalshi.com/markets/kxseriea1htotal-26dec14atagen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 21555 | +16.28% | 32.2h |
| 13 | [KXSERIEA1HTOTAL-26DEC14JUVMON-3](https://kalshi.com/markets/kxseriea1htotal-26dec14juvmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 21751 | +16.28% | 34.45h |
| 14 | [KXEGYPLGAME-26DEC14AHLASY-TIE](https://kalshi.com/markets/kxegyplgame-26dec14ahlasy) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 32768 | +14.94% | 31.7h |
| 15 | [KXCOPPAITALIATOTAL-26DEC16NAPFIO-5](https://kalshi.com/markets/kxcoppaitaliatotal-26dec16napfio) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 11586 | +21.95% | 82.7h |
| 16 | [KXLALIGATEAMTOTAL-26DEC14ESPRCC-ESP3](https://kalshi.com/markets/kxlaligateamtotal-26dec14esprcc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 14907 | +14.94% | 33.7h |
| 17 | [KXEFLL1TOTAL-26DEC15PETNOC-5](https://kalshi.com/markets/kxefll1total-26dec15petnoc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 10762 | +16.28% | 58.45h |
| 18 | [KXEUROLEAGUEGAME-26DEC151445BAYRMA-BAY](https://kalshi.com/markets/kxeuroleaguegame-26dec151445bayrma) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 22186 | +16.28% | 57.45h |
| 19 | [KXINDSLGAME-26DEC17MUMMOH-MUM](https://kalshi.com/markets/kxindslgame-26dec17mummoh) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 18864 | +21.95% | 97.2h |
| 20 | [KXSAUDIPLGAME-26DEC15AASITT-TIE](https://kalshi.com/markets/kxsaudiplgame-26dec15aasitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 35332 | +19.05% | 55.2h |
| 21 | [KXEGYPLGAME-26DEC16MASGHA-GHA](https://kalshi.com/markets/kxegyplgame-26dec16masgha) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 37740 | +19.05% | 79.7h |
| 22 | [KXEFLL1SPREAD-26DEC15PETNOC-NOC2](https://kalshi.com/markets/kxefll1spread-26dec15petnoc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 9377 | +14.94% | 58.45h |
| 23 | [KXINDSLGAME-26DEC16CFCIKS-TIE](https://kalshi.com/markets/kxindslgame-26dec16cfciks) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 27068 | +14.94% | 73.2h |
| 24 | [KXCOPPAITALIASPREAD-26DEC16NAPFIO-NAP3](https://kalshi.com/markets/kxcoppaitaliaspread-26dec16napfio) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 11481 | +16.28% | 82.7h |
| 25 | [KXUECLGAME-26DEC17ATAMJA-TIE](https://kalshi.com/markets/kxueclgame-26dec17atamja) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 19148 | +14.94% | 105.7h |
