# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-29T06:58:36.784999+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11230`
* **In Expiration Window (8h - 168h):** `2881` (Bucket A: `181`, Bucket B: `353`, Bucket C: `2347`)
* **Passed Preliminary Two-Sided Quote Gate:** `406` (A: `28`, B: `78`, C: `300`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `406`
* **Passed Bucket Spread & Depth Gate:** `54` (A: `9`, B: `2`, C: `43`)
* **Passed Strike-vs-Oracle Tail Gate:** `53` (A: `8`, B: `2`, C: `43`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHCHI-26DEC29-B44.5`](https://kalshi.com/markets/kxhighchi-26dec29) — Will the maximum temperature be 44-45° on Dec 29, 2026? (44° to 45°)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `11741` | Expires `37.02h`  
  * **Oracle Proof:** NWS KMDW forecast high (2026-12-29) is 41.0F; bracket 44.0F-45.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXCBAGAME-27JAN010635SBWTIA-SBW`](https://kalshi.com/markets/kxcbagame-27jan010635sbwtia) — Sichuan Blue Whales wins (Sichuan Blue Whales)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `6c` / No Bid `81c` | Spread `13c` | Book Depth `8529` | Expires `79.61h`  
  * **Oracle Proof:** Independent longshot bid at 6c Yes (81c No bid, 13c two-sided spread across 2 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSAUDIPLTOTAL-26DEC31AKHHAZ-5`](https://kalshi.com/markets/kxsaudipltotal-26dec31akhhaz) — Will over 4.5 goals be scored? (Over 4.5 goals scored)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `28357` | Expires `60.19h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 6 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHCHI-26DEC29-B44.5](https://kalshi.com/markets/kxhighchi-26dec29) | BUCKET_A_WEATHER_ATMOSPHERIC | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 11741 | +21.95% | 37.02h |
| 2 | [KXLOWTCHI-26DEC29-B28.5](https://kalshi.com/markets/kxlowtchi-26dec29) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 86c | **87c** | **11** (`$9.57`) | 6c | 4130 | +14.94% | 37.02h |
| 3 | [KXLOWTNYC-26DEC29-B36.5](https://kalshi.com/markets/kxlowtnyc-26dec29) | BUCKET_A_WEATHER_ATMOSPHERIC | 4c | 92c | **93c** | **10** (`$9.30`) | 4c | 4160 | +7.53% | 37.02h |
| 4 | [KXRAINWKND-27JAN02-LEX](https://kalshi.com/markets/kxrainwknd-27jan02) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 87c | **88c** | **11** (`$9.68`) | 3c | 3740 | +13.64% | 166.02h |
| 5 | [KXRAINWKND-27JAN02-CMH](https://kalshi.com/markets/kxrainwknd-27jan02) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 3179 | +9.89% | 166.02h |
| 6 | [KXSNOWNYD-01JAN27-NYC](https://kalshi.com/markets/kxsnownyd-01jan27) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 82c | **83c** | **12** (`$9.96`) | 13c | 1489 | +20.48% | 104.02h |
| 7 | [KXSNOWNYD-01JAN27-TTN](https://kalshi.com/markets/kxsnownyd-01jan27) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 83c | **84c** | **11** (`$9.24`) | 14c | 1484 | +19.05% | 104.02h |
| 8 | [KXCBAGAME-27JAN010635SBWTIA-SBW](https://kalshi.com/markets/kxcbagame-27jan010635sbwtia) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 81c | **82c** | **12** (`$9.84`) | 13c | 8529 | +21.95% | 79.61h |
| 9 | [KXWTI-26DEC3018-T83.99](https://kalshi.com/markets/kxwti-26dec3018) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 94c | **95c** | **10** (`$9.50`) | 4c | 3436 | +5.26% | 40.52h |
| 10 | [KXSAUDIPLTOTAL-26DEC31AKHHAZ-5](https://kalshi.com/markets/kxsaudipltotal-26dec31akhhaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 28357 | +21.95% | 60.19h |
| 11 | [KXALEAGUEWGAME-27JAN01NEWWEL-NEW](https://kalshi.com/markets/kxaleaguewgame-27jan01newwel) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 26355 | +17.65% | 74.02h |
| 12 | [KXSCOTTISHPREMGAME-27JAN02HOMKIL-TIE](https://kalshi.com/markets/kxscottishpremgame-27jan02homkil) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 31670 | +21.95% | 107.02h |
| 13 | [KXSAUDIPLTOTAL-26DEC31ITTFAY-5](https://kalshi.com/markets/kxsaudipltotal-26dec31ittfay) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 24997 | +19.05% | 58.19h |
| 14 | [KXWT20MATCH-26DEC302030PHIIND-PHI](https://kalshi.com/markets/kxwt20match-26dec302030phiind) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 25696 | +16.28% | 46.52h |
| 15 | [KXSCOCHAMPGAME-27JAN02STEPAR-STE](https://kalshi.com/markets/kxscochampgame-27jan02stepar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 20519 | +17.65% | 107.02h |
| 16 | [KXSCOCHAMPGAME-27JAN02MORLIV-MOR](https://kalshi.com/markets/kxscochampgame-27jan02morliv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 21279 | +17.65% | 107.02h |
| 17 | [KXSCOCHAMPGAME-27JAN02RAIARB-ARB](https://kalshi.com/markets/kxscochampgame-27jan02raiarb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 21354 | +19.05% | 107.02h |
| 18 | [KXEFLCHAMPIONSHIPGAME-27JAN01BRCWHU-BRC](https://kalshi.com/markets/kxeflchampionshipgame-27jan01brcwhu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 33135 | +21.95% | 83.02h |
| 19 | [KXLIGAPORTUGALGAME-27JAN02SPOSCL-TIE](https://kalshi.com/markets/kxligaportugalgame-27jan02sposcl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 104235 | +21.95% | 112.52h |
| 20 | [KXSCOTTISHPREMGAME-27JAN02HOMKIL-KIL](https://kalshi.com/markets/kxscottishpremgame-27jan02homkil) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 34903 | +16.28% | 107.02h |
| 21 | [KXEFLCHAMPIONSHIPGAME-27JAN01NORLIC-LIC](https://kalshi.com/markets/kxeflchampionshipgame-27jan01norlic) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 83c | **84c** | **11** (`$9.24`) | 6c | 40296 | +19.05% | 83.02h |
| 22 | [KXSAUDIPLSPREAD-26DEC31AKHHAZ-HAZ2](https://kalshi.com/markets/kxsaudiplspread-26dec31akhhaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 13764 | +13.64% | 60.19h |
| 23 | [KXSAUDIPLSPREAD-26DEC31AKHHAZ-AKH3](https://kalshi.com/markets/kxsaudiplspread-26dec31akhhaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 89c | **90c** | **11** (`$9.90`) | 2c | 16711 | +11.11% | 60.19h |
| 24 | [KXITFDOUBLES-26DEC29MAUNGIOMARAH-MAUNGI](https://kalshi.com/markets/kxitfdoubles-26dec29maungiomarah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 80c | **82c** | **12** (`$9.84`) | 11c | 43303 | +21.95% | 9.02h |
| 25 | [KXSAUDIPLGAME-27JAN02QADKHA-TIE](https://kalshi.com/markets/kxsaudiplgame-27jan02qadkha) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 46815 | +14.94% | 108.52h |
