# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-14T13:56:04.236718+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `12848`
* **In Expiration Window (8h - 168h):** `5172` (Bucket A: `54`, Bucket B: `68`, Bucket C: `5050`)
* **Passed Preliminary Two-Sided Quote Gate:** `719` (A: `7`, B: `22`, C: `690`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `719`
* **Passed Bucket Spread & Depth Gate:** `217` (A: `0`, B: `0`, C: `217`)
* **Passed Strike-vs-Oracle Tail Gate:** `217` (A: `0`, B: `0`, C: `217`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXCOPADELREYGAME-26DEC15ANTVIL-TIE`](https://kalshi.com/markets/kxcopadelreygame-26dec15antvil) — Reg Time: Tie is the result (Reg Time: Tie)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `16300` | Expires `33.07h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXCOPADELREYGAME-26DEC15ANTVIL-TIE](https://kalshi.com/markets/kxcopadelreygame-26dec15antvil) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 16300 | +21.95% | 33.07h |
| 2 | [KXEFLL1TOTAL-26DEC15DROXU-5](https://kalshi.com/markets/kxefll1total-26dec15droxu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 21828 | +21.95% | 33.82h |
| 3 | [KXEFLL1SPREAD-26DEC15BARMKD-BAR2](https://kalshi.com/markets/kxefll1spread-26dec15barmkd) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 26965 | +19.05% | 33.82h |
| 4 | [KXCS2GAME-26DEC150830WBTACADEMYAA-AA](https://kalshi.com/markets/kxcs2game-26dec150830wbtacademyaa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 7055 | +21.95% | 27.57h |
| 5 | [KXCOPADELREYADVANCE-26DEC15ZAMRBB-ZAM](https://kalshi.com/markets/kxcopadelreyadvance-26dec15zamrbb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 15409 | +19.05% | 31.07h |
| 6 | [KXIDNSLGAME-26DEC16PEJMAU-TIE](https://kalshi.com/markets/kxidnslgame-26dec16pejmau) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 40811 | +19.05% | 45.57h |
| 7 | [KXSAUDIPLGAME-26DEC17RIYITJ-TIE](https://kalshi.com/markets/kxsaudiplgame-26dec17riyitj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 60237 | +21.95% | 75.82h |
| 8 | [KXEFTA2VETO-26](https://kalshi.com/markets/kxefta2veto-26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 59665 | +20.48% | 73.07h |
| 9 | [KXSCOCHAMPGAME-26DEC15DUNMOR-TIE](https://kalshi.com/markets/kxscochampgame-26dec15dunmor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 18935 | +21.95% | 32.82h |
| 10 | [KXCOPADELREYGAME-26DEC15CARSEV-CAR](https://kalshi.com/markets/kxcopadelreygame-26dec15carsev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 18285 | +17.65% | 33.07h |
| 11 | [KXAPRPOTUS-26DEC18-38.4](https://kalshi.com/markets/kxaprpotus-26dec18) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 46821 | +21.95% | 98.07h |
| 12 | [KXSUPERLIGGAME-26DEC18KASFEN-TIE](https://kalshi.com/markets/kxsuperliggame-26dec18kasfen) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 43451 | +21.95% | 102.07h |
| 13 | [KXGOLDW-26DEC1817-T3814.99](https://kalshi.com/markets/kxgoldw-26dec1817) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 91215 | +21.95% | 104.07h |
| 14 | [KXEFLCHAMPIONSHIPGAME-26DEC19SWAPNE-PNE](https://kalshi.com/markets/kxeflchampionshipgame-26dec19swapne) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 46851 | +19.05% | 121.57h |
| 15 | [KXSAUDIPLTOTAL-26DEC15HAZQAD-6](https://kalshi.com/markets/kxsaudipltotal-26dec15hazqad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 17393 | +13.64% | 28.9h |
| 16 | [KXUECLTOTAL-26DEC17FCMHAJ-5](https://kalshi.com/markets/kxuecltotal-26dec17fcmhaj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 18482 | +21.95% | 82.07h |
| 17 | [KXSAUDIPLTOTAL-26DEC15AASITT-6](https://kalshi.com/markets/kxsaudipltotal-26dec15aasitt) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 19527 | +13.64% | 31.57h |
| 18 | [KXUECLSPREAD-26DEC17FCMHAJ-FCM3](https://kalshi.com/markets/kxueclspread-26dec17fcmhaj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 22213 | +21.95% | 82.07h |
| 19 | [KXUECLSPREAD-26DEC17KAASKB-KAA3](https://kalshi.com/markets/kxueclspread-26dec17kaaskb) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 21911 | +21.95% | 82.07h |
| 20 | [KXCOPPAITALIA1HSPREAD-26DEC15BFCPAL-BFC2](https://kalshi.com/markets/kxcoppaitalia1hspread-26dec15bfcpal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 6624 | +17.65% | 34.07h |
| 21 | [KXCS2GAME-26DEC160800BRBSEYE-BRBS](https://kalshi.com/markets/kxcs2game-26dec160800brbseye) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 14168 | +16.28% | 51.07h |
| 22 | [KXCS2GAME-26DEC150500AABBL-AA](https://kalshi.com/markets/kxcs2game-26dec150500aabbl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 26707 | +14.94% | 24.07h |
| 23 | [KXSAUDIPLGAME-26DEC15HAZQAD-HAZ](https://kalshi.com/markets/kxsaudiplgame-26dec15hazqad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 65801 | +13.64% | 27.9h |
| 24 | [KXCOPPAITALIATOTAL-26DEC16NAPFIO-5](https://kalshi.com/markets/kxcoppaitaliatotal-26dec16napfio) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 11277 | +21.95% | 58.07h |
| 25 | [KXINLGAME-26DEC151200MIGEAS-MIG](https://kalshi.com/markets/kxinlgame-26dec151200migeas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 80c | **82c** | **12** (`$9.84`) | 7c | 3832 | +21.95% | 30.07h |
