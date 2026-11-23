# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-23T07:27:33.256702+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `10403`
* **In Expiration Window (8h - 168h):** `1574` (Bucket A: `66`, Bucket B: `60`, Bucket C: `1448`)
* **Passed Preliminary Two-Sided Quote Gate:** `274` (A: `11`, B: `13`, C: `250`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `274`
* **Passed Bucket Spread & Depth Gate:** `127` (A: `1`, B: `5`, C: `121`)
* **Passed Strike-vs-Oracle Tail Gate:** `126` (A: `0`, B: `5`, C: `121`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV2314-T84.49`](https://kalshi.com/markets/kxwti-26nov2314) — Will the WTI crude oil settlement price be above 84.49 USD/Bbl on Nov 23, 2026? (Above $84.49)  
  * **Action:** Buy No (Limit) @ **87c** x **11 contracts** (Risk `$9.57` to win `$1.43` / `+14.94%`)  
  * **Book:** Yes Bid `12c` / No Bid `86c` | Spread `2c` | Book Depth `44561` | Expires `12.04h`  
  * **Oracle Proof:** Independent longshot bid at 12c Yes (86c No bid, 2c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXUECLGAME-26NOV26BBLATA-BBL`](https://kalshi.com/markets/kxueclgame-26nov26bblata) — Banja Luka wins (Banja Luka)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `81c` | Spread `2c` | Book Depth `77000` | Expires `87.54h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (81c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26NOV2314-T84.49](https://kalshi.com/markets/kxwti-26nov2314) | BUCKET_B_MACRO_ENERGY_COMMODITY | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 44561 | +14.94% | 12.04h |
| 2 | [KXWTI-26NOV2414-T84.99](https://kalshi.com/markets/kxwti-26nov2414) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 16611 | +19.05% | 36.04h |
| 3 | [KXWTI-26NOV2414-T85.99](https://kalshi.com/markets/kxwti-26nov2414) | BUCKET_B_MACRO_ENERGY_COMMODITY | 5c | 91c | **92c** | **10** (`$9.20`) | 4c | 15376 | +8.7% | 36.04h |
| 4 | [KXUECLGAME-26NOV26BBLATA-BBL](https://kalshi.com/markets/kxueclgame-26nov26bblata) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 77000 | +21.95% | 87.54h |
| 5 | [KXMLSSPREAD-26NOV27RSLVAN-VAN2](https://kalshi.com/markets/kxmlsspread-26nov27rslvan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 23688 | +21.95% | 119.54h |
| 6 | [KXUELSPREAD-26NOV26DINLEV-LEV3](https://kalshi.com/markets/kxuelspread-26nov26dinlev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 21067 | +20.48% | 86.29h |
| 7 | [KXTRUTHSOCIAL-26NOV28-B109](https://kalshi.com/markets/kxtruthsocial-26nov28) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 53611 | +21.95% | 151.54h |
| 8 | [KXF1POLE-LUSA26-RUS](https://kalshi.com/markets/kxf1pole-lusa26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 42142 | +19.05% | 109.54h |
| 9 | [KXUECLSPREAD-26NOV26BBLATA-ATA3](https://kalshi.com/markets/kxueclspread-26nov26bblata) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 7903 | +21.95% | 88.54h |
| 10 | [KXUELSPREAD-26NOV26SPAAZA-AZA2](https://kalshi.com/markets/kxuelspread-26nov26spaaza) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 12296 | +21.95% | 88.54h |
| 11 | [KXUECLTOTAL-26NOV26NJAPAN-5](https://kalshi.com/markets/kxuecltotal-26nov26njapan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 16057 | +21.95% | 88.54h |
| 12 | [KXUECLTOTAL-26NOV26FKJLUG-5](https://kalshi.com/markets/kxuecltotal-26nov26fkjlug) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 47076 | +20.48% | 86.29h |
| 13 | [KXEFLCHAMPIONSHIPGAME-26NOV28LICWOL-LIC](https://kalshi.com/markets/kxeflchampionshipgame-26nov28licwol) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 39304 | +21.95% | 128.04h |
| 14 | [KXUELTOTAL-26NOV26SPAAZA-5](https://kalshi.com/markets/kxueltotal-26nov26spaaza) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 46500 | +21.95% | 88.54h |
| 15 | [KXUELTOTAL-26NOV26RBSARA-6](https://kalshi.com/markets/kxueltotal-26nov26rbsara) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 6321 | +21.95% | 86.29h |
| 16 | [KXUELSPREAD-26NOV26OLYACM-ACM2](https://kalshi.com/markets/kxuelspread-26nov26olyacm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 37760 | +19.05% | 86.29h |
| 17 | [KXUECLSPREAD-26NOV26NJAPAN-PAN2](https://kalshi.com/markets/kxueclspread-26nov26njapan) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 6529 | +21.95% | 88.54h |
| 18 | [KXUELTOTAL-26NOV26OLMLEV-5](https://kalshi.com/markets/kxueltotal-26nov26olmlev) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 10227 | +21.95% | 86.29h |
| 19 | [KXUELTOTAL-26NOV26OFIRSC-5](https://kalshi.com/markets/kxueltotal-26nov26ofirsc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 34242 | +21.95% | 88.54h |
| 20 | [KXUELSPREAD-26NOV26OLYACM-OLY2](https://kalshi.com/markets/kxuelspread-26nov26olyacm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 22833 | +20.48% | 86.29h |
| 21 | [KXUELGAME-26NOV26VIKBEN-VIK](https://kalshi.com/markets/kxuelgame-26nov26vikben) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 92411 | +19.05% | 85.29h |
| 22 | [KXUECLTOTAL-26NOV26BRICSU-6](https://kalshi.com/markets/kxuecltotal-26nov26bricsu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 8422 | +17.65% | 86.29h |
| 23 | [KXBUNDESLIGATOTAL-26NOV28PADSCH-5](https://kalshi.com/markets/kxbundesligatotal-26nov28padsch) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 17001 | +19.05% | 131.04h |
| 24 | [KXUELSPREAD-26NOV26TORCEL-CEL3](https://kalshi.com/markets/kxuelspread-26nov26torcel) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 12633 | +19.05% | 88.54h |
| 25 | [KXEKSTRAKLASAGAME-26NOV27GORPLO-PLO](https://kalshi.com/markets/kxekstraklasagame-26nov27gorplo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 30065 | +21.95% | 111.04h |
