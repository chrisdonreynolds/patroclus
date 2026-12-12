# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-12T14:43:59.979327+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12799`
* **In Expiration Window (8h - 168h):** `5581` (Bucket A: `54`, Bucket B: `122`, Bucket C: `5405`)
* **Passed Preliminary Two-Sided Quote Gate:** `1169` (A: `6`, B: `32`, C: `1131`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `1169`
* **Passed Bucket Spread & Depth Gate:** `134` (A: `1`, B: `0`, C: `133`)
* **Passed Strike-vs-Oracle Tail Gate:** `134` (A: `1`, B: `0`, C: `133`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXLOWTNYC-26DEC12-B36.5`](https://kalshi.com/markets/kxlowtnyc-26dec12) — Will the minimum temperature be 36-37° on Dec 12, 2026? (36° to 37°)  
  * **Action:** Buy No (Limit) @ **94c** x **10 contracts** (Risk `$9.40` to win `$0.60` / `+6.38%`)  
  * **Book:** Yes Bid `4c` / No Bid `93c` | Spread `3c` | Book Depth `3720` | Expires `29.27h`  
  * **Oracle Proof:** NWS KNYC forecast low (2026-12-12) is 40.0F; bracket 36.0F-37.0F sits -3.0F below forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXLIGUE11HSCORE-26DEC13RENASM-REN1ASM0`](https://kalshi.com/markets/kxligue11hscore-26dec13renasm) — Will the 1st half score be Stade Rennais FC wins 1-0? (Stade Rennais FC wins 1H 1-0)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `10299` | Expires `28.52h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 15 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXLOWTNYC-26DEC12-B36.5](https://kalshi.com/markets/kxlowtnyc-26dec12) | BUCKET_A_WEATHER_ATMOSPHERIC | 4c | 93c | **94c** | **10** (`$9.40`) | 3c | 3720 | +6.38% | 29.27h |
| 2 | [KXLIGUE11HSCORE-26DEC13RENASM-REN1ASM0](https://kalshi.com/markets/kxligue11hscore-26dec13renasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 10299 | +21.95% | 28.52h |
| 3 | [KXLIGUE1TEAMTOTAL-26DEC13RENASM-ASM3](https://kalshi.com/markets/kxligue1teamtotal-26dec13renasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 13980 | +21.95% | 28.52h |
| 4 | [KXHUNNB1GAME-26DEC14FTCPUS-TIE](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 30757 | +20.48% | 54.77h |
| 5 | [KXLALIGA1HSCORE-26DEC13RMAOSA-RMA0OSA0](https://kalshi.com/markets/kxlaliga1hscore-26dec13rmaosa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 10378 | +21.95% | 32.27h |
| 6 | [KXLIGUE11HSCORE-26DEC13RENASM-REN0ASM1](https://kalshi.com/markets/kxligue11hscore-26dec13renasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 10252 | +19.05% | 28.52h |
| 7 | [KXSERIEATEAMTOTAL-26DEC13NAPACM-NAP3](https://kalshi.com/markets/kxserieateamtotal-26dec13napacm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 14864 | +21.95% | 32.02h |
| 8 | [KXIDNSLGAME-26DEC16PEJMAU-TIE](https://kalshi.com/markets/kxidnslgame-26dec16pejmau) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 38461 | +19.05% | 92.77h |
| 9 | [KXSUPERLIGGAME-26DEC14GAZBES-GAZ](https://kalshi.com/markets/kxsuperliggame-26dec14gazbes) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 62323 | +19.05% | 53.27h |
| 10 | [KXLIGUE11HSCORE-26DEC13OLOLM-OL0OLM1](https://kalshi.com/markets/kxligue11hscore-26dec13ololm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 10560 | +17.65% | 32.02h |
| 11 | [KXUKRPLGAME-26DEC14KARKRY-KRY](https://kalshi.com/markets/kxukrplgame-26dec14karkry) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 21579 | +16.28% | 52.27h |
| 12 | [KXLIGUE1TEAMTOTAL-26DEC13OLOLM-OLM3](https://kalshi.com/markets/kxligue1teamtotal-26dec13ololm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 14237 | +14.94% | 32.02h |
| 13 | [KXLALIGASPREAD-26DEC14ESPRCC-ESP2](https://kalshi.com/markets/kxlaligaspread-26dec14esprcc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 35278 | +19.05% | 57.27h |
| 14 | [KXUECLGAME-26DEC17KAASKB-SKB](https://kalshi.com/markets/kxueclgame-26dec17kaaskb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 28721 | +21.95% | 128.27h |
| 15 | [KXLALIGATEAMTOTAL-26DEC13RMAOSA-OSA2](https://kalshi.com/markets/kxlaligateamtotal-26dec13rmaosa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 20255 | +14.94% | 32.27h |
| 16 | [KXSAUDIPLGAME-26DEC15AASITT-TIE](https://kalshi.com/markets/kxsaudiplgame-26dec15aasitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 44694 | +20.48% | 77.77h |
| 17 | [KXLIGAMXSCORE-26DEC13CDGCRA-CDG1CRA1](https://kalshi.com/markets/kxligamxscore-26dec13cdgcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 10699 | +14.94% | 38.38h |
| 18 | [KXHNLGAME-26DEC14LOKDIN-TIE](https://kalshi.com/markets/kxhnlgame-26dec14lokdin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 30539 | +16.28% | 53.27h |
| 19 | [KXHUNNB1GAME-26DEC14FTCPUS-PUS](https://kalshi.com/markets/kxhunnb1game-26dec14ftcpus) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 22824 | +19.05% | 54.77h |
| 20 | [KXLIGAMX1HSCORE-26DEC13CDGCRA-CDG0CRA1](https://kalshi.com/markets/kxligamx1hscore-26dec13cdgcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 6168 | +19.05% | 38.38h |
| 21 | [KXLIGAMXTOTAL-26DEC13CDGCRA-5](https://kalshi.com/markets/kxligamxtotal-26dec13cdgcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 24796 | +14.94% | 39.38h |
| 22 | [KXLIGAMX1HTOTAL-26DEC13CDGCRA-3](https://kalshi.com/markets/kxligamx1htotal-26dec13cdgcra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 16480 | +13.64% | 39.38h |
| 23 | [KXLALIGAFTTS-26DEC13RMAOSA-OSA](https://kalshi.com/markets/kxlaligaftts-26dec13rmaosa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 82c | **83c** | **12** (`$9.96`) | 6c | 10480 | +20.48% | 32.27h |
| 24 | [KXIDNSLGAME-26DEC14PBASLE-TIE](https://kalshi.com/markets/kxidnslgame-26dec14pbasle) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 17245 | +16.28% | 48.27h |
| 25 | [KXSERIEA1HSCORE-26DEC13NAPACM-NAP0ACM1](https://kalshi.com/markets/kxseriea1hscore-26dec13napacm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 10026 | +21.95% | 32.02h |
