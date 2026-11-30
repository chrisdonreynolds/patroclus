# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-30T08:06:14.026543+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13081`
* **In Expiration Window (8h - 168h):** `4354` (Bucket A: `63`, Bucket B: `106`, Bucket C: `4185`)
* **Passed Preliminary Two-Sided Quote Gate:** `561` (A: `14`, B: `29`, C: `518`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `561`
* **Passed Bucket Spread & Depth Gate:** `177` (A: `3`, B: `6`, C: `168`)
* **Passed Strike-vs-Oracle Tail Gate:** `174` (A: `0`, B: `6`, C: `168`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV3014-T85.49`](https://kalshi.com/markets/kxwti-26nov3014) — Will the WTI crude oil settlement price be above 85.49 USD/Bbl on Nov 30, 2026? (Above $85.49)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `14c` / No Bid `84c` | Spread `2c` | Book Depth `42485` | Expires `11.4h`  
  * **Oracle Proof:** Independent longshot bid at 14c Yes (84c No bid, 2c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXBRASILEIROTOTAL-26DEC02CRUINT-5`](https://kalshi.com/markets/kxbrasileirototal-26dec02cruint) — Will over 4.5 goals be scored? (Over 4.5 goals scored)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `18155` | Expires `68.4h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 6 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26NOV3014-T85.49](https://kalshi.com/markets/kxwti-26nov3014) | BUCKET_B_MACRO_ENERGY_COMMODITY | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 42485 | +17.65% | 11.4h |
| 2 | [KXWTI-26DEC0114-T85.99](https://kalshi.com/markets/kxwti-26dec0114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 50710 | +20.48% | 35.4h |
| 3 | [KXWTI-26DEC0114-T86.99](https://kalshi.com/markets/kxwti-26dec0114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 8c | 89c | **90c** | **11** (`$9.90`) | 3c | 17205 | +11.11% | 35.4h |
| 4 | [KXBRASILEIROTOTAL-26DEC02CRUINT-5](https://kalshi.com/markets/kxbrasileirototal-26dec02cruint) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 18155 | +21.95% | 68.4h |
| 5 | [KXSCOTTISHPREMTOTAL-26DEC02JOHMIR-5](https://kalshi.com/markets/kxscottishpremtotal-26dec02johmir) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 29323 | +21.95% | 63.65h |
| 6 | [KXBRASILEIROTOTAL-26DEC02PALCFC-5](https://kalshi.com/markets/kxbrasileirototal-26dec02palcfc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 20490 | +21.95% | 68.4h |
| 7 | [KXDFBPOKALTOTAL-26DEC02LEVRBL-6](https://kalshi.com/markets/kxdfbpokaltotal-26dec02levrbl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 16806 | +21.95% | 60.9h |
| 8 | [KXCOPADELREYGAME-26DEC03SDAOSA-TIE](https://kalshi.com/markets/kxcopadelreygame-26dec03sdaosa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 16195 | +21.95% | 86.9h |
| 9 | [KXDFBPOKALGAME-26DEC02FCKSCF-FCK](https://kalshi.com/markets/kxdfbpokalgame-26dec02fckscf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 30349 | +21.95% | 59.9h |
| 10 | [KXSILVERW-26DEC0417-T46.99](https://kalshi.com/markets/kxsilverw-26dec0417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 71344 | +21.95% | 109.9h |
| 11 | [KXSCOTTISHPREMGAME-26DEC02HOMABE-ABE](https://kalshi.com/markets/kxscottishpremgame-26dec02homabe) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 50140 | +21.95% | 62.65h |
| 12 | [KXBRASILEIROTOTAL-26DEC02VDGVIT-5](https://kalshi.com/markets/kxbrasileirototal-26dec02vdgvit) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 22080 | +21.95% | 68.4h |
| 13 | [KXNATGASW-26DEC0417-T3.699](https://kalshi.com/markets/kxnatgasw-26dec0417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 16671 | +21.95% | 109.9h |
| 14 | [KXGOLDW-26DEC0417-T3784.99](https://kalshi.com/markets/kxgoldw-26dec0417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 30385 | +20.48% | 109.9h |
| 15 | [KXMLSTOTAL-26DEC02SJHOU-5](https://kalshi.com/markets/kxmlstotal-26dec02sjhou) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 22644 | +21.95% | 70.9h |
| 16 | [KXSCOTTISHPREMSPREAD-26DEC02FALMOT-MOT2](https://kalshi.com/markets/kxscottishpremspread-26dec02falmot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 26574 | +17.65% | 63.65h |
| 17 | [KXCZEFLGAME-26DEC04PARSLA-PAR](https://kalshi.com/markets/kxczeflgame-26dec04parsla) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 35741 | +19.05% | 106.9h |
| 18 | [KXCOPADELREYGAME-26DEC03REAGET-REA](https://kalshi.com/markets/kxcopadelreygame-26dec03reaget) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 48840 | +14.94% | 84.9h |
| 19 | [KXBRASILEIROSPREAD-26DEC02CRUINT-INT2](https://kalshi.com/markets/kxbrasileirospread-26dec02cruint) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 15970 | +17.65% | 68.4h |
| 20 | [KXALEAGUEGAME-26DEC05WESPER-PER](https://kalshi.com/markets/kxaleaguegame-26dec05wesper) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 44813 | +21.95% | 123.56h |
| 21 | [KXDFBPOKALSPREAD-26DEC02FCKSCF-SCF3](https://kalshi.com/markets/kxdfbpokalspread-26dec02fckscf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 17102 | +21.95% | 60.9h |
| 22 | [KXCBDECISIONINDIA-26DEC04-H25P](https://kalshi.com/markets/kxcbdecisionindia-26dec04) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 85c | **86c** | **11** (`$9.46`) | 3c | 45075 | +16.28% | 93.4h |
| 23 | [KXCOPPAITALIAGAME-26DEC03JUVSAS-TIE](https://kalshi.com/markets/kxcoppaitaliagame-26dec03juvsas) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 18219 | +20.48% | 86.9h |
| 24 | [KXSCOTTISHPREMTOTAL-26DEC02DUNCEL-6](https://kalshi.com/markets/kxscottishpremtotal-26dec02duncel) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 19815 | +14.94% | 63.65h |
| 25 | [KXSVNPLGAME-26DEC03CELRAD-TIE](https://kalshi.com/markets/kxsvnplgame-26dec03celrad) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 48499 | +17.65% | 83.4h |
