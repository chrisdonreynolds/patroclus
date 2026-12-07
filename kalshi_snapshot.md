# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-07T07:57:27.957171+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12255`
* **In Expiration Window (8h - 168h):** `5018` (Bucket A: `66`, Bucket B: `278`, Bucket C: `4674`)
* **Passed Preliminary Two-Sided Quote Gate:** `798` (A: `11`, B: `47`, C: `740`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `798`
* **Passed Bucket Spread & Depth Gate:** `244` (A: `1`, B: `3`, C: `240`)
* **Passed Strike-vs-Oracle Tail Gate:** `243` (A: `0`, B: `3`, C: `240`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC0814-T86.49`](https://kalshi.com/markets/kxwti-26dec0814) — Will the WTI crude oil settlement price be above 86.49 USD/Bbl on Dec 8, 2026? (Above $86.49)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `14c` / No Bid `82c` | Spread `4c` | Book Depth `75889` | Expires `35.54h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (82c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXEFLTROPHYGAME-26DEC08STOPVA-TIE`](https://kalshi.com/markets/kxefltrophygame-26dec08stopva) — Reg Time: Tie is the result (Reg Time: Tie)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `32941` | Expires `38.04h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26DEC0814-T86.49](https://kalshi.com/markets/kxwti-26dec0814) | BUCKET_B_MACRO_ENERGY_COMMODITY | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 75889 | +20.48% | 35.54h |
| 2 | [KXWTI-26DEC0814-T86.99](https://kalshi.com/markets/kxwti-26dec0814) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 87c | **88c** | **11** (`$9.68`) | 4c | 23757 | +13.64% | 35.54h |
| 3 | [KXEFLTROPHYGAME-26DEC08STOPVA-TIE](https://kalshi.com/markets/kxefltrophygame-26dec08stopva) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 32941 | +21.95% | 38.04h |
| 4 | [KXENGNLGAME-26DEC08HTOWOK-WOK](https://kalshi.com/markets/kxengnlgame-26dec08htowok) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 17056 | +21.95% | 38.79h |
| 5 | [KXEFLTROPHYGAME-26DEC08CHEOLD-OLD](https://kalshi.com/markets/kxefltrophygame-26dec08cheold) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 17347 | +21.95% | 38.04h |
| 6 | [KXLALIGATEAMTOTAL-26DEC07SEVMCF-MCF2](https://kalshi.com/markets/kxlaligateamtotal-26dec07sevmcf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 56133 | +21.95% | 15.04h |
| 7 | [KXAFCCLSPREAD-26DEC08AASSAH-AAS3](https://kalshi.com/markets/kxafcclspread-26dec08aassah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 3404 | +21.95% | 38.29h |
| 8 | [KXENGNLGAME-26DEC08SOUBOS-TIE](https://kalshi.com/markets/kxengnlgame-26dec08soubos) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 20998 | +21.95% | 38.79h |
| 9 | [KXCBAGAME-26DEC090635NANQIN-NAN](https://kalshi.com/markets/kxcbagame-26dec090635nanqin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 5801 | +20.48% | 54.63h |
| 10 | [KXAFCCLGAME-26DEC08AASSAH-SAH](https://kalshi.com/markets/kxafcclgame-26dec08aassah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 62920 | +21.95% | 37.29h |
| 11 | [KXAFCCL1H-26DEC08AASSAH-SAH](https://kalshi.com/markets/kxafccl1h-26dec08aassah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 2850 | +19.05% | 37.29h |
| 12 | [KXEUROCUPGAME-26DEC091400UNCREV-UNC](https://kalshi.com/markets/kxeurocupgame-26dec091400uncrev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 42347 | +21.95% | 62.04h |
| 13 | [KXINTLFRIENDLYGAME-26DEC09PERPAN-PAN](https://kalshi.com/markets/kxintlfriendlygame-26dec09perpan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 79775 | +21.95% | 66.04h |
| 14 | [KXUECLTOTAL-26DEC10AGFTWE-5](https://kalshi.com/markets/kxuecltotal-26dec10agftwe) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 7974 | +21.95% | 88.04h |
| 15 | [KXAFCCL1HTOTAL-26DEC08AASSAH-3](https://kalshi.com/markets/kxafccl1htotal-26dec08aassah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 1787 | +20.48% | 38.29h |
| 16 | [KXATPCHALLENGERMATCH-26DEC07COUCAM-CAM](https://kalshi.com/markets/kxatpchallengermatch-26dec07coucam) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 70778 | +16.28% | 10.38h |
| 17 | [KXUELSPREAD-26DEC10RSCTSG-TSG2](https://kalshi.com/markets/kxuelspread-26dec10rsctsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 15359 | +21.95% | 85.79h |
| 18 | [KXENGNLGAME-26DEC08BORSUT-TIE](https://kalshi.com/markets/kxengnlgame-26dec08borsut) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 24153 | +19.05% | 38.04h |
| 19 | [KXEFLCHAMPIONSHIPSPREAD-26DEC08MILSHU-MIL2](https://kalshi.com/markets/kxeflchampionshipspread-26dec08milshu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 7825 | +20.48% | 39.79h |
| 20 | [KXABAGAME-26DEC081200BCKBRA-BCK](https://kalshi.com/markets/kxabagame-26dec081200bckbra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 71600 | +21.95% | 36.04h |
| 21 | [KXUELTOTAL-26DEC10RENDIN-5](https://kalshi.com/markets/kxueltotal-26dec10rendin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 6611 | +21.95% | 85.79h |
| 22 | [KXEFLCHAMPIONSHIPTOTAL-26DEC08BLANOR-5](https://kalshi.com/markets/kxeflchampionshiptotal-26dec08blanor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 30041 | +19.05% | 39.79h |
| 23 | [KXUELTOTAL-26DEC10RSOTOR-6](https://kalshi.com/markets/kxueltotal-26dec10rsotor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 15132 | +21.95% | 88.04h |
| 24 | [KXEUROLEAGUEGAME-26DEC101300BVGZAL-BVG](https://kalshi.com/markets/kxeuroleaguegame-26dec101300bvgzal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 26308 | +21.95% | 85.04h |
| 25 | [KXUELSPREAD-26DEC10LPOFTC-FTC2](https://kalshi.com/markets/kxuelspread-26dec10lpoftc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 14364 | +20.48% | 88.04h |
