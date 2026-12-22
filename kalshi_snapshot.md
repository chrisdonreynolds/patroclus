# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-22T06:37:39.296551+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9459`
* **In Expiration Window (8h - 168h):** `1791` (Bucket A: `188`, Bucket B: `351`, Bucket C: `1252`)
* **Passed Preliminary Two-Sided Quote Gate:** `259` (A: `65`, B: `90`, C: `104`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `259`
* **Passed Bucket Spread & Depth Gate:** `66` (A: `33`, B: `3`, C: `30`)
* **Passed Strike-vs-Oracle Tail Gate:** `62` (A: `29`, B: `3`, C: `30`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXSNOWCHRISTMAS-25DEC26-NYC`](https://kalshi.com/markets/kxsnowchristmas-25dec26) — Will it snow in New York City on Christmas? (New York City)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `15c` / No Bid `83c` | Spread `2c` | Book Depth `10892` | Expires `104.37h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (83c No bid, 2c two-sided spread across 24 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2318-T82.99`](https://kalshi.com/markets/kxwti-26dec2318) — Will the WTI crude oil settlement price be above 82.99 USD/Bbl on Dec 23, 2026? (Above $82.99)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `19284` | Expires `40.87h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSCOCHAMPGAME-26DEC26DUNRAI-RAI`](https://kalshi.com/markets/kxscochampgame-26dec26dunrai) — Raith Rovers wins (Raith Rovers)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `17669` | Expires `107.37h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXSNOWCHRISTMAS-25DEC26-NYC](https://kalshi.com/markets/kxsnowchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 10892 | +19.05% | 104.37h |
| 2 | [KXSNOWCHRISTMAS-25DEC26-MSN](https://kalshi.com/markets/kxsnowchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 9683 | +19.05% | 104.37h |
| 3 | [KXHIGHPHIL-26DEC22-B51.5](https://kalshi.com/markets/kxhighphil-26dec22) | BUCKET_A_WEATHER_ATMOSPHERIC | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 6538 | +14.94% | 37.37h |
| 4 | [KXRAINCHRISTMAS-25DEC26-PIT](https://kalshi.com/markets/kxrainchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 10437 | +21.95% | 104.37h |
| 5 | [KXSNOWXMASCHI-25DEC26-0](https://kalshi.com/markets/kxsnowxmaschi-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 4199 | +21.95% | 104.37h |
| 6 | [KXRAINWKND-26DEC26-TPA](https://kalshi.com/markets/kxrainwknd-26dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 2791 | +12.36% | 166.37h |
| 7 | [KXRAINCHRISTMAS-25DEC26-CMH](https://kalshi.com/markets/kxrainchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 7c | 88c | **89c** | **11** (`$9.79`) | 5c | 6661 | +12.36% | 104.37h |
| 8 | [KXSNOWXMASSEA-25DEC26-0](https://kalshi.com/markets/kxsnowxmassea-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 88c | **89c** | **11** (`$9.79`) | 7c | 2770 | +12.36% | 104.37h |
| 9 | [KXWTI-26DEC2318-T82.99](https://kalshi.com/markets/kxwti-26dec2318) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 19284 | +21.95% | 40.87h |
| 10 | [KXWTI-26DEC2318-T83.99](https://kalshi.com/markets/kxwti-26dec2318) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 92c | **93c** | **10** (`$9.30`) | 3c | 19145 | +7.53% | 40.87h |
| 11 | [KXSCOCHAMPGAME-26DEC26DUNRAI-RAI](https://kalshi.com/markets/kxscochampgame-26dec26dunrai) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 17669 | +21.95% | 107.37h |
| 12 | [KXUAEPLGAME-26DEC24ANDKHF-KHF](https://kalshi.com/markets/kxuaeplgame-26dec24andkhf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 43633 | +21.95% | 57.21h |
| 13 | [KXALBUMRELEASEDATE-NEWFRA-26DEC26](https://kalshi.com/markets/kxalbumreleasedate-newfra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 69289 | +14.94% | 104.37h |
| 14 | [KXSCOCHAMPGAME-26DEC26LIVSTE-TIE](https://kalshi.com/markets/kxscochampgame-26dec26livste) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 21566 | +21.95% | 107.37h |
| 15 | [KXITFWDOUBLES-26DEC22ELSTIABENBOU-BENBOU](https://kalshi.com/markets/kxitfwdoubles-26dec22elstiabenbou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 81c | **82c** | **12** (`$9.84`) | 9c | 36441 | +21.95% | 8.37h |
| 16 | [KXSCOCHAMPGAME-26DEC26PARQUE-TIE](https://kalshi.com/markets/kxscochampgame-26dec26parque) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 20490 | +14.94% | 107.37h |
| 17 | [KXIDNSLGAME-26DEC24SAMARE-ARE](https://kalshi.com/markets/kxidnslgame-26dec24samare) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 37489 | +17.65% | 52.87h |
| 18 | [KXITFWDOUBLES-26DEC22MONVOSDOTPAW-MONVOS](https://kalshi.com/markets/kxitfwdoubles-26dec22monvosdotpaw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 88c | **89c** | **11** (`$9.79`) | 5c | 38812 | +12.36% | 8.37h |
| 19 | [KXENGNLGAME-26DEC26GATCAR-TIE](https://kalshi.com/markets/kxengnlgame-26dec26gatcar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 23299 | +21.95% | 107.37h |
| 20 | [KXEFLL1GAME-26DEC26LEIWIM-TIE](https://kalshi.com/markets/kxefll1game-26dec26leiwim) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 29184 | +17.65% | 107.37h |
| 21 | [KXENGNLGAME-26DEC26SOUHOR-HOR](https://kalshi.com/markets/kxengnlgame-26dec26souhor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 22354 | +14.94% | 107.37h |
| 22 | [KXEFLL1GAME-26DEC26LUTBRO-TIE](https://kalshi.com/markets/kxefll1game-26dec26lutbro) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 36000 | +14.94% | 107.37h |
| 23 | [KXTRUMPGOLFD-26DEC25-FRI](https://kalshi.com/markets/kxtrumpgolfd-26dec25) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 84c | **85c** | **11** (`$9.35`) | 6c | 1134 | +17.65% | 128.37h |
| 24 | [KXPERFORM-NFLXMAS26-MAR](https://kalshi.com/markets/kxperform-nflxmas26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 2163 | +8.7% | 104.37h |
| 25 | [KXEFLL1GAME-26DEC26LUTBRO-BRO](https://kalshi.com/markets/kxefll1game-26dec26lutbro) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 37833 | +8.7% | 107.37h |
