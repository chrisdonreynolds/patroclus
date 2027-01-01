# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2027-01-01T06:42:13.025831+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `8805`
* **In Expiration Window (8h - 168h):** `1330` (Bucket A: `70`, Bucket B: `345`, Bucket C: `915`)
* **Passed Preliminary Two-Sided Quote Gate:** `114` (A: `14`, B: `35`, C: `65`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `114`
* **Passed Bucket Spread & Depth Gate:** `20` (A: `3`, B: `8`, C: `9`)
* **Passed Strike-vs-Oracle Tail Gate:** `17` (A: `0`, B: `8`, C: `9`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-27JAN0518-T83.49`](https://kalshi.com/markets/kxwti-27jan0518) — Will the WTI crude oil settlement price be above 83.49 USD/Bbl on Jan 5, 2027? (Above $83.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `81c` | Spread `4c` | Book Depth `3068` | Expires `112.8h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (81c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSERIEASPREAD-27JAN05GENMON-GEN2`](https://kalshi.com/markets/kxserieaspread-27jan05genmon) — Genoa wins by more than 1.5 goals? (Genoa wins by more than 1.5 goals)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `28904` | Expires `110.8h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 4 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-27JAN0518-T83.49](https://kalshi.com/markets/kxwti-27jan0518) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 3068 | +21.95% | 112.8h |
| 2 | [KXWTI-27JAN0518-T83.99](https://kalshi.com/markets/kxwti-27jan0518) | BUCKET_B_MACRO_ENERGY_COMMODITY | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 2473 | +17.65% | 112.8h |
| 3 | [KXSERIEASPREAD-27JAN05GENMON-GEN2](https://kalshi.com/markets/kxserieaspread-27jan05genmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 28904 | +20.48% | 110.8h |
| 4 | [KXSERIEASPREAD-27JAN05GENMON-MON2](https://kalshi.com/markets/kxserieaspread-27jan05genmon) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 25487 | +12.36% | 110.8h |
| 5 | [KXSOLEVENT-07JAN270930-T6500](https://kalshi.com/markets/kxsolevent-07jan270930) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 81c | **82c** | **12** (`$9.84`) | 8c | 5938 | +21.95% | 151.8h |
| 6 | [KXEGYPLGAME-27JAN05GOUAHL-GOU](https://kalshi.com/markets/kxegyplgame-27jan05gouahl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 51083 | +8.7% | 107.3h |
| 7 | [KXVTBGAME-27JAN040900MBACMO-MBA](https://kalshi.com/markets/kxvtbgame-27jan040900mbacmo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 88c | **89c** | **11** (`$9.79`) | 6c | 7468 | +12.36% | 82.3h |
| 8 | [KXVTBGAME-27JAN040430UNIDIN-DIN](https://kalshi.com/markets/kxvtbgame-27jan040430unidin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 82c | **83c** | **12** (`$9.96`) | 12c | 5080 | +20.48% | 77.8h |
| 9 | [KXABAGAME-27JAN041030VIEDUB-VIE](https://kalshi.com/markets/kxabagame-27jan041030viedub) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 87c | **88c** | **11** (`$9.68`) | 8c | 20115 | +13.64% | 83.8h |
| 10 | [KXSERIEASPREAD-27JAN05VENROM-VEN2](https://kalshi.com/markets/kxserieaspread-27jan05venrom) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 4c | 94c | **95c** | **10** (`$9.50`) | 2c | 78150 | +5.26% | 110.8h |
