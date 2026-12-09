# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-09T11:10:44.291233+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `10179`
* **In Expiration Window (8h - 168h):** `2255` (Bucket A: `54`, Bucket B: `111`, Bucket C: `2090`)
* **Passed Preliminary Two-Sided Quote Gate:** `376` (A: `11`, B: `11`, C: `354`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `376`
* **Passed Bucket Spread & Depth Gate:** `107` (A: `3`, B: `4`, C: `100`)
* **Passed Strike-vs-Oracle Tail Gate:** `104` (A: `0`, B: `4`, C: `100`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC1014-T83.99`](https://kalshi.com/markets/kxwti-26dec1014) — Will the WTI crude oil settlement price be above 83.99 USD/Bbl on Dec 10, 2026? (Above $83.99)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `14c` / No Bid `82c` | Spread `4c` | Book Depth `28623` | Expires `32.32h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (82c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXITFMATCH-26DEC09DARPLU-DAR`](https://kalshi.com/markets/kxitfmatch-26dec09darplu) — Vito Antonio Darderi wins (Vito Antonio Darderi)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `56057` | Expires `8.82h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 2 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26DEC1014-T83.99](https://kalshi.com/markets/kxwti-26dec1014) | BUCKET_B_MACRO_ENERGY_COMMODITY | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 28623 | +20.48% | 32.32h |
| 2 | [KXWTI-26DEC1014-T84.49](https://kalshi.com/markets/kxwti-26dec1014) | BUCKET_B_MACRO_ENERGY_COMMODITY | 8c | 88c | **89c** | **11** (`$9.79`) | 4c | 8045 | +12.36% | 32.32h |
| 3 | [KXITFMATCH-26DEC09DARPLU-DAR](https://kalshi.com/markets/kxitfmatch-26dec09darplu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 56057 | +21.95% | 8.82h |
| 4 | [KXSAUDIPLGAME-26DEC12ALNSHA-TIE](https://kalshi.com/markets/kxsaudiplgame-26dec12alnsha) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 49005 | +19.05% | 81.32h |
| 5 | [KXSCOTTISHPREMGAME-26DEC13HOMMOT-MOT](https://kalshi.com/markets/kxscottishpremgame-26dec13hommot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 54315 | +21.95% | 102.82h |
| 6 | [KXSWISSLEAGUEGAME-26DEC12STGVAD-TIE](https://kalshi.com/markets/kxswissleaguegame-26dec12stgvad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 51027 | +21.95% | 80.82h |
| 7 | [KXLIGUE1TOTAL-26DEC12ANGRCS-5](https://kalshi.com/markets/kxligue1total-26dec12angrcs) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 19984 | +21.95% | 84.57h |
| 8 | [KXELITESERIENGAME-26DEC13SKBAFK-TIE](https://kalshi.com/markets/kxeliteseriengame-26dec13skbafk) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 23403 | +20.48% | 103.82h |
| 9 | [KXLALIGA2GAME-26DEC12LPARCC-RCC](https://kalshi.com/markets/kxlaliga2game-26dec12lparcc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 31771 | +21.95% | 83.82h |
| 10 | [KXSWISSLEAGUEGAME-26DEC12YBLAU-TIE](https://kalshi.com/markets/kxswissleaguegame-26dec12yblau) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 48585 | +19.05% | 83.32h |
| 11 | [KXSWISSLEAGUEGAME-26DEC12STGVAD-VAD](https://kalshi.com/markets/kxswissleaguegame-26dec12stgvad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 51916 | +21.95% | 80.82h |
| 12 | [KXMLSTOTAL-26DEC12NECLT-5](https://kalshi.com/markets/kxmlstotal-26dec12neclt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 19361 | +20.48% | 88.32h |
| 13 | [KXITFMATCH-26DEC09DEABRU-DEA](https://kalshi.com/markets/kxitfmatch-26dec09deabru) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 9c | 89c | **90c** | **11** (`$9.90`) | 2c | 51620 | +11.11% | 8.82h |
| 14 | [KXBUNDESLIGASPREAD-26DEC12BMGSGE-BMG2](https://kalshi.com/markets/kxbundesligaspread-26dec12bmgsge) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 16464 | +21.95% | 82.32h |
| 15 | [KXLIGUE1TOTAL-26DEC13RENASM-5](https://kalshi.com/markets/kxligue1total-26dec13renasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 13152 | +21.95% | 105.07h |
| 16 | [KXLIGUE1SPREAD-26DEC13RENASM-REN2](https://kalshi.com/markets/kxligue1spread-26dec13renasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 8610 | +21.95% | 105.07h |
| 17 | [KXSCOCHAMPGAME-26DEC12INVQUE-TIE](https://kalshi.com/markets/kxscochampgame-26dec12invque) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 18706 | +21.95% | 78.82h |
| 18 | [KXLIGUE1TOTAL-26DEC12HACMAN-5](https://kalshi.com/markets/kxligue1total-26dec12hacman) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 21372 | +17.65% | 84.57h |
| 19 | [KXBUNDESLIGATOTAL-26DEC12BMGSGE-6](https://kalshi.com/markets/kxbundesligatotal-26dec12bmgsge) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 20874 | +20.48% | 82.32h |
| 20 | [KXBUNDESLIGASPREAD-26DEC13M05SCF-SCF2](https://kalshi.com/markets/kxbundesligaspread-26dec13m05scf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 16078 | +19.05% | 103.32h |
| 21 | [KXBUNDESLIGATOTAL-26DEC13M05SCF-5](https://kalshi.com/markets/kxbundesligatotal-26dec13m05scf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 17478 | +21.95% | 103.32h |
| 22 | [KXRT-ZER-65](https://kalshi.com/markets/kxrt-zer) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 76421 | +13.64% | 123.82h |
| 23 | [KXBUNDESLIGATOTAL-26DEC13SVWLEV-6](https://kalshi.com/markets/kxbundesligatotal-26dec13svwlev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 20478 | +20.48% | 107.32h |
| 24 | [KXLIGUE1TOTAL-26DEC12STBEST-5](https://kalshi.com/markets/kxligue1total-26dec12stbest) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 22144 | +17.65% | 84.57h |
| 25 | [KXISRPLGAME-26DEC12RGGMAH-RGG](https://kalshi.com/markets/kxisrplgame-26dec12rggmah) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 80c | **82c** | **12** (`$9.84`) | 8c | 12522 | +21.95% | 79.32h |
