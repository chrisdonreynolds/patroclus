# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-26T08:07:57.535733+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `9988`
* **In Expiration Window (8h - 168h):** `1975` (Bucket A: `85`, Bucket B: `84`, Bucket C: `1806`)
* **Passed Preliminary Two-Sided Quote Gate:** `65` (A: `11`, B: `10`, C: `44`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `65`
* **Passed Bucket Spread & Depth Gate:** `27` (A: `5`, B: `6`, C: `16`)
* **Passed Strike-vs-Oracle Tail Gate:** `22` (A: `0`, B: `6`, C: `16`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXUSDCADEVENT-02DEC260915-T14300`](https://kalshi.com/markets/kxusdcadevent-02dec260915) — Will USD/CAD be above 1.4300 on Dec 2 at 9:15am ET? (Above 1.4300)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `13c` / No Bid `80c` | Spread `7c` | Book Depth `1071` | Expires `150.12h`  
  * **Oracle Proof:** Independent longshot bid at 13c Yes (80c No bid, 7c two-sided spread across 13 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSUPERLIGGAME-26NOV29FENERZ-TIE`](https://kalshi.com/markets/kxsuperliggame-26nov29fenerz) — Tie is the result (Tie)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `11c` / No Bid `82c` | Spread `7c` | Book Depth `13998` | Expires `82.87h`  
  * **Oracle Proof:** Independent longshot bid at 11c Yes (82c No bid, 7c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXUSDCADEVENT-02DEC260915-T14300](https://kalshi.com/markets/kxusdcadevent-02dec260915) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 1071 | +21.95% | 150.12h |
| 2 | [KXCBDPOLAND-26DEC02-H25](https://kalshi.com/markets/kxcbdpoland-26dec02) | BUCKET_B_MACRO_ENERGY_COMMODITY | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 3652 | +9.89% | 149.87h |
| 3 | [KXUSDCADEVENT-02DEC260915-T14325](https://kalshi.com/markets/kxusdcadevent-02dec260915) | BUCKET_B_MACRO_ENERGY_COMMODITY | 7c | 86c | **87c** | **11** (`$9.57`) | 7c | 1071 | +14.94% | 150.12h |
| 4 | [KXADP-26NOV-T125000](https://kalshi.com/markets/kxadp-26nov) | BUCKET_B_MACRO_ENERGY_COMMODITY | 8c | 82c | **83c** | **12** (`$9.96`) | 10c | 2023 | +20.48% | 150.87h |
| 5 | [KXGBPUSDEVENT-02DEC260915-T13250](https://kalshi.com/markets/kxgbpusdevent-02dec260915) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 90c | **91c** | **10** (`$9.10`) | 7c | 1071 | +9.89% | 150.12h |
| 6 | [KXSUPERLIGGAME-26NOV29FENERZ-TIE](https://kalshi.com/markets/kxsuperliggame-26nov29fenerz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 82c | **83c** | **12** (`$9.96`) | 7c | 13998 | +20.48% | 82.87h |
| 7 | [KXCZEFLGAME-26NOV29FCZSPA-FCZ](https://kalshi.com/markets/kxczeflgame-26nov29fczspa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 84c | **85c** | **11** (`$9.35`) | 6c | 14355 | +17.65% | 83.87h |
| 8 | [KXHNLGAME-26NOV29HAJRUD-RUD](https://kalshi.com/markets/kxhnlgame-26nov29hajrud) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 90c | **91c** | **10** (`$9.10`) | 3c | 18616 | +9.89% | 83.87h |
| 9 | [KXSUPERLIGGAME-26NOV29FENERZ-ERZ](https://kalshi.com/markets/kxsuperliggame-26nov29fenerz) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 30277 | +9.89% | 82.87h |
| 10 | [KXRT-HEX-70](https://kalshi.com/markets/kxrt-hex) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 7c | 88c | **89c** | **11** (`$9.79`) | 5c | 67978 | +12.36% | 102.87h |
| 11 | [KXPARDONSTRUMP-26NOV-6](https://kalshi.com/markets/kxpardonstrump-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 6c | 85c | **86c** | **11** (`$9.46`) | 9c | 1770 | +16.28% | 126.87h |
| 12 | [KXUSDCADEVENT-01DEC261100-T14325](https://kalshi.com/markets/kxusdcadevent-01dec261100) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 5c | 88c | **89c** | **11** (`$9.79`) | 7c | 1071 | +12.36% | 127.87h |
| 13 | [KXF1H2HLOTP-QATA26VERGAS-GAS](https://kalshi.com/markets/kxf1h2hlotp-qata26vergas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 89c | **90c** | **11** (`$9.90`) | 8c | 439 | +11.11% | 84.87h |
| 14 | [KXTRUMPDELETE-26NOV-A20](https://kalshi.com/markets/kxtrumpdelete-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 90c | **91c** | **10** (`$9.10`) | 7c | 2000 | +9.89% | 126.87h |
| 15 | [KXKENYAUSMINERALS-27-26DEC01](https://kalshi.com/markets/kxkenyausminerals-27) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 93c | **94c** | **10** (`$9.40`) | 5c | 1295 | +6.38% | 126.87h |
| 16 | [KXLUCASRESIGN-28JAN01-26DEC01](https://kalshi.com/markets/kxlucasresign-28jan01) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 93c | **94c** | **10** (`$9.40`) | 5c | 1326 | +6.38% | 126.87h |
| 17 | [KXPARDONSTRUMP-26NOV-2](https://kalshi.com/markets/kxpardonstrump-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 89c | **90c** | **11** (`$9.90`) | 8c | 1437 | +11.11% | 126.87h |
| 18 | [KXNAMEDSTORM-26DEC01EPACTOT-20](https://kalshi.com/markets/kxnamedstorm-26dec01epactot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 91c | **92c** | **10** (`$9.20`) | 6c | 2687 | +8.7% | 126.87h |
| 19 | [KXTRUMPDELETE-26NOV-A15](https://kalshi.com/markets/kxtrumpdelete-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 90c | **91c** | **10** (`$9.10`) | 8c | 1795 | +9.89% | 126.87h |
| 20 | [KXNYTHEAD-26NOV-T7](https://kalshi.com/markets/kxnythead-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 3c | 87c | **88c** | **11** (`$9.68`) | 10c | 1217 | +13.64% | 126.87h |
