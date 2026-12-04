# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-04T01:00:28.822408+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9950`
* **In Expiration Window (8h - 168h):** `3257` (Bucket A: `108`, Bucket B: `557`, Bucket C: `2592`)
* **Passed Preliminary Two-Sided Quote Gate:** `264` (A: `14`, B: `128`, C: `122`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `264`
* **Passed Bucket Spread & Depth Gate:** `45` (A: `4`, B: `2`, C: `39`)
* **Passed Strike-vs-Oracle Tail Gate:** `43` (A: `2`, B: `2`, C: `39`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHAUS-26DEC04-B86.5`](https://kalshi.com/markets/kxhighaus-26dec04) — Will the maximum temperature be 86-87° on Dec 4, 2026? (86° to 87°)  
  * **Action:** Buy No (Limit) @ **90c** x **11 contracts** (Risk `$9.90` to win `$1.10` / `+11.11%`)  
  * **Book:** Yes Bid `8c` / No Bid `89c` | Spread `3c` | Book Depth `9151` | Expires `42.99h`  
  * **Oracle Proof:** NWS KAUS forecast high (2026-12-04) is 82.0F; bracket 86.0F-87.0F sits +4.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXAAAGASCDND-26DEC04-LI`](https://kalshi.com/markets/kxaaagascdnd-26dec04) — Will gas prices show a large increase? (Large increase)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `2c` / No Bid `83c` | Spread `15c` | Book Depth `80` | Expires `13.99h`  
  * **Oracle Proof:** Tail longshot bid at 2c Yes (mutually exclusive event modal peak 27c Yes across 5 slices); 15c spread.
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXMLSTOTAL-26DEC06DALSTL-5`](https://kalshi.com/markets/kxmlstotal-26dec06dalstl) — Will over 4.5 goals be scored? (Reg Time: Over 4.5 goals scored)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `14030` | Expires `71.49h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 6 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHAUS-26DEC04-B86.5](https://kalshi.com/markets/kxhighaus-26dec04) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 89c | **90c** | **11** (`$9.90`) | 3c | 9151 | +11.11% | 42.99h |
| 2 | [KXLOWTCHI-26DEC04-B46.5](https://kalshi.com/markets/kxlowtchi-26dec04) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 89c | **90c** | **11** (`$9.90`) | 5c | 5874 | +11.11% | 42.99h |
| 3 | [KXAAAGASCDND-26DEC04-LI](https://kalshi.com/markets/kxaaagascdnd-26dec04) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 83c | **84c** | **11** (`$9.24`) | 15c | 80 | +19.05% | 13.99h |
| 4 | [KXFOMCDISSENTCOUNT-26DEC-3](https://kalshi.com/markets/kxfomcdissentcount-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 89c | **90c** | **11** (`$9.90`) | 5c | 56013 | +11.11% | 137.99h |
| 5 | [KXMLSTOTAL-26DEC06DALSTL-5](https://kalshi.com/markets/kxmlstotal-26dec06dalstl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 14030 | +21.95% | 71.49h |
| 6 | [KXHNLGAME-26DEC07RIJLOK-TIE](https://kalshi.com/markets/kxhnlgame-26dec07rijlok) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 18505 | +21.95% | 90.99h |
| 7 | [KXAFCCLGAME-26DEC07HILAIN-TIE](https://kalshi.com/markets/kxafcclgame-26dec07hilain) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 38143 | +21.95% | 92.24h |
| 8 | [KXEGYPLGAME-26DEC08NBEGOU-GOU](https://kalshi.com/markets/kxegyplgame-26dec08nbegou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 36745 | +17.65% | 112.99h |
| 9 | [KXWTACHALLENGERMATCH-26DEC04HODZHA-HOD](https://kalshi.com/markets/kxwtachallengermatch-26dec04hodzha) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 43823 | +19.05% | 14.49h |
| 10 | [KXSERIECGAME-26DEC07SSMGIU-GIU](https://kalshi.com/markets/kxseriecgame-26dec07ssmgiu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 18247 | +21.95% | 93.74h |
| 11 | [KXROML1GAME-26DEC06PPLCSU-PPL](https://kalshi.com/markets/kxroml1game-26dec06pplcsu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 15432 | +21.95% | 67.99h |
| 12 | [KXTFF1LIGGAME-26DEC07ESEPEN-PEN](https://kalshi.com/markets/kxtff1liggame-26dec07esepen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 14043 | +21.95% | 90.99h |
| 13 | [KXISRPLGAME-26DEC07MNEMPT-MPT](https://kalshi.com/markets/kxisrplgame-26dec07mnempt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 12923 | +21.95% | 91.74h |
| 14 | [KXAFCCLGAME-26DEC07HILAIN-AIN](https://kalshi.com/markets/kxafcclgame-26dec07hilain) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 66498 | +21.95% | 92.24h |
| 15 | [KXAFCCLGAME-26DEC07QADSHM-TIE](https://kalshi.com/markets/kxafcclgame-26dec07qadshm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 16997 | +19.05% | 89.99h |
| 16 | [KXUKRPLGAME-26DEC07ZORKUD-KUD](https://kalshi.com/markets/kxukrplgame-26dec07zorkud) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 82c | **83c** | **12** (`$9.96`) | 6c | 13433 | +20.48% | 84.99h |
| 17 | [KXCOPADOBRASILSPREAD-26DEC06GPAPAL-PAL3](https://kalshi.com/markets/kxcopadobrasilspread-26dec06gpapal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 3297 | +17.65% | 69.99h |
| 18 | [KXAFCCLGAME-26DEC07SADQUW-TIE](https://kalshi.com/markets/kxafcclgame-26dec07sadquw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 27207 | +21.95% | 92.24h |
| 19 | [KXLIGUE1SPREAD-26DEC06OLMNIC-NIC2](https://kalshi.com/markets/kxligue1spread-26dec06olmnic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 13477 | +13.64% | 70.74h |
| 20 | [KXISRPLGAME-26DEC07BNSHTA-BNS](https://kalshi.com/markets/kxisrplgame-26dec07bnshta) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 11168 | +19.05% | 91.99h |
| 21 | [KXAFCCLGAME-26DEC07QADSHM-SHM](https://kalshi.com/markets/kxafcclgame-26dec07qadshm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 87c | **88c** | **11** (`$9.68`) | 4c | 49648 | +13.64% | 89.99h |
| 22 | [KXEFLCHAMPIONSHIPGAME-26DEC08BCWAT-WAT](https://kalshi.com/markets/kxeflchampionshipgame-26dec08bcwat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 12660 | +19.05% | 117.99h |
| 23 | [KXTFF1LIGGAME-26DEC07IGDSIV-SIV](https://kalshi.com/markets/kxtff1liggame-26dec07igdsiv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 14962 | +16.28% | 87.99h |
| 24 | [KXLIGUE1TOTAL-26DEC06OLMNIC-6](https://kalshi.com/markets/kxligue1total-26dec06olmnic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 29476 | +12.36% | 70.74h |
| 25 | [KXHNLGAME-26DEC07RIJLOK-LOK](https://kalshi.com/markets/kxhnlgame-26dec07rijlok) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 24108 | +13.64% | 90.99h |
