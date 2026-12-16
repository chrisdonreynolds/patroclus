# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-16T11:42:27.199062+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `10195`
* **In Expiration Window (8h - 168h):** `1743` (Bucket A: `54`, Bucket B: `51`, Bucket C: `1638`)
* **Passed Preliminary Two-Sided Quote Gate:** `292` (A: `13`, B: `12`, C: `267`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `292`
* **Passed Bucket Spread & Depth Gate:** `64` (A: `2`, B: `1`, C: `61`)
* **Passed Strike-vs-Oracle Tail Gate:** `63` (A: `1`, B: `1`, C: `61`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHCHI-26DEC16-B35.5`](https://kalshi.com/markets/kxhighchi-26dec16) — Will the maximum temperature be 35-36° on Dec 16, 2026? (35° to 36°)  
  * **Action:** Buy No (Limit) @ **94c** x **10 contracts** (Risk `$9.40` to win `$0.60` / `+6.38%`)  
  * **Book:** Yes Bid `5c` / No Bid `93c` | Spread `2c` | Book Depth `5837` | Expires `32.29h`  
  * **Oracle Proof:** NWS KMDW forecast high (2026-12-16) is 32.0F; bracket 35.0F-36.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1714-T79.49`](https://kalshi.com/markets/kxwti-26dec1714) — Will the WTI crude oil settlement price be above 79.49 USD/Bbl on Dec 17, 2026? (Above $79.49)  
  * **Action:** Buy No (Limit) @ **94c** x **10 contracts** (Risk `$9.40` to win `$0.60` / `+6.38%`)  
  * **Book:** Yes Bid `3c` / No Bid `93c` | Spread `4c` | Book Depth `19091` | Expires `31.79h`  
  * **Oracle Proof:** Independent longshot bid at 3c Yes (93c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSLGREECEGAME-26DEC20ARISAEK-ARIS`](https://kalshi.com/markets/kxslgreecegame-26dec20arisaek) — Aris Thessaloniki wins (Aris Thessaloniki)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `43964` | Expires `104.79h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHCHI-26DEC16-B35.5](https://kalshi.com/markets/kxhighchi-26dec16) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 5837 | +6.38% | 32.29h |
| 2 | [KXWTI-26DEC1714-T79.49](https://kalshi.com/markets/kxwti-26dec1714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 93c | **94c** | **10** (`$9.40`) | 4c | 19091 | +6.38% | 31.79h |
| 3 | [KXSLGREECEGAME-26DEC20ARISAEK-ARIS](https://kalshi.com/markets/kxslgreecegame-26dec20arisaek) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 43964 | +21.95% | 104.79h |
| 4 | [KXGER3LGAME-26DEC20SCVHAV-HAV](https://kalshi.com/markets/kxger3lgame-26dec20scvhav) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 21243 | +20.48% | 102.79h |
| 5 | [KXPANAMAWEEKLY-26DEC20-T200](https://kalshi.com/markets/kxpanamaweekly-26dec20) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 65408 | +20.48% | 153.29h |
| 6 | [KXHNLGAME-26DEC20DINHAJ-HAJ](https://kalshi.com/markets/kxhnlgame-26dec20dinhaj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 30982 | +19.05% | 101.29h |
| 7 | [KXSUPERLIGGAME-26DEC20BESRIZ-TIE](https://kalshi.com/markets/kxsuperliggame-26dec20besriz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 48466 | +21.95% | 103.29h |
| 8 | [KXTFF1LIGGAME-26DEC20IGDVAS-VAS](https://kalshi.com/markets/kxtff1liggame-26dec20igdvas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 17435 | +21.95% | 100.29h |
| 9 | [KXLIGAPORTUGAL2GAME-26DEC20TORFEI-FEI](https://kalshi.com/markets/kxligaportugal2game-26dec20torfei) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 31155 | +21.95% | 105.29h |
| 10 | [KXENGNLGAME-26DEC20CARALD-TIE](https://kalshi.com/markets/kxengnlgame-26dec20carald) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 31086 | +16.28% | 103.29h |
| 11 | [KXALEAGUEWGAME-26DEC19WELBRI-TIE](https://kalshi.com/markets/kxaleaguewgame-26dec19welbri) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 17787 | +21.95% | 89.29h |
| 12 | [KXISRPLGAME-26DEC20HBSRGG-TIE](https://kalshi.com/markets/kxisrplgame-26dec20hbsrgg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 16997 | +21.95% | 105.54h |
| 13 | [KXAUDUSDEVENT-21DEC262030-T06460](https://kalshi.com/markets/kxaudusdevent-21dec262030) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 2104 | +21.95% | 133.79h |
| 14 | [KX5YRRATEEVENT-22DEC261015-T477](https://kalshi.com/markets/kx5yrrateevent-22dec261015) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 1624 | +21.95% | 147.54h |
| 15 | [KXSERIEBGAME-26DEC20PALENT-ENT](https://kalshi.com/markets/kxseriebgame-26dec20palent) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 24314 | +17.65% | 103.54h |
| 16 | [KXSUPERLIGGAME-26DEC20BESRIZ-RIZ](https://kalshi.com/markets/kxsuperliggame-26dec20besriz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 56609 | +16.28% | 103.29h |
| 17 | [KXWODIMATCH-26DEC192330AUSSRI-SRI](https://kalshi.com/markets/kxwodimatch-26dec192330aussri) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 86c | **87c** | **11** (`$9.57`) | 5c | 51669 | +14.94% | 96.79h |
| 18 | [KXCOUPEDEFRANCEGAME-26DEC20PARFCSM-TIE](https://kalshi.com/markets/kxcoupedefrancegame-26dec20parfcsm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 19611 | +14.94% | 101.04h |
| 19 | [KX5YRRATEEVENT-22DEC261015-T478](https://kalshi.com/markets/kx5yrrateevent-22dec261015) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 82c | **83c** | **12** (`$9.96`) | 7c | 1078 | +20.48% | 147.54h |
| 20 | [KXHORMUZMAX-26DEC20-DEC16](https://kalshi.com/markets/kxhormuzmax-26dec20) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 81c | **82c** | **12** (`$9.84`) | 8c | 105112 | +21.95% | 153.29h |
| 21 | [KXGBPUSDEVENT-22DEC261100-T12875](https://kalshi.com/markets/kxgbpusdevent-22dec261100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 83c | **84c** | **11** (`$9.24`) | 7c | 1076 | +19.05% | 148.29h |
| 22 | [KXCOUPEDEFRANCEGAME-26DEC20SABREN-SAB](https://kalshi.com/markets/kxcoupedefrancegame-26dec20sabren) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 20493 | +6.38% | 101.04h |
| 23 | [KXBELGIANPLGAME-26DEC20STTKOR-KOR](https://kalshi.com/markets/kxbelgianplgame-26dec20sttkor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 83c | **84c** | **11** (`$9.24`) | 7c | 29468 | +19.05% | 102.29h |
| 24 | [KXHORMUZMAX-26DEC20-DEC18](https://kalshi.com/markets/kxhormuzmax-26dec20) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 146159 | +9.89% | 153.29h |
| 25 | [KXALEAGUEWGAME-26DEC19WELBRI-BRI](https://kalshi.com/markets/kxaleaguewgame-26dec19welbri) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 85c | **86c** | **11** (`$9.46`) | 7c | 18020 | +16.28% | 89.29h |
