# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-01T15:59:12.552746+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13279`
* **In Expiration Window (8h - 168h):** `4441` (Bucket A: `146`, Bucket B: `321`, Bucket C: `3974`)
* **Passed Preliminary Two-Sided Quote Gate:** `642` (A: `29`, B: `46`, C: `567`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `642`
* **Passed Bucket Spread & Depth Gate:** `147` (A: `5`, B: `1`, C: `141`)
* **Passed Strike-vs-Oracle Tail Gate:** `145` (A: `3`, B: `1`, C: `141`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHDEN-26DEC02-T52`](https://kalshi.com/markets/kxhighden-26dec02) — Will the maximum temperature be <52° on Dec 2, 2026? (51° or below)  
  * **Action:** Buy No (Limit) @ **87c** x **11 contracts** (Risk `$9.57` to win `$1.43` / `+14.94%`)  
  * **Book:** Yes Bid `8c` / No Bid `86c` | Spread `6c` | Book Depth `12718` | Expires `52.01h`  
  * **Oracle Proof:** NWS KDEN forecast high (2026-12-02) is 56.0F; strike below 52.0F sits -4.0F into the lower tail.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC0214-T88.49`](https://kalshi.com/markets/kxwti-26dec0214) — Will the WTI crude oil settlement price be above 88.49 USD/Bbl on Dec 2, 2026? (Above $88.49)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `13c` / No Bid `83c` | Spread `4c` | Book Depth `55416` | Expires `27.51h`  
  * **Oracle Proof:** Independent longshot bid at 13c Yes (83c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXLIGAMX1HSCORE-26DEC02TOLCRA-TOL1CRA0`](https://kalshi.com/markets/kxligamx1hscore-26dec02tolcra) — Will the 1st half score be Deportivo Toluca FC wins 1-0? (Deportivo Toluca FC wins 1H 1-0)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `3941` | Expires `37.01h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 15 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHDEN-26DEC02-T52](https://kalshi.com/markets/kxhighden-26dec02) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 86c | **87c** | **11** (`$9.57`) | 6c | 12718 | +14.94% | 52.01h |
| 2 | [KXLOWTCHI-26DEC02-B30.5](https://kalshi.com/markets/kxlowtchi-26dec02) | BUCKET_A_WEATHER_ATMOSPHERIC | 7c | 84c | **85c** | **11** (`$9.35`) | 9c | 3503 | +17.65% | 52.01h |
| 3 | [KXHIGHPHIL-26DEC02-B55.5](https://kalshi.com/markets/kxhighphil-26dec02) | BUCKET_A_WEATHER_ATMOSPHERIC | 2c | 92c | **93c** | **10** (`$9.30`) | 6c | 4955 | +7.53% | 52.01h |
| 4 | [KXWTI-26DEC0214-T88.49](https://kalshi.com/markets/kxwti-26dec0214) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 55416 | +19.05% | 27.51h |
| 5 | [KXLIGAMX1HSCORE-26DEC02TOLCRA-TOL1CRA0](https://kalshi.com/markets/kxligamx1hscore-26dec02tolcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 3941 | +21.95% | 37.01h |
| 6 | [KXIDNSLGAME-26DEC04DEWMAU-TIE](https://kalshi.com/markets/kxidnslgame-26dec04dewmau) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 36890 | +21.95% | 71.01h |
| 7 | [KXQSTARSGAME-26DEC03AHLSAD-TIE](https://kalshi.com/markets/kxqstarsgame-26dec03ahlsad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 25151 | +21.95% | 50.51h |
| 8 | [KXF1POLE-ABUD26-NOR](https://kalshi.com/markets/kxf1pole-abud26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 48104 | +19.05% | 100.01h |
| 9 | [KXIDNSLGAME-26DEC04BAUMAK-TIE](https://kalshi.com/markets/kxidnslgame-26dec04baumak) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 38121 | +21.95% | 67.51h |
| 10 | [KXQSTARSGAME-26DEC03AHLSAD-AHL](https://kalshi.com/markets/kxqstarsgame-26dec03ahlsad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 26231 | +21.95% | 50.51h |
| 11 | [KXLIGAMXTEAMTOTAL-26DEC02TOLCRA-CRA3](https://kalshi.com/markets/kxligamxteamtotal-26dec02tolcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 15052 | +20.48% | 37.01h |
| 12 | [KXDENSUPERLIGAGAME-26DEC05AGFRAN-RAN](https://kalshi.com/markets/kxdensuperligagame-26dec05agfran) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 56837 | +19.05% | 99.01h |
| 13 | [KXSVNPLGAME-26DEC03CELRAD-TIE](https://kalshi.com/markets/kxsvnplgame-26dec03celrad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 53138 | +17.65% | 51.51h |
| 14 | [KXMLS1HSCORE-26DEC02NEPHI-NE0PHI1](https://kalshi.com/markets/kxmls1hscore-26dec02nephi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 2324 | +21.95% | 35.01h |
| 15 | [KXJLEAGUEGAME-26DEC04JEFKAS-JEF](https://kalshi.com/markets/kxjleaguegame-26dec04jefkas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 46630 | +21.95% | 87.01h |
| 16 | [KXCOPADELREYGAME-26DEC03REAGET-REA](https://kalshi.com/markets/kxcopadelreygame-26dec03reaget) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 48522 | +16.28% | 53.01h |
| 17 | [KXCZEFLGAME-26DEC04PARSLA-PAR](https://kalshi.com/markets/kxczeflgame-26dec04parsla) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 36164 | +21.95% | 75.01h |
| 18 | [KXMLS1HSCORE-26DEC02STLLAFC-STL1LAFC0](https://kalshi.com/markets/kxmls1hscore-26dec02stllafc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 2175 | +20.48% | 36.51h |
| 19 | [KXMLS1HSCORE-26DEC02STLLAFC-STL0LAFC1](https://kalshi.com/markets/kxmls1hscore-26dec02stllafc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 2544 | +21.95% | 36.51h |
| 20 | [KXSAUDIPLTOTAL-26DEC04NEOAKH-5](https://kalshi.com/markets/kxsaudipltotal-26dec04neoakh) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 15064 | +20.48% | 72.68h |
| 21 | [KXLIGAMX1HSCORE-26DEC02TOLCRA-TOL0CRA1](https://kalshi.com/markets/kxligamx1hscore-26dec02tolcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 2822 | +17.65% | 37.01h |
| 22 | [KXSVK1LGAME-26DEC05ZEMSLO-ZEM](https://kalshi.com/markets/kxsvk1lgame-26dec05zemslo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 14246 | +21.95% | 97.51h |
| 23 | [KXLIGUE1TOTAL-26DEC06RENSTB-5](https://kalshi.com/markets/kxligue1total-26dec06renstb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 6288 | +21.95% | 124.26h |
| 24 | [KXF1FP1FASTLAP-ABUD26-LEC](https://kalshi.com/markets/kxf1fp1fastlap-abud26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 11526 | +14.94% | 71.51h |
| 25 | [KXCOPADELREYGAME-26DEC03SDAOSA-SDA](https://kalshi.com/markets/kxcopadelreygame-26dec03sdaosa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 49101 | +16.28% | 55.01h |
