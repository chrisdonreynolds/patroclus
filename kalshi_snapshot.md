# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-12-08T10:52:04.622896+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13597`
* **In Expiration Window (8h - 168h):** `5558` (Bucket A: `91`, Bucket B: `163`, Bucket C: `5304`)
* **Passed Preliminary Two-Sided Quote Gate:** `954` (A: `19`, B: `25`, C: `910`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `954`
* **Passed Bucket Spread & Depth Gate:** `302` (A: `4`, B: `7`, C: `291`)
* **Passed Strike-vs-Oracle Tail Gate:** `300` (A: `2`, B: `7`, C: `291`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXRAINWKND-26DEC12-ABQ`](https://kalshi.com/markets/kxrainwknd-26dec12) — Will it rain in Albuquerque between Dec 12 and Dec 13, 2026? (Albuquerque)  
  * **Action:** Buy No (Limit) @ **91c** x **10 contracts** (Risk `$9.10` to win `$0.90` / `+9.89%`)  
  * **Book:** Yes Bid `6c` / No Bid `90c` | Spread `4c` | Book Depth `3761` | Expires `162.13h`  
  * **Oracle Proof:** Independent longshot bid at 6c Yes (90c No bid, 4c two-sided spread across 36 event market(s)).
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC0814-T83.49`](https://kalshi.com/markets/kxwti-26dec0814) — Will the WTI crude oil settlement price be above 83.49 USD/Bbl on Dec 8, 2026? (Above $83.49)  
  * **Action:** Buy No (Limit) @ **84c** x **11 contracts** (Risk `$9.24` to win `$1.76` / `+19.05%`)  
  * **Book:** Yes Bid `15c` / No Bid `83c` | Spread `2c` | Book Depth `83278` | Expires `8.63h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (83c No bid, 2c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXITFMATCH-26DEC08CHAZIN-CHA`](https://kalshi.com/markets/kxitfmatch-26dec08chazin) — Aleksander Chayka wins (Aleksander Chayka)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `17c` / No Bid `80c` | Spread `3c` | Book Depth `56186` | Expires `9.13h`  
  * **Oracle Proof:** Independent longshot bid at 17c Yes (80c No bid, 3c two-sided spread across 2 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXRAINWKND-26DEC12-ABQ](https://kalshi.com/markets/kxrainwknd-26dec12) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 90c | **91c** | **10** (`$9.10`) | 4c | 3761 | +9.89% | 162.13h |
| 2 | [KXRAINDDAL-261213-0](https://kalshi.com/markets/kxrainddal-261213) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 83c | **84c** | **11** (`$9.24`) | 11c | 4613 | +19.05% | 162.12h |
| 3 | [KXWTI-26DEC0814-T83.49](https://kalshi.com/markets/kxwti-26dec0814) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 83278 | +19.05% | 8.63h |
| 4 | [KXWTI-26DEC0914-T83.99](https://kalshi.com/markets/kxwti-26dec0914) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 74522 | +21.95% | 32.63h |
| 5 | [KXWTIW-26DEC1114-B83.50](https://kalshi.com/markets/kxwtiw-26dec1114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 97871 | +12.36% | 80.63h |
| 6 | [KXWTIW-26DEC1114-B81.50](https://kalshi.com/markets/kxwtiw-26dec1114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 92662 | +14.94% | 80.63h |
| 7 | [KXWTI-26DEC0914-T84.49](https://kalshi.com/markets/kxwti-26dec0914) | BUCKET_B_MACRO_ENERGY_COMMODITY | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 22993 | +14.94% | 32.63h |
| 8 | [KXITFMATCH-26DEC08CHAZIN-CHA](https://kalshi.com/markets/kxitfmatch-26dec08chazin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 56186 | +21.95% | 9.13h |
| 9 | [KXITFMATCH-26DEC08SALBRA-SAL](https://kalshi.com/markets/kxitfmatch-26dec08salbra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 55915 | +21.95% | 8.13h |
| 10 | [KXUECLTOTAL-26DEC10GETESC-5](https://kalshi.com/markets/kxuecltotal-26dec10getesc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 5931 | +21.95% | 58.88h |
| 11 | [KXCBAGAME-26DEC090635GSTSBW-SBW](https://kalshi.com/markets/kxcbagame-26dec090635gstsbw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 19830 | +21.95% | 27.72h |
| 12 | [KXUECLTOTAL-26DEC10HAJNJA-5](https://kalshi.com/markets/kxuecltotal-26dec10hajnja) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 5637 | +21.95% | 61.13h |
| 13 | [KXEUROLEAGUEGAME-26DEC101345ASVHTA-ASV](https://kalshi.com/markets/kxeuroleaguegame-26dec101345asvhta) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 136474 | +21.95% | 58.88h |
| 14 | [KXLALIGASPREAD-26DEC09RVCATH-ATH2](https://kalshi.com/markets/kxlaligaspread-26dec09rvcath) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 29142 | +21.95% | 36.13h |
| 15 | [KXROML1GAME-26DEC12FCSBSSG-TIE](https://kalshi.com/markets/kxroml1game-26dec12fcsbssg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 16857 | +21.95% | 106.13h |
| 16 | [KXUECLTOTAL-26DEC10AGFTWE-5](https://kalshi.com/markets/kxuecltotal-26dec10agftwe) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 9218 | +21.95% | 61.13h |
| 17 | [KXUECLTOTAL-26DEC10KUPSCSK-5](https://kalshi.com/markets/kxuecltotal-26dec10kupscsk) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 6561 | +20.48% | 58.88h |
| 18 | [KXUELSPREAD-26DEC10RSCTSG-RSC2](https://kalshi.com/markets/kxuelspread-26dec10rsctsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 17098 | +21.95% | 58.88h |
| 19 | [KXIDNSLSPREAD-26DEC09AREMAL-MAL2](https://kalshi.com/markets/kxidnslspread-26dec09aremal) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 2076 | +20.48% | 25.63h |
| 20 | [KXEUROCUPGAME-26DEC091400CEOHAJ-CEO](https://kalshi.com/markets/kxeurocupgame-26dec091400ceohaj) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 67522 | +14.94% | 35.13h |
| 21 | [KXBLEAGUEONEGAME-26DEC090505GIFSAI-GIF](https://kalshi.com/markets/kxbleagueonegame-26dec090505gifsai) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 5904 | +21.95% | 26.22h |
| 22 | [KXUELTOTAL-26DEC10RSOTOR-6](https://kalshi.com/markets/kxueltotal-26dec10rsotor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 17495 | +21.95% | 61.13h |
| 23 | [KXSCOTTISHPREMGAME-26DEC13HOMMOT-MOT](https://kalshi.com/markets/kxscottishpremgame-26dec13hommot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 52608 | +21.95% | 127.13h |
| 24 | [KXUECLSPREAD-26DEC10RFCATA-ATA3](https://kalshi.com/markets/kxueclspread-26dec10rfcata) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 6288 | +21.95% | 58.88h |
| 25 | [KXEFLCHAMPIONSHIPSPREAD-26DEC09PNEPOR-POR2](https://kalshi.com/markets/kxeflchampionshipspread-26dec09pnepor) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 42898 | +19.05% | 36.88h |
