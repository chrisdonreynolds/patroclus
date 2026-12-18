# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-18T05:10:41.193031+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `8989`
* **In Expiration Window (8h - 168h):** `1752` (Bucket A: `84`, Bucket B: `350`, Bucket C: `1318`)
* **Passed Preliminary Two-Sided Quote Gate:** `200` (A: `13`, B: `94`, C: `93`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `200`
* **Passed Bucket Spread & Depth Gate:** `27` (A: `2`, B: `4`, C: `21`)
* **Passed Strike-vs-Oracle Tail Gate:** `25` (A: `0`, B: `4`, C: `21`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1818-T82.99`](https://kalshi.com/markets/kxwti-26dec1818) — Will the WTI crude oil settlement price be above 82.99 USD/Bbl on Dec 18, 2026? (Above $82.99)  
  * **Action:** Buy No (Limit) @ **95c** x **10 contracts** (Risk `$9.50` to win `$0.50` / `+5.26%`)  
  * **Book:** Yes Bid `4c` / No Bid `94c` | Spread `2c` | Book Depth `25492` | Expires `18.32h`  
  * **Oracle Proof:** Independent longshot bid at 4c Yes (94c No bid, 2c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXRT-AVE-42`](https://kalshi.com/markets/kxrt-ave) — Avengers: Doomsday Rotten Tomatoes score? (Above 42)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `14c` / No Bid `84c` | Spread `2c` | Book Depth `173722` | Expires `81.82h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (84c No bid, 2c two-sided spread across 34 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26DEC1818-T82.99](https://kalshi.com/markets/kxwti-26dec1818) | BUCKET_B_MACRO_ENERGY_COMMODITY | 4c | 94c | **95c** | **10** (`$9.50`) | 2c | 25492 | +5.26% | 18.32h |
| 2 | [KXWTI-26DEC2118-T83.49](https://kalshi.com/markets/kxwti-26dec2118) | BUCKET_B_MACRO_ENERGY_COMMODITY | 7c | 89c | **90c** | **11** (`$9.90`) | 4c | 19769 | +11.11% | 90.32h |
| 3 | [KXWTI-26DEC2118-T83.99](https://kalshi.com/markets/kxwti-26dec2118) | BUCKET_B_MACRO_ENERGY_COMMODITY | 4c | 92c | **93c** | **10** (`$9.30`) | 4c | 19841 | +7.53% | 90.32h |
| 4 | [KXRT-AVE-42](https://kalshi.com/markets/kxrt-ave) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 173722 | +17.65% | 81.82h |
| 5 | [KXITFWMATCH-26DEC18SANTRA-TRA](https://kalshi.com/markets/kxitfwmatch-26dec18santra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 49097 | +12.36% | 12.32h |
| 6 | [KXTESTMATCH-26DEC170300ENGSA-TIE](https://kalshi.com/markets/kxtestmatch-26dec170300engsa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 326779 | +19.05% | 98.82h |
| 7 | [KXITFWMATCH-26DEC18SOTMED-SOT](https://kalshi.com/markets/kxitfwmatch-26dec18sotmed) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 89c | **90c** | **11** (`$9.90`) | 3c | 49257 | +11.11% | 11.82h |
| 8 | [KXWODIMATCH-26DEC221700BANNZL-BAN](https://kalshi.com/markets/kxwodimatch-26dec221700bannzl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 52849 | +13.64% | 120.82h |
| 9 | [KXITFWMATCH-26DEC18TONANG-ANG](https://kalshi.com/markets/kxitfwmatch-26dec18tonang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 47367 | +9.89% | 11.82h |
| 10 | [KXWODIMATCH-26DEC201700BANNZL-BAN](https://kalshi.com/markets/kxwodimatch-26dec201700bannzl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 67894 | +8.7% | 72.82h |
| 11 | [KXRT-DUNE-78](https://kalshi.com/markets/kxrt-dune) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 91c | **92c** | **10** (`$9.20`) | 2c | 201570 | +8.7% | 81.82h |
| 12 | [KXINDSLGAME-26DEC21MUMIKS-IKS](https://kalshi.com/markets/kxindslgame-26dec21mumiks) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 88c | **89c** | **11** (`$9.79`) | 4c | 22545 | +12.36% | 83.82h |
| 13 | [KXITFDOUBLES-26DEC18GRAKOSDEFMAR-GRAKOS](https://kalshi.com/markets/kxitfdoubles-26dec18grakosdefmar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 83c | **84c** | **11** (`$9.24`) | 10c | 38128 | +19.05% | 8.32h |
| 14 | [KXRT-AVE-44](https://kalshi.com/markets/kxrt-ave) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 296057 | +6.38% | 81.82h |
| 15 | [KXROML1GAME-26DEC21CSUOTE-OTE](https://kalshi.com/markets/kxroml1game-26dec21csuote) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 85c | **86c** | **11** (`$9.46`) | 7c | 20343 | +16.28% | 87.82h |
| 16 | [KXUSDCADEVENT-23DEC261100-T14525](https://kalshi.com/markets/kxusdcadevent-23dec261100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 85c | **86c** | **11** (`$9.46`) | 7c | 1133 | +16.28% | 130.82h |
| 17 | [KXTHAIL1GAME-26DEC22BGKCHI-CHI](https://kalshi.com/markets/kxthail1game-26dec22bgkchi) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 80c | **82c** | **12** (`$9.84`) | 11c | 14653 | +21.95% | 105.82h |
| 18 | [KXISRNLGAME-26DEC21MKJASH-MKJ](https://kalshi.com/markets/kxisrnlgame-26dec21mkjash) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 83c | **84c** | **11** (`$9.24`) | 10c | 16510 | +19.05% | 86.82h |
| 19 | [KXBUNDESLIGAWGAME-26DEC21WOBUNI-UNI](https://kalshi.com/markets/kxbundesligawgame-26dec21wobuni) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 84c | **85c** | **11** (`$9.35`) | 9c | 20002 | +17.65% | 86.82h |
| 20 | [KXBUNDESLIGAWGAME-26DEC21WOBUNI-TIE](https://kalshi.com/markets/kxbundesligawgame-26dec21wobuni) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 8c | 80c | **82c** | **12** (`$9.84`) | 12c | 18744 | +21.95% | 86.82h |
| 21 | [KXITASUPERCUPTOTAL-26DEC22INTLAZ-6](https://kalshi.com/markets/kxitasupercuptotal-26dec22intlaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 85c | **86c** | **11** (`$9.46`) | 9c | 10806 | +16.28% | 114.82h |
| 22 | [KXUSDCADEVENT-23DEC261100-T14550](https://kalshi.com/markets/kxusdcadevent-23dec261100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 4c | 89c | **90c** | **11** (`$9.90`) | 7c | 1131 | +11.11% | 130.82h |
| 23 | [KXIDNSLGAME-26DEC22PJEPEJ-PJE](https://kalshi.com/markets/kxidnslgame-26dec22pjepej) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 86c | **87c** | **11** (`$9.57`) | 9c | 17190 | +14.94% | 105.82h |
| 24 | [KXLMPSPREAD-26DEC201900CULMAZ-MAZ4](https://kalshi.com/markets/kxlmpspread-26dec201900culmaz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 4c | 81c | **82c** | **12** (`$9.84`) | 15c | 2137 | +21.95% | 70.82h |
