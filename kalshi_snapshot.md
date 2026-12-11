# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-11T14:56:49.193360+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9374`
* **In Expiration Window (8h - 168h):** `2004` (Bucket A: `54`, Bucket B: `65`, Bucket C: `1885`)
* **Passed Preliminary Two-Sided Quote Gate:** `194` (A: `9`, B: `24`, C: `161`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `194`
* **Passed Bucket Spread & Depth Gate:** `49` (A: `3`, B: `7`, C: `39`)
* **Passed Strike-vs-Oracle Tail Gate:** `47` (A: `1`, B: `7`, C: `39`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHCHI-26DEC11-B45.5`](https://kalshi.com/markets/kxhighchi-26dec11) — Will the maximum temperature be 45-46° on Dec 11, 2026? (45° to 46°)  
  * **Action:** Buy No (Limit) @ **91c** x **10 contracts** (Risk `$9.10` to win `$0.90` / `+9.89%`)  
  * **Book:** Yes Bid `8c` / No Bid `90c` | Spread `2c` | Book Depth `11389` | Expires `29.05h`  
  * **Oracle Proof:** NWS KMDW forecast high (2026-12-11) is 42.0F; bracket 45.0F-46.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1414-T78.49`](https://kalshi.com/markets/kxwti-26dec1414) — Will the WTI crude oil settlement price be above 78.49 USD/Bbl on Dec 14, 2026? (Above $78.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `81c` | Spread `4c` | Book Depth `20704` | Expires `76.55h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (81c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXRT-ZER-55`](https://kalshi.com/markets/kxrt-zer) — ZERO A.D.: The Birth of Christ Rotten Tomatoes score? (Above 55)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `46196` | Expires `72.05h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 18 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHCHI-26DEC11-B45.5](https://kalshi.com/markets/kxhighchi-26dec11) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 11389 | +9.89% | 29.05h |
| 2 | [KXWTI-26DEC1414-T78.49](https://kalshi.com/markets/kxwti-26dec1414) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 20704 | +21.95% | 76.55h |
| 3 | [KXWTI-26DEC1414-T78.99](https://kalshi.com/markets/kxwti-26dec1414) | BUCKET_B_MACRO_ENERGY_COMMODITY | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 20236 | +14.94% | 76.55h |
| 4 | [KXUSDCADEVENT-18DEC260930-T14500](https://kalshi.com/markets/kxusdcadevent-18dec260930) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 84c | **85c** | **11** (`$9.35`) | 7c | 582 | +17.65% | 167.55h |
| 5 | [KXUSDCADEVENT-18DEC260930-T14525](https://kalshi.com/markets/kxusdcadevent-18dec260930) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 88c | **89c** | **11** (`$9.79`) | 6c | 1206 | +12.36% | 167.55h |
| 6 | [KXRT-ZER-55](https://kalshi.com/markets/kxrt-zer) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 46196 | +21.95% | 72.05h |
| 7 | [KXUKRPLGAME-26DEC14KARKRY-TIE](https://kalshi.com/markets/kxukrplgame-26dec14karkry) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 16412 | +21.95% | 76.05h |
| 8 | [KXHUNNB1GAME-26DEC14FTCPUS-TIE](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 20487 | +21.95% | 78.55h |
| 9 | [KXSUPERLIGGAME-26DEC14GAZBES-GAZ](https://kalshi.com/markets/kxsuperliggame-26dec14gazbes) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 65651 | +19.05% | 77.05h |
| 10 | [KXLALIGASPREAD-26DEC14ESPRCC-ESP2](https://kalshi.com/markets/kxlaligaspread-26dec14esprcc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 26415 | +19.05% | 81.05h |
| 11 | [KXHNLGAME-26DEC14LOKDIN-TIE](https://kalshi.com/markets/kxhnlgame-26dec14lokdin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 22768 | +19.05% | 77.05h |
| 12 | [KXHUNNB1GAME-26DEC14FTCPUS-PUS](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 15883 | +19.05% | 78.55h |
| 13 | [KXLIGAPORTUGALGAME-26DEC14BENBRA-BRA](https://kalshi.com/markets/kxligaportugalgame-26dec14benbra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 95710 | +14.94% | 80.3h |
| 14 | [KX10YRRATEEVENT-16DEC260845-T497](https://kalshi.com/markets/kx10yrrateevent-16dec260845) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 82c | **83c** | **12** (`$9.96`) | 6c | 460 | +20.48% | 118.8h |
| 15 | [KXEGYPLGAME-26DEC14PYRNBE-NBE](https://kalshi.com/markets/kxegyplgame-26dec14pyrnbe) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 87c | **88c** | **11** (`$9.68`) | 4c | 52462 | +13.64% | 78.05h |
| 16 | [KXUKRPLGAME-26DEC14KARKRY-KRY](https://kalshi.com/markets/kxukrplgame-26dec14karkry) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 85c | **86c** | **11** (`$9.46`) | 5c | 16401 | +16.28% | 76.05h |
| 17 | [KXSILVEREVENT-18DEC260300-T46000](https://kalshi.com/markets/kxsilverevent-18dec260300) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 1026 | +21.95% | 161.05h |
| 18 | [KXSILVEREVENT-17DEC260930-T46000](https://kalshi.com/markets/kxsilverevent-17dec260930) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 81c | **82c** | **12** (`$9.84`) | 7c | 926 | +21.95% | 143.55h |
| 19 | [KXHNLGAME-26DEC14LOKDIN-LOK](https://kalshi.com/markets/kxhnlgame-26dec14lokdin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 26591 | +8.7% | 77.05h |
| 20 | [KXIDNSLGAME-26DEC14PBASLE-TIE](https://kalshi.com/markets/kxidnslgame-26dec14pbasle) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 84c | **85c** | **11** (`$9.35`) | 7c | 17767 | +17.65% | 72.05h |
| 21 | [KXGOLDEVENT-17DEC260800-T380000](https://kalshi.com/markets/kxgoldevent-17dec260800) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 80c | **82c** | **12** (`$9.84`) | 8c | 962 | +21.95% | 142.05h |
| 22 | [KXSILVEREVENT-17DEC260800-T46000](https://kalshi.com/markets/kxsilverevent-17dec260800) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 82c | **83c** | **12** (`$9.96`) | 7c | 926 | +20.48% | 142.05h |
| 23 | [KXEGYPLGAME-26DEC14AHLASY-TIE](https://kalshi.com/markets/kxegyplgame-26dec14ahlasy) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 85c | **86c** | **11** (`$9.46`) | 5c | 16987 | +16.28% | 78.05h |
| 24 | [KXIDNSLGAME-26DEC14PBASLE-SLE](https://kalshi.com/markets/kxidnslgame-26dec14pbasle) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 18600 | +9.89% | 72.05h |
| 25 | [KXIDNSLGAME-26DEC14PKEPJE-PJE](https://kalshi.com/markets/kxidnslgame-26dec14pkepje) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 87c | **88c** | **11** (`$9.68`) | 7c | 17753 | +13.64% | 72.05h |
