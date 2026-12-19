# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-19T05:00:18.608454+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11512`
* **In Expiration Window (8h - 168h):** `4074` (Bucket A: `159`, Bucket B: `377`, Bucket C: `3538`)
* **Passed Preliminary Two-Sided Quote Gate:** `522` (A: `40`, B: `89`, C: `393`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `522`
* **Passed Bucket Spread & Depth Gate:** `83` (A: `19`, B: `2`, C: `62`)
* **Passed Strike-vs-Oracle Tail Gate:** `81` (A: `18`, B: `1`, C: `62`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHCHI-26DEC19-B42.5`](https://kalshi.com/markets/kxhighchi-26dec19) — Will the maximum temperature be 42-43° on Dec 19, 2026? (42° to 43°)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `14c` / No Bid `84c` | Spread `2c` | Book Depth `8501` | Expires `38.99h`  
  * **Oracle Proof:** NWS KMDW forecast high (2026-12-19) is 39.0F; bracket 42.0F-43.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2218-T82.99`](https://kalshi.com/markets/kxwti-26dec2218) — Will the WTI crude oil settlement price be above 82.99 USD/Bbl on Dec 22, 2026? (Above $82.99)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `19287` | Expires `90.49h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXAPRPOTUS-26DEC25-37.9`](https://kalshi.com/markets/kxaprpotus-26dec25) — Will the President's approval rating be between 37.8 and 38.0 according to RealClearPolitics? (37.8 to 38.0)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `37921` | Expires `154.99h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 8 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHCHI-26DEC19-B42.5](https://kalshi.com/markets/kxhighchi-26dec19) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 8501 | +17.65% | 38.99h |
| 2 | [KXHIGHDEN-26DEC19-B63.5](https://kalshi.com/markets/kxhighden-26dec19) | BUCKET_A_WEATHER_ATMOSPHERIC | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 6775 | +16.28% | 38.99h |
| 3 | [KXLOWTCHI-26DEC19-B19.5](https://kalshi.com/markets/kxlowtchi-26dec19) | BUCKET_A_WEATHER_ATMOSPHERIC | 4c | 92c | **93c** | **10** (`$9.30`) | 4c | 4904 | +7.53% | 38.99h |
| 4 | [KXSNOWXMASEVE-24DEC26-DEN](https://kalshi.com/markets/kxsnowxmaseve-24dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 7c | 80c | **82c** | **12** (`$9.84`) | 13c | 2648 | +21.95% | 153.99h |
| 5 | [KXRAINXMASEVE-24DEC26-ONT](https://kalshi.com/markets/kxrainxmaseve-24dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 2c | 91c | **92c** | **10** (`$9.20`) | 7c | 1550 | +8.7% | 153.99h |
| 6 | [KXRAINXMASEVE-24DEC26-DEN](https://kalshi.com/markets/kxrainxmaseve-24dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 2c | 91c | **92c** | **10** (`$9.20`) | 7c | 1547 | +8.7% | 153.99h |
| 7 | [KXSNOWXMASEVE-24DEC26-SEA](https://kalshi.com/markets/kxsnowxmaseve-24dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 87c | **88c** | **11** (`$9.68`) | 10c | 11984 | +13.64% | 153.99h |
| 8 | [KXWTI-26DEC2218-T82.99](https://kalshi.com/markets/kxwti-26dec2218) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 19287 | +21.95% | 90.49h |
| 9 | [KXAPRPOTUS-26DEC25-37.9](https://kalshi.com/markets/kxaprpotus-26dec25) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 37921 | +21.95% | 154.99h |
| 10 | [KXBUNDESLIGA1HSCORE-26DEC20UNITSG-UNI1TSG0](https://kalshi.com/markets/kxbundesliga1hscore-26dec20unitsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 10764 | +14.94% | 38.49h |
| 11 | [KXNATGASW-26DEC2417-T3.399](https://kalshi.com/markets/kxnatgasw-26dec2417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 8799 | +19.05% | 136.99h |
| 12 | [KXETHD-26DEC2517-T1679.99](https://kalshi.com/markets/kxethd-26dec2517) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 429043 | +21.95% | 161.08h |
| 13 | [KXWODIMATCH-26DEC201700BANNZL-BAN](https://kalshi.com/markets/kxwodimatch-26dec201700bannzl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 76265 | +9.89% | 48.99h |
| 14 | [KXSERIEAFTTS-26DEC20GENUDI-NONE](https://kalshi.com/markets/kxserieaftts-26dec20genudi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 86c | **87c** | **11** (`$9.57`) | 5c | 8621 | +14.94% | 38.99h |
| 15 | [KXEGYPLGAME-26DEC23MASGOU-GOU](https://kalshi.com/markets/kxegyplgame-26dec23masgou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 27490 | +17.65% | 108.99h |
| 16 | [KXSILVERW-26DEC2413-T44.99](https://kalshi.com/markets/kxsilverw-26dec2413) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 19746 | +13.64% | 133.74h |
| 17 | [KXAHLGAME-26DEC201700GRAROC-ROC](https://kalshi.com/markets/kxahlgame-26dec201700graroc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 4861 | +9.89% | 43.99h |
| 18 | [KXWODIMATCH-26DEC221700BANNZL-BAN](https://kalshi.com/markets/kxwodimatch-26dec221700bannzl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 54203 | +9.89% | 96.99h |
| 19 | [KXLALIGAFTTS-26DEC20GETLEV-NONE](https://kalshi.com/markets/kxlaligaftts-26dec20getlev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 87c | **88c** | **11** (`$9.68`) | 6c | 15506 | +13.64% | 39.49h |
| 20 | [KXLALIGASCORE-26DEC20DEPRMA-DEP1RMA4](https://kalshi.com/markets/kxlaligascore-26dec20deprma) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 91c | **92c** | **10** (`$9.20`) | 3c | 36239 | +8.7% | 41.99h |
| 21 | [KXLALIGA1HSCORE-26DEC20ALAELC-ALA2ELC0](https://kalshi.com/markets/kxlaliga1hscore-26dec20alaelc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 10244 | +9.89% | 39.49h |
| 22 | [KXVTBGAME-26DEC221130DINZSP-DIN](https://kalshi.com/markets/kxvtbgame-26dec221130dinzsp) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 8029 | +9.89% | 86.49h |
| 23 | [KXLALIGA1HSCORE-26DEC20DEPRMA-DEP1RMA1](https://kalshi.com/markets/kxlaliga1hscore-26dec20deprma) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 10363 | +9.89% | 41.99h |
| 24 | [KXIDNSLGAME-26DEC22PJEPEJ-TIE](https://kalshi.com/markets/kxidnslgame-26dec22pjepej) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 19766 | +14.94% | 81.99h |
| 25 | [KXEGYPLGAME-26DEC23SMOPYR-SMO](https://kalshi.com/markets/kxegyplgame-26dec23smopyr) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 28127 | +17.65% | 111.99h |
