# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-22T06:38:29.970367+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12025`
* **In Expiration Window (8h - 168h):** `4452` (Bucket A: `162`, Bucket B: `366`, Bucket C: `3924`)
* **Passed Preliminary Two-Sided Quote Gate:** `750` (A: `60`, B: `46`, C: `644`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `750`
* **Passed Bucket Spread & Depth Gate:** `317` (A: `18`, B: `3`, C: `296`)
* **Passed Strike-vs-Oracle Tail Gate:** `316` (A: `17`, B: `3`, C: `296`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXSNOWTHANKSGIVING-26NOV26-DTW`](https://kalshi.com/markets/kxsnowthanksgiving-26nov26) — Will it snow in Detroit on Thanksgiving? (Detroit)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `14273` | Expires `128.36h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 21 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV2414-T86.49`](https://kalshi.com/markets/kxwti-26nov2414) — Will the WTI crude oil settlement price be above 86.49 USD/Bbl on Nov 24, 2026? (Above $86.49)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `13c` / No Bid `83c` | Spread `4c` | Book Depth `13234` | Expires `60.86h`  
  * **Oracle Proof:** Independent longshot bid at 13c Yes (83c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXBRASILEIRO1H-26NOV23SANGPA-GPA`](https://kalshi.com/markets/kxbrasileiro1h-26nov23sangpa) — Gremio wins 1st Half (Gremio wins 1st Half)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `6987` | Expires `44.36h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXSNOWTHANKSGIVING-26NOV26-DTW](https://kalshi.com/markets/kxsnowthanksgiving-26nov26) | BUCKET_A_WEATHER_ATMOSPHERIC | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 14273 | +21.95% | 128.36h |
| 2 | [KXRAINTHANKSGIVING-26NOV26-TPA](https://kalshi.com/markets/kxrainthanksgiving-26nov26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 10163 | +20.48% | 128.36h |
| 3 | [KXSNOWTHANKSGIVING-26NOV26-MSN](https://kalshi.com/markets/kxsnowthanksgiving-26nov26) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 7686 | +14.94% | 128.36h |
| 4 | [KXRAINTHANKSGIVING-26NOV26-SFO](https://kalshi.com/markets/kxrainthanksgiving-26nov26) | BUCKET_A_WEATHER_ATMOSPHERIC | 9c | 89c | **90c** | **11** (`$9.90`) | 2c | 12014 | +11.11% | 128.36h |
| 5 | [KXHIGHMIA-26NOV22-B81.5](https://kalshi.com/markets/kxhighmia-26nov22) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 95c | **96c** | **10** (`$9.60`) | 2c | 16017 | +4.17% | 37.36h |
| 6 | [KXLOWTCHI-26NOV22-T36](https://kalshi.com/markets/kxlowtchi-26nov22) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 91c | **92c** | **10** (`$9.20`) | 6c | 9082 | +8.7% | 37.36h |
| 7 | [KXWTI-26NOV2414-T86.49](https://kalshi.com/markets/kxwti-26nov2414) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 13234 | +19.05% | 60.86h |
| 8 | [KXWTIW-26NOV2714-B79.50](https://kalshi.com/markets/kxwtiw-26nov2714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 4c | 92c | **93c** | **10** (`$9.30`) | 4c | 14662 | +7.53% | 132.86h |
| 9 | [KXWTIW-26NOV2714-B78.50](https://kalshi.com/markets/kxwtiw-26nov2714) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 93c | **94c** | **10** (`$9.40`) | 4c | 16387 | +6.38% | 132.86h |
| 10 | [KXBRASILEIRO1H-26NOV23SANGPA-GPA](https://kalshi.com/markets/kxbrasileiro1h-26nov23sangpa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 6987 | +21.95% | 44.36h |
| 11 | [KXAFCCLTOTAL-26NOV24DAJBJG-5](https://kalshi.com/markets/kxafccltotal-26nov24dajbjg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 17621 | +20.48% | 55.36h |
| 12 | [KXBRASILEIROSPREAD-26NOV23SANGPA-SAN3](https://kalshi.com/markets/kxbrasileirospread-26nov23sangpa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 39751 | +21.95% | 45.36h |
| 13 | [KXAPFDDHGAME-26NOV23MAYSSL-SSL](https://kalshi.com/markets/kxapfddhgame-26nov23mayssl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 52980 | +21.95% | 41.36h |
| 14 | [KXAFCCLGAME-26NOV24NUJREY-TIE](https://kalshi.com/markets/kxafcclgame-26nov24nujrey) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 41126 | +21.95% | 52.11h |
| 15 | [KXMLS1HTOTAL-26NOV23STLLAFC-3](https://kalshi.com/markets/kxmls1htotal-26nov23stllafc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 2366 | +19.05% | 46.36h |
| 16 | [KXBRASILEIRO1HSPREAD-26NOV23SANGPA-SAN2](https://kalshi.com/markets/kxbrasileiro1hspread-26nov23sangpa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 998 | +21.95% | 45.36h |
| 17 | [KXEFLL1TOTAL-26NOV24BROWYW-5](https://kalshi.com/markets/kxefll1total-26nov24browyw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 4097 | +21.95% | 65.11h |
| 18 | [KXSCOTTISHPREMSPREAD-26NOV24HIBDUN-HIB3](https://kalshi.com/markets/kxscottishpremspread-26nov24hibdun) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 24392 | +20.48% | 65.11h |
| 19 | [KXCOPPERW-26NOV2714-T5.75](https://kalshi.com/markets/kxcopperw-26nov2714) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 19174 | +21.95% | 133.11h |
| 20 | [KXNATGASW-26NOV2717-T4.099](https://kalshi.com/markets/kxnatgasw-26nov2717) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 31546 | +21.95% | 135.36h |
| 21 | [KXBRASILEIROTOTAL-26NOV24CHAPAL-5](https://kalshi.com/markets/kxbrasileirototal-26nov24chapal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 24305 | +21.95% | 66.36h |
| 22 | [KXBRASILEIRO1HTOTAL-26NOV23SANGPA-3](https://kalshi.com/markets/kxbrasileiro1htotal-26nov23sangpa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 9076 | +19.05% | 45.36h |
| 23 | [KXEFLL1SPREAD-26NOV24STESHW-SHW2](https://kalshi.com/markets/kxefll1spread-26nov24steshw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 4188 | +21.95% | 65.11h |
| 24 | [KXAFCCLSCORE-26NOV23TRAWAS-TRA1WAS1](https://kalshi.com/markets/kxafcclscore-26nov23trawas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 1705 | +16.28% | 36.36h |
| 25 | [KXEFLL1GAME-26NOV24BRABAR-BAR](https://kalshi.com/markets/kxefll1game-26nov24brabar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 21063 | +21.95% | 64.11h |
