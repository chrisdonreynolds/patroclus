# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-21T05:26:23.027663+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `10415`
* **In Expiration Window (8h - 168h):** `2987` (Bucket A: `244`, Bucket B: `337`, Bucket C: `2406`)
* **Passed Preliminary Two-Sided Quote Gate:** `448` (A: `89`, B: `74`, C: `285`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `448`
* **Passed Bucket Spread & Depth Gate:** `90` (A: `33`, B: `5`, C: `52`)
* **Passed Strike-vs-Oracle Tail Gate:** `90` (A: `33`, B: `5`, C: `52`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXSNOWXMASEVE-24DEC26-STL`](https://kalshi.com/markets/kxsnowxmaseve-24dec26) — Will it snow in St. Louis on Christmas Eve? (St. Louis)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `4194` | Expires `105.56h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 24 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXAAAGASCDOK-26DEC21-LD`](https://kalshi.com/markets/kxaaagascdok-26dec21) — Will gas prices show a large decrease? (Large decrease)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `81c` | Spread `4c` | Book Depth `36` | Expires `9.56h`  
  * **Oracle Proof:** Tail longshot bid at 15c Yes (mutually exclusive event modal peak 67c Yes across 5 slices); 4c spread.
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXRT-DUNE-77`](https://kalshi.com/markets/kxrt-dune) — Dune: Part Three Rotten Tomatoes score? (Above 77)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `171564` | Expires `9.56h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 9 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXSNOWXMASEVE-24DEC26-STL](https://kalshi.com/markets/kxsnowxmaseve-24dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 4194 | +21.95% | 105.56h |
| 2 | [KXSNOWCHRISTMAS-25DEC26-PWM](https://kalshi.com/markets/kxsnowchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 7542 | +21.95% | 129.56h |
| 3 | [KXRAINCHRISTMAS-25DEC26-DTW](https://kalshi.com/markets/kxrainchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 10790 | +19.05% | 129.56h |
| 4 | [KXSNOWCHRISTMAS-25DEC26-PVD](https://kalshi.com/markets/kxsnowchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 6143 | +16.28% | 129.56h |
| 5 | [KXRAINCHRISTMAS-25DEC26-CMH](https://kalshi.com/markets/kxrainchristmas-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 5459 | +14.94% | 129.56h |
| 6 | [KXSNOWXMASSEA-25DEC26-0](https://kalshi.com/markets/kxsnowxmassea-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 2917 | +9.89% | 129.56h |
| 7 | [KXLOWTNYC-26DEC21-B36.5](https://kalshi.com/markets/kxlowtnyc-26dec21) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 86c | **87c** | **11** (`$9.57`) | 8c | 4652 | +14.94% | 38.56h |
| 8 | [KXSNOWXMASPHIL-25DEC26-0](https://kalshi.com/markets/kxsnowxmasphil-25dec26) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 85c | **86c** | **11** (`$9.46`) | 7c | 2920 | +16.28% | 129.56h |
| 9 | [KXAAAGASCDOK-26DEC21-LD](https://kalshi.com/markets/kxaaagascdok-26dec21) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 36 | +21.95% | 9.56h |
| 10 | [KXWTI-26DEC2218-T83.49](https://kalshi.com/markets/kxwti-26dec2218) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 88c | **89c** | **11** (`$9.79`) | 3c | 19641 | +12.36% | 42.06h |
| 11 | [KXWTI-26DEC2218-T83.99](https://kalshi.com/markets/kxwti-26dec2218) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 92c | **93c** | **10** (`$9.30`) | 3c | 19160 | +7.53% | 42.06h |
| 12 | [KXRT-DUNE-77](https://kalshi.com/markets/kxrt-dune) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 171564 | +20.48% | 9.56h |
| 13 | [KXITASUPERCUP1HTOTAL-26DEC22INTLAZ-3](https://kalshi.com/markets/kxitasupercup1htotal-26dec22intlaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 18084 | +20.48% | 42.56h |
| 14 | [KXEGYPLGAME-26DEC24CERAHL-CER](https://kalshi.com/markets/kxegyplgame-26dec24cerahl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 50189 | +20.48% | 87.56h |
| 15 | [KXSCOCHAMPGAME-26DEC23AYRMOR-MOR](https://kalshi.com/markets/kxscochampgame-26dec23ayrmor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 18038 | +21.95% | 65.31h |
| 16 | [KXTHAIL1GAME-26DEC22BGKCHI-CHI](https://kalshi.com/markets/kxthail1game-26dec22bgkchi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 11781 | +12.36% | 33.56h |
| 17 | [KXTRUTHSOCIAL-26DEC26-B129](https://kalshi.com/markets/kxtruthsocial-26dec26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 48576 | +19.05% | 153.56h |
| 18 | [KXALBUMRELEASEDATE-NEWFRA-26DEC26](https://kalshi.com/markets/kxalbumreleasedate-newfra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 51673 | +19.05% | 129.56h |
| 19 | [KXINLGAME-26DEC221145PETENE-PET](https://kalshi.com/markets/kxinlgame-26dec221145petene) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 7329 | +14.94% | 38.31h |
| 20 | [KXIDNSLGAME-26DEC24SAMARE-ARE](https://kalshi.com/markets/kxidnslgame-26dec24samare) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 28698 | +19.05% | 78.06h |
| 21 | [KXARGLNBGAME-26DEC221900ARJPEN-ARJ](https://kalshi.com/markets/kxarglnbgame-26dec221900arjpen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 84c | **85c** | **11** (`$9.35`) | 6c | 12289 | +17.65% | 45.56h |
| 22 | [KXITASUPERCUP1HSPREAD-26DEC22INTLAZ-INT2](https://kalshi.com/markets/kxitasupercup1hspread-26dec22intlaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 10183 | +19.05% | 42.56h |
| 23 | [KXEGYPLGAME-26DEC23MASGOU-GOU](https://kalshi.com/markets/kxegyplgame-26dec23masgou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 84c | **85c** | **11** (`$9.35`) | 5c | 30335 | +17.65% | 60.56h |
| 24 | [KXINLGAME-26DEC221200RAMNAH-RAM](https://kalshi.com/markets/kxinlgame-26dec221200ramnah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 11289 | +8.7% | 38.56h |
| 25 | [KXEGYPLGAME-26DEC23SMOPYR-SMO](https://kalshi.com/markets/kxegyplgame-26dec23smopyr) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 31558 | +14.94% | 63.56h |
