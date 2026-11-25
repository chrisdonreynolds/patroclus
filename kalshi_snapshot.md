# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-25T08:23:05.678243+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11097`
* **In Expiration Window (8h - 168h):** `3366` (Bucket A: `310`, Bucket B: `114`, Bucket C: `2942`)
* **Passed Preliminary Two-Sided Quote Gate:** `428` (A: `67`, B: `17`, C: `344`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `428`
* **Passed Bucket Spread & Depth Gate:** `101` (A: `6`, B: `4`, C: `91`)
* **Passed Strike-vs-Oracle Tail Gate:** `99` (A: `4`, B: `4`, C: `91`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXRAINLAXM-26NOV-2`](https://kalshi.com/markets/kxrainlaxm-26nov) — Rain in Los Angeles in Nov 2026? (Above 2 inches)  
  * **Action:** Buy No (Limit) @ **86c** x **11 contracts** (Risk `$9.46` to win `$1.54` / `+16.28%`)  
  * **Book:** Yes Bid `13c` / No Bid `85c` | Spread `2c` | Book Depth `24438` | Expires `164.61h`  
  * **Oracle Proof:** Independent longshot bid at 13c Yes (85c No bid, 2c two-sided spread across 6 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV2714-T82.49`](https://kalshi.com/markets/kxwti-26nov2714) — Will the WTI crude oil settlement price be above 82.49 USD/Bbl on Nov 27, 2026? (Above $82.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `81c` | Spread `4c` | Book Depth `15500` | Expires `59.12h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (81c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXCHLLDPGAME-26NOV28CCDLS-DLS`](https://kalshi.com/markets/kxchlldpgame-26nov28ccdls) — Deportes La Serena wins (Deportes La Serena)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `51833` | Expires `90.12h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXRAINLAXM-26NOV-2](https://kalshi.com/markets/kxrainlaxm-26nov) | BUCKET_A_WEATHER_ATMOSPHERIC | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 24438 | +16.28% | 164.61h |
| 2 | [KXRAINABQM-26NOV-1](https://kalshi.com/markets/kxrainabqm-26nov) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 8181 | +6.38% | 164.61h |
| 3 | [KXHURRICANE-26DEC01EPACTOT-10](https://kalshi.com/markets/kxhurricane-26dec01epactot) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 90c | **91c** | **10** (`$9.10`) | 7c | 7623 | +9.89% | 150.62h |
| 4 | [KXRAINEWRM-26NOV-6](https://kalshi.com/markets/kxrainewrm-26nov) | BUCKET_A_WEATHER_ATMOSPHERIC | 2c | 81c | **82c** | **12** (`$9.84`) | 17c | 1864 | +21.95% | 164.61h |
| 5 | [KXWTI-26NOV2714-T82.49](https://kalshi.com/markets/kxwti-26nov2714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 15500 | +21.95% | 59.12h |
| 6 | [KXWTI-26NOV2714-T82.99](https://kalshi.com/markets/kxwti-26nov2714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 14638 | +16.28% | 59.12h |
| 7 | [KXCHLLDPGAME-26NOV28CCDLS-DLS](https://kalshi.com/markets/kxchlldpgame-26nov28ccdls) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 51833 | +20.48% | 90.12h |
| 8 | [KXNETFLIXRANKMOVIEGLOBAL2-26NOV30-GUA](https://kalshi.com/markets/kxnetflixrankmovieglobal2-26nov30) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 7090 | +21.95% | 150.62h |
| 9 | [KXCHLLDPGAME-26NOV28CCDLS-TIE](https://kalshi.com/markets/kxchlldpgame-26nov28ccdls) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 47403 | +21.95% | 90.12h |
| 10 | [KXRT-HEX-70](https://kalshi.com/markets/kxrt-hex) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 76341 | +20.48% | 126.62h |
| 11 | [KXLIGUE1TOTAL-26NOV29TFCREN-5](https://kalshi.com/markets/kxligue1total-26nov29tfcren) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 10539 | +21.95% | 107.87h |
| 12 | [KXBELGIANPLGAME-26NOV29STABRU-STA](https://kalshi.com/markets/kxbelgianplgame-26nov29stabru) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 61122 | +21.95% | 108.12h |
| 13 | [KXMLSSPREAD-26NOV28LAFCSTL-LAFC3](https://kalshi.com/markets/kxmlsspread-26nov28lafcstl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 23300 | +20.48% | 93.12h |
| 14 | [KXBRENTMON-26NOV3017-T91.99](https://kalshi.com/markets/kxbrentmon-26nov3017) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 45641 | +17.65% | 133.62h |
| 15 | [KXLIGUE1SPREAD-26NOV29TFCREN-TFC2](https://kalshi.com/markets/kxligue1spread-26nov29tfcren) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 8048 | +20.48% | 107.87h |
| 16 | [KXLIGUE1SPREAD-26NOV29TFCREN-REN2](https://kalshi.com/markets/kxligue1spread-26nov29tfcren) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 33523 | +20.48% | 107.87h |
| 17 | [KXBULFLGAME-26NOV29SESLEV-TIE](https://kalshi.com/markets/kxbulflgame-26nov29seslev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 15807 | +21.95% | 104.62h |
| 18 | [KXALLSVENSKANGAME-26NOV29VASHIF-TIE](https://kalshi.com/markets/kxallsvenskangame-26nov29vashif) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 29719 | +17.65% | 104.62h |
| 19 | [KXGER3LGAME-26NOV29VIKFOR-FOR](https://kalshi.com/markets/kxger3lgame-26nov29vikfor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 12727 | +21.95% | 103.12h |
| 20 | [KXROML1GAME-26NOV29RAPBOT-BOT](https://kalshi.com/markets/kxroml1game-26nov29rapbot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 13113 | +21.95% | 108.62h |
| 21 | [KXAPFDDHGAME-26NOV28TRIREC-REC](https://kalshi.com/markets/kxapfddhgame-26nov28trirec) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 54818 | +16.28% | 89.62h |
| 22 | [KXK2LEAGUEGAME-26NOV29SFCCHE-CHE](https://kalshi.com/markets/kxk2leaguegame-26nov29sfcche) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 12631 | +21.95% | 95.62h |
| 23 | [KXJ2LEAGUEGAME-26NOV29VEGMON-MON](https://kalshi.com/markets/kxj2leaguegame-26nov29vegmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 11834 | +21.95% | 95.62h |
| 24 | [KXSUPERLIGGAME-26NOV29EYUBAS-EYU](https://kalshi.com/markets/kxsuperliggame-26nov29eyubas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 63935 | +20.48% | 103.62h |
| 25 | [KXMLSTOTAL-26NOV28PORDAL-6](https://kalshi.com/markets/kxmlstotal-26nov28pordal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 1230 | +17.65% | 95.12h |
