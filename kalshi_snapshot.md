# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-24T09:46:57.020676+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `10537`
* **In Expiration Window (8h - 168h):** `2354` (Bucket A: `59`, Bucket B: `81`, Bucket C: `2214`)
* **Passed Preliminary Two-Sided Quote Gate:** `264` (A: `16`, B: `11`, C: `237`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `264`
* **Passed Bucket Spread & Depth Gate:** `84` (A: `4`, B: `4`, C: `76`)
* **Passed Strike-vs-Oracle Tail Gate:** `82` (A: `2`, B: `4`, C: `76`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXLOWTNYC-26NOV24-B36.5`](https://kalshi.com/markets/kxlowtnyc-26nov24) — Will the minimum temperature be 36-37° on Nov 24, 2026? (36° to 37°)  
  * **Action:** Buy No (Limit) @ **86c** x **11 contracts** (Risk `$9.46` to win `$1.54` / `+16.28%`)  
  * **Book:** Yes Bid `8c` / No Bid `85c` | Spread `7c` | Book Depth `8958` | Expires `34.22h`  
  * **Oracle Proof:** NWS KNYC forecast low (2026-11-24) is 40.0F; bracket 36.0F-37.0F sits -3.0F below forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV2514-T81.99`](https://kalshi.com/markets/kxwti-26nov2514) — Will the WTI crude oil settlement price be above 81.99 USD/Bbl on Nov 25, 2026? (Above $81.99)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `14c` / No Bid `82c` | Spread `4c` | Book Depth `20088` | Expires `33.72h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (82c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXLIGAPORTUGALGAME-26NOV28VITESA-ESA`](https://kalshi.com/markets/kxligaportugalgame-26nov28vitesa) — Estrela Amadora wins (Estrela Amadora)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `61427` | Expires `109.72h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXLOWTNYC-26NOV24-B36.5](https://kalshi.com/markets/kxlowtnyc-26nov24) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 85c | **86c** | **11** (`$9.46`) | 7c | 8958 | +16.28% | 34.22h |
| 2 | [KXRAINNAPAM-01NOV26-30NOV26-T6](https://kalshi.com/markets/kxrainnapam-01nov26-30nov26) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 86c | **87c** | **11** (`$9.57`) | 9c | 6960 | +14.94% | 166.22h |
| 3 | [KXWTI-26NOV2514-T81.99](https://kalshi.com/markets/kxwti-26nov2514) | BUCKET_B_MACRO_ENERGY_COMMODITY | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 20088 | +20.48% | 33.72h |
| 4 | [KXWTI-26NOV2514-T82.49](https://kalshi.com/markets/kxwti-26nov2514) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 87c | **88c** | **11** (`$9.68`) | 4c | 16955 | +13.64% | 33.72h |
| 5 | [KXLIGAPORTUGALGAME-26NOV28VITESA-ESA](https://kalshi.com/markets/kxligaportugalgame-26nov28vitesa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 61427 | +21.95% | 109.72h |
| 6 | [KXLIGUE1TOTAL-26NOV28NICEST-5](https://kalshi.com/markets/kxligue1total-26nov28nicest) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 17929 | +21.95% | 109.97h |
| 7 | [KXSAUDIPLGAME-26NOV28AASALT-ALT](https://kalshi.com/markets/kxsaudiplgame-26nov28aasalt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 68742 | +19.05% | 106.72h |
| 8 | [KXBUNDESLIGASPREAD-26NOV28VFBSGE-VFB3](https://kalshi.com/markets/kxbundesligaspread-26nov28vfbsge) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 51611 | +21.95% | 107.72h |
| 9 | [KXROML1GAME-26NOV28FCSBCSI-TIE](https://kalshi.com/markets/kxroml1game-26nov28fcsbcsi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 14609 | +17.65% | 107.22h |
| 10 | [KXMLSSPREAD-26NOV28CLTCHI-CLT2](https://kalshi.com/markets/kxmlsspread-26nov28cltchi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 30814 | +20.48% | 107.72h |
| 11 | [KXLIGUE1TOTAL-26NOV28HACRCS-5](https://kalshi.com/markets/kxligue1total-26nov28hacrcs) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 18077 | +21.95% | 109.97h |
| 12 | [KXMLSTOTAL-26NOV28CLTCHI-6](https://kalshi.com/markets/kxmlstotal-26nov28cltchi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 14861 | +20.48% | 107.72h |
| 13 | [KXSVK1LGAME-26NOV28SLOKOS-KOS](https://kalshi.com/markets/kxsvk1lgame-26nov28slokos) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 13381 | +21.95% | 106.22h |
| 14 | [KXCHLLDPGAME-26NOV28CCDLS-TIE](https://kalshi.com/markets/kxchlldpgame-26nov28ccdls) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 38354 | +21.95% | 112.72h |
| 15 | [KXAUTBUNDESGAME-26NOV28ALUSCR-TIE](https://kalshi.com/markets/kxautbundesgame-26nov28aluscr) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 16037 | +19.05% | 107.72h |
| 16 | [KXBELGIANPLGAME-26NOV28RCHBEV-BEV](https://kalshi.com/markets/kxbelgianplgame-26nov28rchbev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 47681 | +19.05% | 108.97h |
| 17 | [KXCHLLDPGAME-26NOV28CCDLS-DLS](https://kalshi.com/markets/kxchlldpgame-26nov28ccdls) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 33170 | +20.48% | 112.72h |
| 18 | [KXAUTBUNDESGAME-26NOV28ALUSCR-ALU](https://kalshi.com/markets/kxautbundesgame-26nov28aluscr) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 14222 | +12.36% | 107.72h |
| 19 | [KXLIGUE1SPREAD-26NOV28HACRCS-HAC2](https://kalshi.com/markets/kxligue1spread-26nov28hacrcs) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 16825 | +14.94% | 109.97h |
| 20 | [KXUST5AM-26NOV30-T4.83](https://kalshi.com/markets/kxust5am-26nov30) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 3746 | +21.95% | 154.72h |
| 21 | [KXUST10AM-26NOV30-T5.00](https://kalshi.com/markets/kxust10am-26nov30) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 9926 | +21.95% | 154.72h |
| 22 | [KXMLSSPREAD-26NOV28LAFCSTL-LAFC3](https://kalshi.com/markets/kxmlsspread-26nov28lafcstl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 3030 | +19.05% | 115.72h |
| 23 | [KX30YRDIRLM-26NOV30L-T5.20](https://kalshi.com/markets/kx30yrdirlm-26nov30l) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 8128 | +19.05% | 154.72h |
| 24 | [KXSERIEASPREAD-26NOV29UDIFIO-UDI2](https://kalshi.com/markets/kxserieaspread-26nov29udifio) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 17733 | +14.94% | 125.72h |
| 25 | [KXMLSSPREAD-26NOV28CINNSH-CIN2](https://kalshi.com/markets/kxmlsspread-26nov28cinnsh) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 3892 | +19.05% | 113.72h |
