# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-02T21:35:54.103877+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `10344`
* **In Expiration Window (8h - 168h):** `2557` (Bucket A: `108`, Bucket B: `341`, Bucket C: `2108`)
* **Passed Preliminary Two-Sided Quote Gate:** `350` (A: `17`, B: `71`, C: `262`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `350`
* **Passed Bucket Spread & Depth Gate:** `109` (A: `4`, B: `6`, C: `99`)
* **Passed Strike-vs-Oracle Tail Gate:** `107` (A: `2`, B: `6`, C: `99`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHMIA-26DEC03-B87.5`](https://kalshi.com/markets/kxhighmia-26dec03) — Will the maximum temperature be 87-88° on Dec 3, 2026? (87° to 88°)  
  * **Action:** Buy No (Limit) @ **91c** x **10 contracts** (Risk `$9.10` to win `$0.90` / `+9.89%`)  
  * **Book:** Yes Bid `8c` / No Bid `90c` | Spread `2c` | Book Depth `11964` | Expires `46.4h`  
  * **Oracle Proof:** NWS KMIA forecast high (2026-12-03) is 84.0F; bracket 87.0F-88.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXAAAGASCDNV-26DEC03-MC`](https://kalshi.com/markets/kxaaagascdnv-26dec03) — Will gas prices show a minimal change? (Minimal change)  
  * **Action:** Buy No (Limit) @ **88c** x **11 contracts** (Risk `$9.68` to win `$1.32` / `+13.64%`)  
  * **Book:** Yes Bid `3c` / No Bid `87c` | Spread `10c` | Book Depth `69` | Expires `17.4h`  
  * **Oracle Proof:** Tail longshot bid at 3c Yes (mutually exclusive event modal peak 39c Yes across 5 slices); 10c spread.
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXNETFLIXRANKSHOWRUNNERUP-26DEC07-TRI`](https://kalshi.com/markets/kxnetflixrankshowrunnerup-26dec07) — Will Trinity: Limited Series: Season 1 be #2 US Netflix Show on Dec 7, 2026? (Trinity: Limited Series: Season 1)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `7539` | Expires `137.4h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 15 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHMIA-26DEC03-B87.5](https://kalshi.com/markets/kxhighmia-26dec03) | BUCKET_A_WEATHER_ATMOSPHERIC | 8c | 90c | **91c** | **10** (`$9.10`) | 2c | 11964 | +9.89% | 46.4h |
| 2 | [KXHIGHAUS-26DEC03-B83.5](https://kalshi.com/markets/kxhighaus-26dec03) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 92c | **93c** | **10** (`$9.30`) | 5c | 8950 | +7.53% | 46.4h |
| 3 | [KXAAAGASCDNV-26DEC03-MC](https://kalshi.com/markets/kxaaagascdnv-26dec03) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 87c | **88c** | **11** (`$9.68`) | 10c | 69 | +13.64% | 17.4h |
| 4 | [KXUSDCADEVENT-09DEC261530-T14350](https://kalshi.com/markets/kxusdcadevent-09dec261530) | BUCKET_B_MACRO_ENERGY_COMMODITY | 9c | 83c | **84c** | **11** (`$9.24`) | 8c | 1131 | +19.05% | 166.9h |
| 5 | [KXFEDDISSENT-26DEC-BETH](https://kalshi.com/markets/kxfeddissent-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 95c | **96c** | **10** (`$9.60`) | 3c | 11071 | +4.17% | 165.4h |
| 6 | [KXUSDCADEVENT-09DEC261530-T14375](https://kalshi.com/markets/kxusdcadevent-09dec261530) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 87c | **88c** | **11** (`$9.68`) | 8c | 1125 | +13.64% | 166.9h |
| 7 | [KXFOMCDISSENTCOUNT-26DEC-3](https://kalshi.com/markets/kxfomcdissentcount-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 91c | **92c** | **10** (`$9.20`) | 6c | 29661 | +8.7% | 165.4h |
| 8 | [KXFEDDISSENT-26DEC-NEEL](https://kalshi.com/markets/kxfeddissent-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 91c | **92c** | **10** (`$9.20`) | 7c | 1978 | +8.7% | 165.4h |
| 9 | [KXNETFLIXRANKSHOWRUNNERUP-26DEC07-TRI](https://kalshi.com/markets/kxnetflixrankshowrunnerup-26dec07) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 7539 | +21.95% | 137.4h |
| 10 | [KXDENSUPERLIGAGAME-26DEC06NJALBY-TIE](https://kalshi.com/markets/kxdensuperligagame-26dec06njalby) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 34214 | +21.95% | 90.4h |
| 11 | [KXSUPERLIGGAME-26DEC06TRACOR-TIE](https://kalshi.com/markets/kxsuperliggame-26dec06tracor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 81263 | +21.95% | 93.4h |
| 12 | [KXNETFLIXRANKSHOWGLOBAL2-26DEC07-TRI](https://kalshi.com/markets/kxnetflixrankshowglobal2-26dec07) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 2032 | +20.48% | 137.4h |
| 13 | [KXNETFLIXRANKSHOWRUNNERUP-26DEC07-PRI](https://kalshi.com/markets/kxnetflixrankshowrunnerup-26dec07) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 2066 | +21.95% | 137.4h |
| 14 | [KXSLGREECEGAME-26DEC06PANARIS-TIE](https://kalshi.com/markets/kxslgreecegame-26dec06panaris) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 32414 | +21.95% | 92.9h |
| 15 | [KXF1FP1FASTLAP-ABUD26-LEC](https://kalshi.com/markets/kxf1fp1fastlap-abud26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 11446 | +13.64% | 41.9h |
| 16 | [KXFACUPGAME-26DEC06PLYBAR-TIE](https://kalshi.com/markets/kxfacupgame-26dec06plybar) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 13899 | +21.95% | 94.9h |
| 17 | [KXBUNDESLIGASPREAD-26DEC06SCHBVB-BVB3](https://kalshi.com/markets/kxbundesligaspread-26dec06schbvb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 43291 | +21.95% | 92.9h |
| 18 | [KXLIGUE1TOTAL-26DEC06RENSTB-5](https://kalshi.com/markets/kxligue1total-26dec06renstb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 6523 | +21.95% | 94.65h |
| 19 | [KXEERSTEDIVGAME-26DEC06BREVOL-VOL](https://kalshi.com/markets/kxeerstedivgame-26dec06brevol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 15937 | +17.65% | 93.15h |
| 20 | [KXCZEFLGAME-26DEC06VIKTEP-TIE](https://kalshi.com/markets/kxczeflgame-26dec06viktep) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 42771 | +21.95% | 91.4h |
| 21 | [KXROML1GAME-26DEC06PPLCSU-PPL](https://kalshi.com/markets/kxroml1game-26dec06pplcsu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 13248 | +20.48% | 95.4h |
| 22 | [KXELITESERIENGAME-26DEC06TILSTA-STA](https://kalshi.com/markets/kxeliteseriengame-26dec06tilsta) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 23472 | +21.95% | 93.4h |
| 23 | [KXDENSUPERLIGAGAME-26DEC06HORFCC-HOR](https://kalshi.com/markets/kxdensuperligagame-26dec06horfcc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 33268 | +20.48% | 94.4h |
| 24 | [KXGER3LGAME-26DEC06AACHAV-TIE](https://kalshi.com/markets/kxger3lgame-26dec06aachav) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 14453 | +20.48% | 95.9h |
| 25 | [KXSRBSLGAME-26DEC06VOJNPA-NPA](https://kalshi.com/markets/kxsrbslgame-26dec06vojnpa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 17665 | +16.28% | 93.4h |
