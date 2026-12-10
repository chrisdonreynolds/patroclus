# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-10T14:21:36.453103+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9054`
* **In Expiration Window (8h - 168h):** `1635` (Bucket A: `54`, Bucket B: `51`, Bucket C: `1530`)
* **Passed Preliminary Two-Sided Quote Gate:** `152` (A: `8`, B: `29`, C: `115`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `152`
* **Passed Bucket Spread & Depth Gate:** `62` (A: `1`, B: `9`, C: `52`)
* **Passed Strike-vs-Oracle Tail Gate:** `61` (A: `0`, B: `9`, C: `52`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1114-T84.49`](https://kalshi.com/markets/kxwti-26dec1114) — Will the WTI crude oil settlement price be above 84.49 USD/Bbl on Dec 11, 2026? (Above $84.49)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `13c` / No Bid `83c` | Spread `4c` | Book Depth `25682` | Expires `29.14h`  
  * **Oracle Proof:** Independent longshot bid at 13c Yes (83c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXCBDCHILE-26DEC15-H25`](https://kalshi.com/markets/kxcbdchile-26dec15) — Will the Central Bank of Chile hike 1-25bps at the December Monetary Policy Meeting? (Hike 1-25bps)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `83793` | Expires `127.64h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 5 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26DEC1114-T84.49](https://kalshi.com/markets/kxwti-26dec1114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 25682 | +19.05% | 29.14h |
| 2 | [KXWTI-26DEC1114-T84.99](https://kalshi.com/markets/kxwti-26dec1114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 8c | 89c | **90c** | **11** (`$9.90`) | 3c | 23513 | +11.11% | 29.14h |
| 3 | [KXCBDNORWAY-26DEC17-H25](https://kalshi.com/markets/kxcbdnorway-26dec17) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 86c | **87c** | **11** (`$9.57`) | 5c | 3801 | +14.94% | 162.64h |
| 4 | [KXGBPUSDEVENT-17DEC260800-T13100](https://kalshi.com/markets/kxgbpusdevent-17dec260800) | BUCKET_B_MACRO_ENERGY_COMMODITY | 11c | 82c | **83c** | **12** (`$9.96`) | 7c | 1069 | +20.48% | 166.64h |
| 5 | [KXCBDPHILIPPINES-26DEC17-H25P](https://kalshi.com/markets/kxcbdphilippines-26dec17) | BUCKET_B_MACRO_ENERGY_COMMODITY | 4c | 86c | **87c** | **11** (`$9.57`) | 10c | 3597 | +14.94% | 161.14h |
| 6 | [KXGBPUSDEVENT-17DEC260800-T13125](https://kalshi.com/markets/kxgbpusdevent-17dec260800) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 87c | **88c** | **11** (`$9.68`) | 7c | 1077 | +13.64% | 166.64h |
| 7 | [KXCANEUINFL-26DEC17-CANVEU](https://kalshi.com/markets/kxcaneuinfl-26dec17) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 93c | **94c** | **10** (`$9.40`) | 5c | 2500 | +6.38% | 163.62h |
| 8 | [KXCBDCHILE-26DEC15-H25](https://kalshi.com/markets/kxcbdchile-26dec15) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 83793 | +21.95% | 127.64h |
| 9 | [KXHUNNB1GAME-26DEC14FTCPUS-TIE](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 22649 | +21.95% | 103.14h |
| 10 | [KXBUNDESLIGASPREAD-26DEC13SVWLEV-LEV3](https://kalshi.com/markets/kxbundesligaspread-26dec13svwlev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 24164 | +21.95% | 80.14h |
| 11 | [KXSUPERLIGGAME-26DEC14GAZBES-GAZ](https://kalshi.com/markets/kxsuperliggame-26dec14gazbes) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 71043 | +20.48% | 101.64h |
| 12 | [KXLIGUE1TOTAL-26DEC13OLOLM-5](https://kalshi.com/markets/kxligue1total-26dec13ololm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 25103 | +17.65% | 81.39h |
| 13 | [KXBUNDESLIGATOTAL-26DEC13SVWLEV-6](https://kalshi.com/markets/kxbundesligatotal-26dec13svwlev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 24397 | +20.48% | 80.14h |
| 14 | [KXHUNNB1GAME-26DEC14FTCPUS-PUS](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 15571 | +20.48% | 103.14h |
| 15 | [KXCZEFLGAME-26DEC14FCZVIK-FCZ](https://kalshi.com/markets/kxczeflgame-26dec14fczvik) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 38178 | +19.05% | 100.64h |
| 16 | [KXINTLFRIENDLYGAME-26DEC13USAJAM-JAM](https://kalshi.com/markets/kxintlfriendlygame-26dec13usajam) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 67058 | +19.05% | 81.14h |
| 17 | [KXSERIEBGAME-26DEC13MODUSC-USC](https://kalshi.com/markets/kxseriebgame-26dec13modusc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 23049 | +19.05% | 79.14h |
| 18 | [KXGOLDEVENT-17DEC260800-T390000](https://kalshi.com/markets/kxgoldevent-17dec260800) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 865 | +21.95% | 166.64h |
| 19 | [KXHNLGAME-26DEC14LOKDIN-TIE](https://kalshi.com/markets/kxhnlgame-26dec14lokdin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 31307 | +19.05% | 101.64h |
| 20 | [KXUKRPLGAME-26DEC14KARKRY-KRY](https://kalshi.com/markets/kxukrplgame-26dec14karkry) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 14411 | +21.95% | 100.64h |
| 21 | [KX10YRRATEEVENT-16DEC260845-T505](https://kalshi.com/markets/kx10yrrateevent-16dec260845) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 1584 | +21.95% | 143.39h |
| 22 | [KXGBPUSDEVENT-16DEC260300-T13075](https://kalshi.com/markets/kxgbpusdevent-16dec260300) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 1077 | +21.95% | 137.64h |
| 23 | [KXBOLPDIVGAME-26DEC13SANBOL-TIE](https://kalshi.com/markets/kxbolpdivgame-26dec13sanbol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 85c | **86c** | **11** (`$9.46`) | 6c | 14670 | +16.28% | 80.64h |
| 24 | [KXBOLPDIVGAME-26DEC13POTARE-POT](https://kalshi.com/markets/kxbolpdivgame-26dec13potare) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 83c | **84c** | **11** (`$9.24`) | 7c | 22095 | +19.05% | 80.64h |
| 25 | [KXINTLFRIENDLYGAME-26DEC13USAJAM-TIE](https://kalshi.com/markets/kxintlfriendlygame-26dec13usajam) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 80c | **82c** | **12** (`$9.84`) | 10c | 61043 | +21.95% | 81.14h |
