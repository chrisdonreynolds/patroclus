# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-15T19:28:51.899488+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12044`
* **In Expiration Window (8h - 168h):** `3273` (Bucket A: `144`, Bucket B: `321`, Bucket C: `2808`)
* **Passed Preliminary Two-Sided Quote Gate:** `634` (A: `39`, B: `153`, C: `442`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `634`
* **Passed Bucket Spread & Depth Gate:** `149` (A: `12`, B: `0`, C: `137`)
* **Passed Strike-vs-Oracle Tail Gate:** `146` (A: `9`, B: `0`, C: `137`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXRAINWKND-26DEC19-NYC`](https://kalshi.com/markets/kxrainwknd-26dec19) — Will it rain in New York City between Dec 19 and Dec 20, 2026? (New York City)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `80c` | Spread `5c` | Book Depth `2819` | Expires `153.52h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (80c No bid, 5c two-sided spread across 36 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXITFMATCH-26DEC15SHEBRO-SHE`](https://kalshi.com/markets/kxitfmatch-26dec15shebro) — Matthew Shearer wins (Matthew Shearer)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `77790` | Expires `8.52h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 2 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXRAINWKND-26DEC19-NYC](https://kalshi.com/markets/kxrainwknd-26dec19) | BUCKET_A_WEATHER_ATMOSPHERIC | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 2819 | +21.95% | 153.52h |
| 2 | [KXRAINWKND-26DEC19-NOLA](https://kalshi.com/markets/kxrainwknd-26dec19) | BUCKET_A_WEATHER_ATMOSPHERIC | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 2744 | +20.48% | 153.52h |
| 3 | [KXLOWTCHI-26DEC16-B15.5](https://kalshi.com/markets/kxlowtchi-26dec16) | BUCKET_A_WEATHER_ATMOSPHERIC | 5c | 93c | **94c** | **10** (`$9.40`) | 2c | 4701 | +6.38% | 48.52h |
| 4 | [KXLOWTCHI-26DEC15-B19.5](https://kalshi.com/markets/kxlowtchi-26dec15) | BUCKET_A_WEATHER_ATMOSPHERIC | 3c | 93c | **94c** | **10** (`$9.40`) | 4c | 4306 | +6.38% | 24.52h |
| 5 | [KXITFMATCH-26DEC15SHEBRO-SHE](https://kalshi.com/markets/kxitfmatch-26dec15shebro) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 77790 | +20.48% | 8.52h |
| 6 | [KXSUPERLIGGAME-26DEC18KASFEN-TIE](https://kalshi.com/markets/kxsuperliggame-26dec18kasfen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 54921 | +21.95% | 72.52h |
| 7 | [KXUECLSPREAD-26DEC17ESCAGF-AGF3](https://kalshi.com/markets/kxueclspread-26dec17escagf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 9765 | +21.95% | 52.52h |
| 8 | [KXUECLTOTAL-26DEC17NJAKUPS-6](https://kalshi.com/markets/kxuecltotal-26dec17njakups) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 35911 | +20.48% | 52.52h |
| 9 | [KXITFWMATCH-26DEC15UCHWAN-WAN](https://kalshi.com/markets/kxitfwmatch-26dec15uchwan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 59463 | +16.28% | 9.02h |
| 10 | [KXEERSTEDIVGAME-26DEC18WAAAJA-AJA](https://kalshi.com/markets/kxeerstedivgame-26dec18waaaja) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 36348 | +20.48% | 74.52h |
| 11 | [KXCOUPEDEFRANCEGAME-26DEC19STHUSO-STH](https://kalshi.com/markets/kxcoupedefrancegame-26dec19sthuso) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 24158 | +21.95% | 94.02h |
| 12 | [KXSERIEASPREAD-26DEC20FIOBFC-FIO2](https://kalshi.com/markets/kxserieaspread-26dec20fiobfc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 83895 | +21.95% | 116.02h |
| 13 | [KXUECLSPREAD-26DEC17PAFHOM-HOM2](https://kalshi.com/markets/kxueclspread-26dec17pafhom) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 22503 | +20.48% | 52.52h |
| 14 | [KXUECLSPREAD-26DEC17KAASKB-KAA3](https://kalshi.com/markets/kxueclspread-26dec17kaaskb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 21573 | +21.95% | 52.52h |
| 15 | [KXITFMATCH-26DEC16BOUHAM-HAM](https://kalshi.com/markets/kxitfmatch-26dec16bouham) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 48723 | +16.28% | 18.02h |
| 16 | [KXSUPERLIGGAME-26DEC18KASFEN-KAS](https://kalshi.com/markets/kxsuperliggame-26dec18kasfen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 57356 | +16.28% | 72.52h |
| 17 | [KXITFMATCH-26DEC16BAZELA-BAZ](https://kalshi.com/markets/kxitfmatch-26dec16bazela) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 41730 | +19.05% | 17.02h |
| 18 | [KXITFMATCH-26DEC16ECHNUR-NUR](https://kalshi.com/markets/kxitfmatch-26dec16echnur) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 67475 | +17.65% | 16.02h |
| 19 | [KXITFMATCH-26DEC15ABDVIS-VIS](https://kalshi.com/markets/kxitfmatch-26dec15abdvis) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 46017 | +14.94% | 11.52h |
| 20 | [KXITFMATCH-26DEC16TEPNOR-NOR](https://kalshi.com/markets/kxitfmatch-26dec16tepnor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 44742 | +21.95% | 16.02h |
| 21 | [KXCOUPEDEFRANCEGAME-26DEC18BAYANG-BAY](https://kalshi.com/markets/kxcoupedefrancegame-26dec18bayang) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 22560 | +20.48% | 75.27h |
| 22 | [KXITFWMATCH-26DEC16LEKYOR-LEK](https://kalshi.com/markets/kxitfwmatch-26dec16lekyor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 47017 | +16.28% | 16.02h |
| 23 | [KXUECLTOTAL-26DEC17TWEALM-6](https://kalshi.com/markets/kxuecltotal-26dec17twealm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 9007 | +20.48% | 52.52h |
| 24 | [KXUECLTOTAL-26DEC17ATAMJA-6](https://kalshi.com/markets/kxuecltotal-26dec17atamja) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 18631 | +21.95% | 52.52h |
| 25 | [KXEERSTEDIVGAME-26DEC18BREROD-ROD](https://kalshi.com/markets/kxeerstedivgame-26dec18brerod) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 35895 | +21.95% | 74.52h |
