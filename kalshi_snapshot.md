# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-23T05:52:56.466035+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9752`
* **In Expiration Window (8h - 168h):** `1623` (Bucket A: `121`, Bucket B: `351`, Bucket C: `1151`)
* **Passed Preliminary Two-Sided Quote Gate:** `268` (A: `22`, B: `99`, C: `147`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `268`
* **Passed Bucket Spread & Depth Gate:** `44` (A: `5`, B: `4`, C: `35`)
* **Passed Strike-vs-Oracle Tail Gate:** `44` (A: `5`, B: `4`, C: `35`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHPHIL-26DEC23-B69.5`](https://kalshi.com/markets/kxhighphil-26dec23) — Will the maximum temperature be 69-70° on Dec 23, 2026? (69° to 70°)  
  * **Action:** Buy No (Limit) @ **91c** x **10 contracts** (Risk `$9.10` to win `$0.90` / `+9.89%`)  
  * **Book:** Yes Bid `7c` / No Bid `90c` | Spread `3c` | Book Depth `4110` | Expires `38.12h`  
  * **Oracle Proof:** NWS KPHL forecast high (2026-12-23) is 65.0F; bracket 69.0F-70.0F sits +4.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2418-T85.49`](https://kalshi.com/markets/kxwti-26dec2418) — Will the WTI crude oil settlement price be above 85.49 USD/Bbl on Dec 24, 2026? (Above $85.49)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `15c` / No Bid `82c` | Spread `3c` | Book Depth `3189` | Expires `41.62h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (82c No bid, 3c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSTEAMTOPSELLER-26DEC29-COU`](https://kalshi.com/markets/kxsteamtopseller-26dec29) — Will Counter-Strike 2 be #1 on Steam's Weekly Top Sellers - Top 100 products by revenue list for Dec 22 - Dec 29, 2026? (Counter-Strike 2)  
  * **Action:** Buy No (Limit) @ **89c** x **11 contracts** (Risk `$9.79` to win `$1.21` / `+12.36%`)  
  * **Book:** Yes Bid `3c` / No Bid `88c` | Spread `9c` | Book Depth `648` | Expires `153.12h`  
  * **Oracle Proof:** Tail longshot bid at 3c Yes (mutually exclusive event modal peak 57c Yes across 20 slices); 9c spread.

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHPHIL-26DEC23-B69.5](https://kalshi.com/markets/kxhighphil-26dec23) | BUCKET_A_WEATHER_ATMOSPHERIC | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 4110 | +9.89% | 38.12h |
| 2 | [KXHIGHCHI-26DEC23-B60.5](https://kalshi.com/markets/kxhighchi-26dec23) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 8778 | +6.38% | 38.12h |
| 3 | [KXLOWTCHI-26DEC23-B32.5](https://kalshi.com/markets/kxlowtchi-26dec23) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 90c | **91c** | **10** (`$9.10`) | 5c | 4443 | +9.89% | 38.12h |
| 4 | [KXRAINWKND-26DEC26-TPA](https://kalshi.com/markets/kxrainwknd-26dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 2629 | +9.89% | 143.12h |
| 5 | [KXLOWTCHI-26DEC23-B30.5](https://kalshi.com/markets/kxlowtchi-26dec23) | BUCKET_A_WEATHER_ATMOSPHERIC | 4c | 86c | **87c** | **11** (`$9.57`) | 10c | 4413 | +14.94% | 38.12h |
| 6 | [KXWTI-26DEC2418-T85.49](https://kalshi.com/markets/kxwti-26dec2418) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 3189 | +20.48% | 41.62h |
| 7 | [KXWTI-26DEC2418-T85.99](https://kalshi.com/markets/kxwti-26dec2418) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 3184 | +13.64% | 41.62h |
| 8 | [KXSTEAMTOPSELLER-26DEC29-COU](https://kalshi.com/markets/kxsteamtopseller-26dec29) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 88c | **89c** | **11** (`$9.79`) | 9c | 648 | +12.36% | 153.12h |
| 9 | [KXSCOCHAMPGAME-26DEC26DUNRAI-RAI](https://kalshi.com/markets/kxscochampgame-26dec26dunrai) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 33217 | +21.95% | 84.12h |
| 10 | [KXALEAGUEWGAME-26DEC26MCYSYD-TIE](https://kalshi.com/markets/kxaleaguewgame-26dec26mcysyd) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 20333 | +20.48% | 97.37h |
| 11 | [KXENGNLGAME-26DEC26SOUHOR-TIE](https://kalshi.com/markets/kxengnlgame-26dec26souhor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 32899 | +21.95% | 84.12h |
| 12 | [KXSCOCHAMPGAME-26DEC26LIVSTE-TIE](https://kalshi.com/markets/kxscochampgame-26dec26livste) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 32020 | +21.95% | 84.12h |
| 13 | [KXEFLL2GAME-26DEC26CHENOT-NOT](https://kalshi.com/markets/kxefll2game-26dec26chenot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 31404 | +19.05% | 84.12h |
| 14 | [KXEFLL2GAME-26DEC26BARCOL-COL](https://kalshi.com/markets/kxefll2game-26dec26barcol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 39396 | +19.05% | 84.12h |
| 15 | [KXIDNSLGAME-26DEC26SLEPEJ-SLE](https://kalshi.com/markets/kxidnslgame-26dec26slepej) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 25904 | +14.94% | 81.12h |
| 16 | [KXAFCCLGAME-26DEC27ALNWAS-WAS](https://kalshi.com/markets/kxafcclgame-26dec27alnwas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 52029 | +17.65% | 109.12h |
| 17 | [KXALEAGUEWGAME-26DEC26MCYSYD-SYD](https://kalshi.com/markets/kxaleaguewgame-26dec26mcysyd) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 20499 | +14.94% | 97.37h |
| 18 | [KXENGNLGAME-26DEC26SOUHOR-HOR](https://kalshi.com/markets/kxengnlgame-26dec26souhor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 31586 | +13.64% | 84.12h |
| 19 | [KXBELGIANPLGAME-26DEC27GENLOM-LOM](https://kalshi.com/markets/kxbelgianplgame-26dec27genlom) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 34403 | +13.64% | 108.12h |
| 20 | [KXRT-ANG-30](https://kalshi.com/markets/kxrt-ang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 144735 | +12.36% | 129.12h |
| 21 | [KXITFMATCH-26DEC23NESBAT-BAT](https://kalshi.com/markets/kxitfmatch-26dec23nesbat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 92c | **93c** | **10** (`$9.30`) | 2c | 71887 | +7.53% | 8.12h |
| 22 | [KXSCOCHAMPGAME-26DEC26LIVSTE-STE](https://kalshi.com/markets/kxscochampgame-26dec26livste) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 35470 | +9.89% | 84.12h |
| 23 | [KXITFWDOUBLES-26DEC23AGULEKKNESCH-KNESCH](https://kalshi.com/markets/kxitfwdoubles-26dec23agulekknesch) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 90c | **91c** | **10** (`$9.10`) | 5c | 38058 | +9.89% | 8.12h |
| 24 | [KXVLEAGUE1GAME-26DEC26HCMTTD-TTD](https://kalshi.com/markets/kxvleague1game-26dec26hcmttd) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 89c | **90c** | **11** (`$9.90`) | 3c | 17119 | +11.11% | 81.37h |
| 25 | [KXTHAIL1GAME-26DEC26PORUTH-UTH](https://kalshi.com/markets/kxthail1game-26dec26poruth) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 86c | **87c** | **11** (`$9.57`) | 7c | 19096 | +14.94% | 81.12h |
