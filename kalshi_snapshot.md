# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-17T05:43:12.569458+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9520`
* **In Expiration Window (8h - 168h):** `2322` (Bucket A: `84`, Bucket B: `336`, Bucket C: `1902`)
* **Passed Preliminary Two-Sided Quote Gate:** `203` (A: `14`, B: `36`, C: `153`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `203`
* **Passed Bucket Spread & Depth Gate:** `42` (A: `2`, B: `4`, C: `36`)
* **Passed Strike-vs-Oracle Tail Gate:** `41` (A: `1`, B: `4`, C: `36`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHLAX-26DEC17-B76.5`](https://kalshi.com/markets/kxhighlax-26dec17) — Will the maximum temperature be 76-77° on Dec 17, 2026? (76° to 77°)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `13451` | Expires `38.28h`  
  * **Oracle Proof:** NWS KLAX forecast high (2026-12-17) is 73.0F; bracket 76.0F-77.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1818-T81.49`](https://kalshi.com/markets/kxwti-26dec1818) — Will the WTI crude oil settlement price be above 81.49 USD/Bbl on Dec 18, 2026? (Above $81.49)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `12c` / No Bid `84c` | Spread `4c` | Book Depth `19079` | Expires `41.78h`  
  * **Oracle Proof:** Independent longshot bid at 12c Yes (84c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXITFWMATCH-26DEC17FULROU-FUL`](https://kalshi.com/markets/kxitfwmatch-26dec17fulrou) — Luiza Fullana wins (Luiza Fullana)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `14c` / No Bid `83c` | Spread `3c` | Book Depth `48827` | Expires `10.28h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (83c No bid, 3c two-sided spread across 2 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHLAX-26DEC17-B76.5](https://kalshi.com/markets/kxhighlax-26dec17) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 13451 | +20.48% | 38.28h |
| 2 | [KXWTI-26DEC1818-T81.49](https://kalshi.com/markets/kxwti-26dec1818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 19079 | +17.65% | 41.78h |
| 3 | [KXWTI-26DEC1818-T81.99](https://kalshi.com/markets/kxwti-26dec1818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 7c | 89c | **90c** | **11** (`$9.90`) | 4c | 19050 | +11.11% | 41.78h |
| 4 | [KXITFWMATCH-26DEC17FULROU-FUL](https://kalshi.com/markets/kxitfwmatch-26dec17fulrou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 48827 | +19.05% | 10.28h |
| 5 | [KXLALIGA2GAME-26DEC20ANDCAD-CAD](https://kalshi.com/markets/kxlaliga2game-26dec20andcad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 40811 | +20.48% | 86.78h |
| 6 | [KXITFMATCH-26DEC17GRIPLU-GRI](https://kalshi.com/markets/kxitfmatch-26dec17griplu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 47631 | +17.65% | 11.28h |
| 7 | [KXGER3LGAME-26DEC20SCVHAV-TIE](https://kalshi.com/markets/kxger3lgame-26dec20scvhav) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 32504 | +21.95% | 84.78h |
| 8 | [KXSUPERLIGGAME-26DEC20BESRIZ-TIE](https://kalshi.com/markets/kxsuperliggame-26dec20besriz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 40128 | +21.95% | 85.28h |
| 9 | [KXSUPERLIGGAME-26DEC21TRAKOC-KOC](https://kalshi.com/markets/kxsuperliggame-26dec21trakoc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 53682 | +17.65% | 110.28h |
| 10 | [KXLIGAPORTUGAL2GAME-26DEC20TORFEI-FEI](https://kalshi.com/markets/kxligaportugal2game-26dec20torfei) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 28751 | +21.95% | 87.28h |
| 11 | [KXENGNLGAME-26DEC20CARALD-TIE](https://kalshi.com/markets/kxengnlgame-26dec20carald) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 30092 | +14.94% | 85.28h |
| 12 | [KXSERIEBGAME-26DEC20PALENT-ENT](https://kalshi.com/markets/kxseriebgame-26dec20palent) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 29388 | +16.28% | 85.53h |
| 13 | [KXUSDCADEVENT-22DEC261100-T14550](https://kalshi.com/markets/kxusdcadevent-22dec261100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 1656 | +21.95% | 130.28h |
| 14 | [KXSUPERLIGGAME-26DEC20BESRIZ-RIZ](https://kalshi.com/markets/kxsuperliggame-26dec20besriz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 56507 | +17.65% | 85.28h |
| 15 | [KXISRPLGAME-26DEC20HBSRGG-TIE](https://kalshi.com/markets/kxisrplgame-26dec20hbsrgg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 80c | **82c** | **12** (`$9.84`) | 8c | 17479 | +21.95% | 87.53h |
| 16 | [KXSAUDIPLGAME-26DEC21RIYHIL-TIE](https://kalshi.com/markets/kxsaudiplgame-26dec21riyhil) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 37010 | +13.64% | 108.03h |
| 17 | [KXTESTMATCH-26DEC170300MOUNTRHINO-TIE](https://kalshi.com/markets/kxtestmatch-26dec170300mountrhino) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 83c | **84c** | **11** (`$9.24`) | 7c | 66658 | +19.05% | 122.28h |
| 18 | [KXLALIGA2GAME-26DEC20CASGCF-GCF](https://kalshi.com/markets/kxlaliga2game-26dec20casgcf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 45068 | +12.36% | 89.28h |
| 19 | [KXENGNLGAME-26DEC20CARALD-ALD](https://kalshi.com/markets/kxengnlgame-26dec20carald) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 26683 | +8.7% | 85.28h |
| 20 | [KXCOUPEDEFRANCEGAME-26DEC20RCLREP83D1-TIE](https://kalshi.com/markets/kxcoupedefrancegame-26dec20rclrep83d1) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 92c | **93c** | **10** (`$9.30`) | 3c | 13472 | +7.53% | 89.28h |
| 21 | [KXITFWDOUBLES-26DEC17EZZVILFUSHUS-FUSHUS](https://kalshi.com/markets/kxitfwdoubles-26dec17ezzvilfushus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 83c | **84c** | **11** (`$9.24`) | 11c | 35396 | +19.05% | 9.78h |
| 22 | [KXISRPLGAME-26DEC20HBSRGG-RGG](https://kalshi.com/markets/kxisrplgame-26dec20hbsrgg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 85c | **86c** | **11** (`$9.46`) | 7c | 17482 | +16.28% | 87.53h |
| 23 | [KXUSDCADEVENT-22DEC261100-T14575](https://kalshi.com/markets/kxusdcadevent-22dec261100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 86c | **87c** | **11** (`$9.57`) | 7c | 1117 | +14.94% | 130.28h |
| 24 | [KXROML1GAME-26DEC21CSUOTE-OTE](https://kalshi.com/markets/kxroml1game-26dec21csuote) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 86c | **87c** | **11** (`$9.57`) | 7c | 19545 | +14.94% | 111.28h |
| 25 | [KXBUNDESLIGAWGAME-26DEC20M05LEV-TIE](https://kalshi.com/markets/kxbundesligawgame-26dec20m05lev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 83c | **84c** | **11** (`$9.24`) | 10c | 19859 | +19.05% | 86.78h |
