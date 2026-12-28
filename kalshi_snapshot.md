# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-28T06:11:21.069854+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `14390`
* **In Expiration Window (8h - 168h):** `6107` (Bucket A: `348`, Bucket B: `395`, Bucket C: `5364`)
* **Passed Preliminary Two-Sided Quote Gate:** `845` (A: `136`, B: `64`, C: `645`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `845`
* **Passed Bucket Spread & Depth Gate:** `121` (A: `59`, B: `2`, C: `60`)
* **Passed Strike-vs-Oracle Tail Gate:** `118` (A: `56`, B: `2`, C: `60`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXSNOWNYE-31DEC26-MSN`](https://kalshi.com/markets/kxsnownye-31dec26) — Will it snow in Madison on New Year's Eve? (Madison)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `8991` | Expires `104.81h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 24 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2918-T83.49`](https://kalshi.com/markets/kxwti-26dec2918) — Will the WTI crude oil settlement price be above 83.49 USD/Bbl on Dec 29, 2026? (Above $83.49)  
  * **Action:** Buy No (Limit) @ **91c** x **10 contracts** (Risk `$9.10` to win `$0.90` / `+9.89%`)  
  * **Book:** Yes Bid `7c` / No Bid `90c` | Spread `3c` | Book Depth `3572` | Expires `41.31h`  
  * **Oracle Proof:** Independent longshot bid at 7c Yes (90c No bid, 3c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXEFLCHAMPIONSHIPGAME-27JAN01NORLIC-LIC`](https://kalshi.com/markets/kxeflchampionshipgame-27jan01norlic) — Lincoln wins (Lincoln)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `44126` | Expires `107.81h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXSNOWNYE-31DEC26-MSN](https://kalshi.com/markets/kxsnownye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 8991 | +21.95% | 104.81h |
| 2 | [KXRAINPHXM-26DEC-1](https://kalshi.com/markets/kxrainphxm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 5709 | +20.48% | 118.81h |
| 3 | [KXRAINNYCM-26DEC-10](https://kalshi.com/markets/kxrainnycm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 5857 | +17.65% | 104.81h |
| 4 | [KXSNOWNYE-31DEC26-MKE](https://kalshi.com/markets/kxsnownye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 7404 | +13.64% | 104.81h |
| 5 | [KXRAINNYE-31DEC26-MKE](https://kalshi.com/markets/kxrainnye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 6963 | +13.64% | 104.81h |
| 6 | [KXRAINSEAM-26DEC-7](https://kalshi.com/markets/kxrainseam-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 7408 | +17.65% | 118.81h |
| 7 | [KXRAINPHILM-26DEC-8](https://kalshi.com/markets/kxrainphilm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 3739 | +17.65% | 118.81h |
| 8 | [KXRAINABQM-26DEC-1](https://kalshi.com/markets/kxrainabqm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 4103 | +14.94% | 118.81h |
| 9 | [KXWTI-26DEC2918-T83.49](https://kalshi.com/markets/kxwti-26dec2918) | BUCKET_B_MACRO_ENERGY_COMMODITY | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 3572 | +9.89% | 41.31h |
| 10 | [KXWTI-26DEC2918-T83.99](https://kalshi.com/markets/kxwti-26dec2918) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 3483 | +6.38% | 41.31h |
| 11 | [KXEFLCHAMPIONSHIPGAME-27JAN01NORLIC-LIC](https://kalshi.com/markets/kxeflchampionshipgame-27jan01norlic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 44126 | +21.95% | 107.81h |
| 12 | [KXUAEPLGAME-26DEC30SAHITT-ITT](https://kalshi.com/markets/kxuaeplgame-26dec30sahitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 54473 | +20.48% | 57.73h |
| 13 | [KXEUROLEAGUEGAME-26DEC301400OPIASV-ASV](https://kalshi.com/markets/kxeuroleaguegame-26dec301400opiasv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 81797 | +20.48% | 63.81h |
| 14 | [KXEFLCHAMPIONSHIPGAME-27JAN01BRCWHU-BRC](https://kalshi.com/markets/kxeflchampionshipgame-27jan01brcwhu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 43733 | +21.95% | 107.81h |
| 15 | [KXRT-ANG-25](https://kalshi.com/markets/kxrt-ang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 96914 | +17.65% | 8.81h |
| 16 | [KXZECMAXMON-ZEC-26DEC31-98000](https://kalshi.com/markets/kxzecmaxmon-zec-26dec31) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 54917 | +21.95% | 94.81h |
| 17 | [KXLIGAPORTUGALSPREAD-26DEC30ESTALV-ALV2](https://kalshi.com/markets/kxligaportugalspread-26dec30estalv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 16210 | +17.65% | 66.06h |
| 18 | [KXALEAGUEWGAME-27JAN01NEWWEL-NEW](https://kalshi.com/markets/kxaleaguewgame-27jan01newwel) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 21714 | +17.65% | 98.81h |
| 19 | [KXUAEPLGAME-26DEC30ALWHAT-HAT](https://kalshi.com/markets/kxuaeplgame-26dec30alwhat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 34055 | +13.64% | 57.73h |
| 20 | [KXLIGAPORTUGALSPREAD-26DEC30ESTALV-EST2](https://kalshi.com/markets/kxligaportugalspread-26dec30estalv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 15965 | +19.05% | 66.06h |
| 21 | [KXBILLS-NIL](https://kalshi.com/markets/kxbills) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 140541 | +14.94% | 104.81h |
| 22 | [KXEPSTEINLIST-27JAN-LDIC](https://kalshi.com/markets/kxepsteinlist-27jan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 45720 | +21.95% | 104.81h |
| 23 | [KXISRPLGAME-26DEC30RGGHTA-RGG](https://kalshi.com/markets/kxisrplgame-26dec30rgghta) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 32574 | +14.94% | 62.81h |
| 24 | [KXEPSTEINLIST-27JAN-ABAL](https://kalshi.com/markets/kxepsteinlist-27jan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 51063 | +16.28% | 104.81h |
| 25 | [KXCZENBLGAME-26DEC300930BKPLOK-LOK](https://kalshi.com/markets/kxczenblgame-26dec300930bkplok) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 85c | **86c** | **11** (`$9.46`) | 6c | 3979 | +16.28% | 59.31h |
