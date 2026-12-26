# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-26T05:44:10.702610+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `15624`
* **In Expiration Window (8h - 168h):** `7497` (Bucket A: `367`, Bucket B: `643`, Bucket C: `6487`)
* **Passed Preliminary Two-Sided Quote Gate:** `1098` (A: `128`, B: `139`, C: `831`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `1098`
* **Passed Bucket Spread & Depth Gate:** `144` (A: `55`, B: `2`, C: `87`)
* **Passed Strike-vs-Oracle Tail Gate:** `141` (A: `53`, B: `1`, C: `87`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHCHI-26DEC26-B47.5`](https://kalshi.com/markets/kxhighchi-26dec26) — Will the maximum temperature be 47-48° on Dec 26, 2026? (47° to 48°)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `8019` | Expires `38.26h`  
  * **Oracle Proof:** NWS KMDW forecast high (2026-12-26) is 44.0F; bracket 47.0F-48.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC2918-T82.99`](https://kalshi.com/markets/kxwti-26dec2918) — Will the WTI crude oil settlement price be above 82.99 USD/Bbl on Dec 29, 2026? (Above $82.99)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `13c` / No Bid `83c` | Spread `4c` | Book Depth `2571` | Expires `89.76h`  
  * **Oracle Proof:** Independent longshot bid at 13c Yes (83c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXUAEPLGAME-26DEC30SAHITT-ITT`](https://kalshi.com/markets/kxuaeplgame-26dec30sahitt) — Ittihad Kalba wins (Ittihad Kalba)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `39538` | Expires `106.18h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHCHI-26DEC26-B47.5](https://kalshi.com/markets/kxhighchi-26dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 8019 | +21.95% | 38.26h |
| 2 | [KXRAINNYE-31DEC26-HOU](https://kalshi.com/markets/kxrainnye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 9822 | +21.95% | 153.26h |
| 3 | [KXRAINNYE-31DEC26-MKE](https://kalshi.com/markets/kxrainnye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 6643 | +19.05% | 153.26h |
| 4 | [KXRAINPVDM-26DEC-11](https://kalshi.com/markets/kxrainpvdm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 3023 | +19.05% | 167.26h |
| 5 | [KXRAINWPBM-26DEC-8](https://kalshi.com/markets/kxrainwpbm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 3913 | +19.05% | 167.26h |
| 6 | [KXRAINLAXM-26DEC-6](https://kalshi.com/markets/kxrainlaxm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 25587 | +17.65% | 167.26h |
| 7 | [KXSNOWNYE-31DEC26-IND](https://kalshi.com/markets/kxsnownye-31dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 7356 | +13.64% | 153.26h |
| 8 | [KXRAINORLM-26DEC-4](https://kalshi.com/markets/kxrainorlm-26dec) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 3232 | +21.95% | 167.26h |
| 9 | [KXWTI-26DEC2918-T82.99](https://kalshi.com/markets/kxwti-26dec2918) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 2571 | +19.05% | 89.76h |
| 10 | [KXUAEPLGAME-26DEC30SAHITT-ITT](https://kalshi.com/markets/kxuaeplgame-26dec30sahitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 39538 | +20.48% | 106.18h |
| 11 | [KXEPSTEINLIST-27JAN-LDIC](https://kalshi.com/markets/kxepsteinlist-27jan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 69766 | +21.95% | 153.26h |
| 12 | [KXUAEPLGAME-26DEC29AINAJM-TIE](https://kalshi.com/markets/kxuaeplgame-26dec29ainajm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 33748 | +19.05% | 85.01h |
| 13 | [KXNOTE10Y-26DEC31-T5.09](https://kalshi.com/markets/kxnote10y-26dec31) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 43854 | +21.95% | 133.26h |
| 14 | [KXBIGGESTQUAKEMONTH-31DEC26-7.2](https://kalshi.com/markets/kxbiggestquakemonth-31dec26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 13924 | +21.95% | 153.26h |
| 15 | [KXEGYPLGAME-26DEC29DEGASY-ASY](https://kalshi.com/markets/kxegyplgame-26dec29degasy) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 47336 | +19.05% | 84.26h |
| 16 | [KXUAEPLGAME-26DEC30ALWHAT-TIE](https://kalshi.com/markets/kxuaeplgame-26dec30alwhat) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 32443 | +20.48% | 106.18h |
| 17 | [KXLIGAPORTUGALSPREAD-26DEC28CSMBRA-BRA3](https://kalshi.com/markets/kxligaportugalspread-26dec28csmbra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 12205 | +14.94% | 64.26h |
| 18 | [KXAPRPOTUS-27JAN01-38.2](https://kalshi.com/markets/kxaprpotus-27jan01) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 40727 | +20.48% | 154.26h |
| 19 | [KXMODELHIGH-27-1550-CHAT](https://kalshi.com/markets/kxmodelhigh-27-1550) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 55272 | +21.95% | 153.26h |
| 20 | [KXSOLD-27JAN0117-T64.9999](https://kalshi.com/markets/kxsold-27jan0117) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 133756 | +19.05% | 160.35h |
| 21 | [KXUAEPLGAME-26DEC29AINAJM-AJM](https://kalshi.com/markets/kxuaeplgame-26dec29ainajm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 29697 | +12.36% | 85.01h |
| 22 | [KXBIGGESTQUAKEMONTH-31DEC26-7.4](https://kalshi.com/markets/kxbiggestquakemonth-31dec26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 9362 | +14.94% | 153.26h |
| 23 | [KXPCSALAW-26DEC-27JAN01](https://kalshi.com/markets/kxpcsalaw-26dec) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 68573 | +21.95% | 153.26h |
| 24 | [KXISRPLGAME-26DEC29PETMAH-PET](https://kalshi.com/markets/kxisrplgame-26dec29petmah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 21690 | +14.94% | 87.01h |
| 25 | [KXUAEPLGAME-26DEC30JAZBNY-BNY](https://kalshi.com/markets/kxuaeplgame-26dec30jazbny) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 25902 | +16.28% | 109.01h |
