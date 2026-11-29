# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-29T07:16:03.673343+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13622`
* **In Expiration Window (8h - 168h):** `4898` (Bucket A: `68`, Bucket B: `138`, Bucket C: `4692`)
* **Passed Preliminary Two-Sided Quote Gate:** `442` (A: `11`, B: `44`, C: `387`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `442`
* **Passed Bucket Spread & Depth Gate:** `134` (A: `3`, B: `3`, C: `128`)
* **Passed Strike-vs-Oracle Tail Gate:** `132` (A: `1`, B: `3`, C: `128`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHDEN-26NOV29-B52.5`](https://kalshi.com/markets/kxhighden-26nov29) — Will the maximum temperature be 52-53° on Nov 29, 2026? (52° to 53°)  
  * **Action:** Buy No (Limit) @ **85c** x **11 contracts** (Risk `$9.35` to win `$1.65` / `+17.65%`)  
  * **Book:** Yes Bid `10c` / No Bid `84c` | Spread `6c` | Book Depth `10831` | Expires `36.73h`  
  * **Oracle Proof:** NWS KDEN forecast high (2026-11-29) is 49.0F; bracket 52.0F-53.0F sits +3.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26NOV3014-T84.49`](https://kalshi.com/markets/kxwti-26nov3014) — Will the WTI crude oil settlement price be above 84.49 USD/Bbl on Nov 30, 2026? (Above $84.49)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `37654` | Expires `36.23h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXEFLL1TOTAL-26DEC01OXUSHW-5`](https://kalshi.com/markets/kxefll1total-26dec01oxushw) — Will over 4.5 goals be scored? (Over 4.5 goals scored)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `16c` / No Bid `80c` | Spread `4c` | Book Depth `4941` | Expires `64.48h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (80c No bid, 4c two-sided spread across 6 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHDEN-26NOV29-B52.5](https://kalshi.com/markets/kxhighden-26nov29) | BUCKET_A_WEATHER_ATMOSPHERIC | 10c | 84c | **85c** | **11** (`$9.35`) | 6c | 10831 | +17.65% | 36.73h |
| 2 | [KXWTI-26NOV3014-T84.49](https://kalshi.com/markets/kxwti-26nov3014) | BUCKET_B_MACRO_ENERGY_COMMODITY | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 37654 | +21.95% | 36.23h |
| 3 | [KXWTI-26DEC0114-T85.49](https://kalshi.com/markets/kxwti-26dec0114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 12850 | +19.05% | 60.23h |
| 4 | [KXJOBLESSCLAIMS-26DEC03-205000](https://kalshi.com/markets/kxjoblessclaims-26dec03) | BUCKET_B_MACRO_ENERGY_COMMODITY | 2c | 93c | **94c** | **10** (`$9.40`) | 5c | 10357 | +6.38% | 103.72h |
| 5 | [KXEFLL1TOTAL-26DEC01OXUSHW-5](https://kalshi.com/markets/kxefll1total-26dec01oxushw) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 4941 | +21.95% | 64.48h |
| 6 | [KXEFLL1GAME-26DEC01NOCWIM-WIM](https://kalshi.com/markets/kxefll1game-26dec01nocwim) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 80c | **82c** | **12** (`$9.84`) | 5c | 17186 | +21.95% | 63.48h |
| 7 | [KXECONSTATU3-26NOV-T4.0](https://kalshi.com/markets/kxeconstatu3-26nov) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 80c | **82c** | **12** (`$9.84`) | 3c | 19892 | +21.95% | 127.73h |
| 8 | [KXEFLL2GAME-26DEC01BARROT-ROT](https://kalshi.com/markets/kxefll2game-26dec01barrot) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 8898 | +21.95% | 63.48h |
| 9 | [KXDFBPOKALGAME-26DEC02FCKSCF-FCK](https://kalshi.com/markets/kxdfbpokalgame-26dec02fckscf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 22054 | +21.95% | 84.73h |
| 10 | [KXDFBPOKALTOTAL-26DEC02LEVRBL-6](https://kalshi.com/markets/kxdfbpokaltotal-26dec02levrbl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 8142 | +21.95% | 85.73h |
| 11 | [KXISRPLGAME-26DEC01IKSMTA-TIE](https://kalshi.com/markets/kxisrplgame-26dec01iksmta) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 12923 | +19.05% | 61.73h |
| 12 | [KXLALIGATEAMTOTAL-26NOV30ESPGET-ESP3](https://kalshi.com/markets/kxlaligateamtotal-26nov30espget) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 9677 | +19.05% | 39.73h |
| 13 | [KXEFLL1GAME-26DEC01PABRO-TIE](https://kalshi.com/markets/kxefll1game-26dec01pabro) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 18361 | +21.95% | 63.48h |
| 14 | [KXDFBPOKALSPREAD-26DEC02FCKSCF-SCF3](https://kalshi.com/markets/kxdfbpokalspread-26dec02fckscf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 7443 | +21.95% | 85.73h |
| 15 | [KXEFLL1SPREAD-26DEC01BLPLUT-LUT3](https://kalshi.com/markets/kxefll1spread-26dec01blplut) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 5178 | +20.48% | 64.48h |
| 16 | [KXEFLL2GAME-26DEC01CHEEXC-EXC](https://kalshi.com/markets/kxefll2game-26dec01cheexc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 8101 | +21.95% | 63.48h |
| 17 | [KXEFLL1TOTAL-26DEC01BURAWIG-5](https://kalshi.com/markets/kxefll1total-26dec01burawig) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 82c | **83c** | **12** (`$9.96`) | 4c | 5412 | +20.48% | 64.48h |
| 18 | [KXLALIGATOTAL-26DEC02RSORMA-6](https://kalshi.com/markets/kxlaligatotal-26dec02rsorma) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 15937 | +21.95% | 86.73h |
| 19 | [KXEFLL1GAME-26DEC01HUDSTE-STE](https://kalshi.com/markets/kxefll1game-26dec01hudste) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 83c | **84c** | **11** (`$9.24`) | 5c | 16856 | +19.05% | 63.48h |
| 20 | [KXCZEFLGAME-26DEC02SLOBAN-BAN](https://kalshi.com/markets/kxczeflgame-26dec02sloban) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 18923 | +21.95% | 84.73h |
| 21 | [KXEFLL1GAME-26DEC01PABRO-BRO](https://kalshi.com/markets/kxefll1game-26dec01pabro) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 86c | **87c** | **11** (`$9.57`) | 3c | 18285 | +14.94% | 63.48h |
| 22 | [KXSCOTTISHPREMGAME-26DEC02HOMABE-ABE](https://kalshi.com/markets/kxscottishpremgame-26dec02homabe) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 33138 | +20.48% | 87.48h |
| 23 | [KXEFLL1SPREAD-26DEC01BURAWIG-BURA2](https://kalshi.com/markets/kxefll1spread-26dec01burawig) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 84c | **85c** | **11** (`$9.35`) | 4c | 3771 | +17.65% | 64.48h |
| 24 | [KXNATGASW-26DEC0417-T3.799](https://kalshi.com/markets/kxnatgasw-26dec0417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 12580 | +17.65% | 134.73h |
| 25 | [KXF1FASTPIT-QATA26-MER](https://kalshi.com/markets/kxf1fastpit-qata26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 81c | **82c** | **12** (`$9.84`) | 6c | 18940 | +21.95% | 14.73h |
