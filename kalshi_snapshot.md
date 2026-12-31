# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-31T06:07:38.020964+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `8665`
* **In Expiration Window (8h - 168h):** `894` (Bucket A: `70`, Bucket B: `331`, Bucket C: `493`)
* **Passed Preliminary Two-Sided Quote Gate:** `89` (A: `11`, B: `34`, C: `44`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `89`
* **Passed Bucket Spread & Depth Gate:** `10` (A: `2`, B: `3`, C: `5`)
* **Passed Strike-vs-Oracle Tail Gate:** `8` (A: `0`, B: `3`, C: `5`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-27JAN0418-T81.99`](https://kalshi.com/markets/kxwti-27jan0418) — Will the WTI crude oil settlement price be above 81.99 USD/Bbl on Jan 4, 2027? (Above $81.99)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `81c` | Spread `4c` | Book Depth `79728` | Expires `113.37h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (81c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXISRPLGAME-27JAN03HBSPET-TIE`](https://kalshi.com/markets/kxisrplgame-27jan03hbspet) — Tie is the result (Tie)  
  * **Action:** Buy No (Limit) @ **87c** x **11 contracts** (Risk `$9.57` to win `$1.43` / `+14.94%`)  
  * **Book:** Yes Bid `11c` / No Bid `86c` | Spread `3c` | Book Depth `21270` | Expires `87.12h`  
  * **Oracle Proof:** Independent longshot bid at 11c Yes (86c No bid, 3c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-27JAN0418-T81.99](https://kalshi.com/markets/kxwti-27jan0418) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 79728 | +21.95% | 113.37h |
| 2 | [KXUSDCADEVENT-06JAN270930-T14500](https://kalshi.com/markets/kxusdcadevent-06jan270930) | BUCKET_B_MACRO_ENERGY_COMMODITY | 8c | 82c | **83c** | **12** (`$9.96`) | 10c | 1201 | +20.48% | 152.37h |
| 3 | [KXUSDCADEVENT-06JAN270930-T14525](https://kalshi.com/markets/kxusdcadevent-06jan270930) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 87c | **88c** | **11** (`$9.68`) | 10c | 1207 | +13.64% | 152.37h |
| 4 | [KXISRPLGAME-27JAN03HBSPET-TIE](https://kalshi.com/markets/kxisrplgame-27jan03hbspet) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 21270 | +14.94% | 87.12h |
| 5 | [KXLIGUE1TOTAL-27JAN03RCLPSG-6](https://kalshi.com/markets/kxligue1total-27jan03rclpsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 34118 | +14.94% | 89.62h |
| 6 | [KXRT-PEN-25](https://kalshi.com/markets/kxrt-pen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 87c | **88c** | **11** (`$9.68`) | 4c | 113970 | +13.64% | 104.87h |
| 7 | [KXISRPLGAME-27JAN03HBSPET-PET](https://kalshi.com/markets/kxisrplgame-27jan03hbspet) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 27966 | +8.7% | 87.12h |
| 8 | [KXAUDUSDEVENT-05JAN272030-T06560](https://kalshi.com/markets/kxaudusdevent-05jan272030) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 86c | **87c** | **11** (`$9.57`) | 9c | 1235 | +14.94% | 139.37h |
