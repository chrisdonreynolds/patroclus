# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-30T06:08:32.107158+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9037`
* **In Expiration Window (8h - 168h):** `1611` (Bucket A: `66`, Bucket B: `331`, Bucket C: `1214`)
* **Passed Preliminary Two-Sided Quote Gate:** `187` (A: `12`, B: `44`, C: `131`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `187`
* **Passed Bucket Spread & Depth Gate:** `28` (A: `1`, B: `5`, C: `22`)
* **Passed Strike-vs-Oracle Tail Gate:** `28` (A: `1`, B: `5`, C: `22`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHLAX-26DEC30-T63`](https://kalshi.com/markets/kxhighlax-26dec30) — Will the maximum temperature be <63° on Dec 30, 2026? (62° or below)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `12367` | Expires `37.86h`  
  * **Oracle Proof:** NWS KLAX forecast high (2026-12-30) is 66.0F; strike below 63.0F sits -3.0F into the lower tail.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC3118-T80.49`](https://kalshi.com/markets/kxwti-26dec3118) — Will the WTI crude oil settlement price be above 80.49 USD/Bbl on Dec 31, 2026? (Above $80.49)  
  * **Action:** Buy No (Limit) @ **88c** x **11 contracts** (Risk `$9.68` to win `$1.32` / `+13.64%`)  
  * **Book:** Yes Bid `10c` / No Bid `87c` | Spread `3c` | Book Depth `3247` | Expires `41.36h`  
  * **Oracle Proof:** Independent longshot bid at 10c Yes (87c No bid, 3c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXBABELMANDEBWEEKLY-27JAN03-T210`](https://kalshi.com/markets/kxbabelmandebweekly-27jan03) — Will there be more than 210 transit calls through the Bab el-Mandeb Strait from Dec 28, 2026 to Jan 3, 2027? (Above 210)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `14c` / No Bid `84c` | Spread `2c` | Book Depth `83426` | Expires `158.86h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (84c No bid, 2c two-sided spread across 12 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHLAX-26DEC30-T63](https://kalshi.com/markets/kxhighlax-26dec30) | BUCKET_A_WEATHER_ATMOSPHERIC | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 12367 | +21.95% | 37.86h |
| 2 | [KXWTI-26DEC3118-T80.49](https://kalshi.com/markets/kxwti-26dec3118) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 3247 | +13.64% | 41.36h |
| 3 | [KXWTI-26DEC3118-T81.49](https://kalshi.com/markets/kxwti-26dec3118) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 95c | **96c** | **10** (`$9.60`) | 2c | 3117 | +4.17% | 41.36h |
| 4 | [KXAUDUSDEVENT-05JAN272030-T06560](https://kalshi.com/markets/kxaudusdevent-05jan272030) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 84c | **85c** | **11** (`$9.35`) | 10c | 438 | +17.65% | 163.36h |
| 5 | [KXAUDUSDEVENT-05JAN272030-T06600](https://kalshi.com/markets/kxaudusdevent-05jan272030) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 92c | **93c** | **10** (`$9.30`) | 5c | 1437 | +7.53% | 163.36h |
| 6 | [KXBABELMANDEBWEEKLY-27JAN03-T210](https://kalshi.com/markets/kxbabelmandebweekly-27jan03) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 83426 | +17.65% | 158.86h |
| 7 | [KXINDSLGAME-27JAN03EBODI-ODI](https://kalshi.com/markets/kxindslgame-27jan03ebodi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 26505 | +19.05% | 104.36h |
| 8 | [KXHORMUZMAX-27JAN03-JAN03](https://kalshi.com/markets/kxhormuzmax-27jan03) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 70429 | +21.95% | 158.86h |
| 9 | [KXHORMUZMAX-27JAN03-JAN02](https://kalshi.com/markets/kxhormuzmax-27jan03) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 73865 | +20.48% | 158.86h |
| 10 | [KXNETFLIXRANKSHOWGLOBAL2-27JAN04-EMI](https://kalshi.com/markets/kxnetflixrankshowglobal2-27jan04) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 38765 | +19.05% | 152.86h |
| 11 | [KXHORMUZWEEKLY-27JAN03-T21](https://kalshi.com/markets/kxhormuzweekly-27jan03) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 55464 | +20.48% | 158.86h |
| 12 | [KXLIGUE1TOTAL-27JAN03RCLPSG-6](https://kalshi.com/markets/kxligue1total-27jan03rclpsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 36359 | +14.94% | 113.61h |
| 13 | [KXSUEZWEEKLY-27JAN03-T310](https://kalshi.com/markets/kxsuezweekly-27jan03) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 74183 | +13.64% | 158.86h |
| 14 | [KXLIGUE1TOTAL-27JAN03LILRCS-5](https://kalshi.com/markets/kxligue1total-27jan03lilrcs) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 36264 | +14.94% | 110.11h |
| 15 | [KXLIGUE1TOTAL-27JAN03MANOL-5](https://kalshi.com/markets/kxligue1total-27jan03manol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 36638 | +13.64% | 107.86h |
| 16 | [KXISRPLGAME-27JAN03HBSPET-TIE](https://kalshi.com/markets/kxisrplgame-27jan03hbspet) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 80c | **82c** | **12** (`$9.84`) | 9c | 15352 | +21.95% | 111.11h |
| 17 | [KXHORMUZWEEKLY-27JAN03-T25](https://kalshi.com/markets/kxhormuzweekly-27jan03) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 73515 | +8.7% | 158.86h |
| 18 | [KXUAEPLGAME-27JAN03HATSAH-HAT](https://kalshi.com/markets/kxuaeplgame-27jan03hatsah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 84c | **85c** | **11** (`$9.35`) | 9c | 21380 | +17.65% | 108.86h |
| 19 | [KXISRPLGAME-27JAN03HBSPET-PET](https://kalshi.com/markets/kxisrplgame-27jan03hbspet) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 86c | **87c** | **11** (`$9.57`) | 8c | 17885 | +14.94% | 111.11h |
| 20 | [KXNETFLIXRANKSHOWGLOBAL2-27JAN04-RAI](https://kalshi.com/markets/kxnetflixrankshowglobal2-27jan04) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 94c | **95c** | **10** (`$9.50`) | 3c | 768 | +5.26% | 152.86h |
| 21 | [KXMYSLGAME-27JAN03BRUPEN-PEN](https://kalshi.com/markets/kxmyslgame-27jan03brupen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 81c | **82c** | **12** (`$9.84`) | 11c | 15228 | +21.95% | 105.11h |
| 22 | [KXTECHLAYOFF-26NOV-T2.8](https://kalshi.com/markets/kxtechlayoff-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 92c | **93c** | **10** (`$9.30`) | 5c | 3259 | +7.53% | 153.94h |
| 23 | [KXSERIECGAME-27JAN03RAVREG-REG](https://kalshi.com/markets/kxseriecgame-27jan03ravreg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 81c | **82c** | **12** (`$9.84`) | 13c | 11512 | +21.95% | 109.36h |
| 24 | [KXANTHVREQ-30DEC26-T8P6](https://kalshi.com/markets/kxanthvreq-30dec26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 84c | **85c** | **11** (`$9.35`) | 14c | 89048 | +17.65% | 32.86h |
| 25 | [KXSTEAMTOPSELLER-27JAN05-STE](https://kalshi.com/markets/kxsteamtopseller-27jan05) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 90c | **91c** | **10** (`$9.10`) | 8c | 719 | +9.89% | 152.86h |
