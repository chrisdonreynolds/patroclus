# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2026-11-28T07:39:50.410657+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `13707`
* **In Expiration Window (8h - 168h):** `5816` (Bucket A: `67`, Bucket B: `138`, Bucket C: `5611`)
* **Passed Preliminary Two-Sided Quote Gate:** `559` (A: `8`, B: `63`, C: `488`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `559`
* **Passed Bucket Spread & Depth Gate:** `158` (A: `2`, B: `4`, C: `152`)
* **Passed Strike-vs-Oracle Tail Gate:** `156` (A: `0`, B: `4`, C: `152`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** `SKIP BUCKET` — No contract currently meets bucket spread, book depth, and oracle tail distance gates.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXWTI-26DEC0114-T85.99`](https://kalshi.com/markets/kxwti-26dec0114) — Will the WTI crude oil settlement price be above 85.99 USD/Bbl on Dec 1, 2026? (Above $85.99)  
  * **Action:** Buy No (Limit) @ **82c** x **12 contracts** (Risk `$9.84` to win `$2.16` / `+21.95%`)  
  * **Book:** Yes Bid `15c` / No Bid `81c` | Spread `4c` | Book Depth `13288` | Expires `83.84h`  
  * **Oracle Proof:** Independent longshot bid at 15c Yes (81c No bid, 4c two-sided spread across 30 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXXRP-26DEC0417-B0.9299500`](https://kalshi.com/markets/kxxrp-26dec0417) — Ripple price at Dec 4, 2026 at 5pm EST? ($0.92 to 0.9399)  
  * **Action:** Buy No (Limit) @ **88c** x **11 contracts** (Risk `$9.68` to win `$1.32` / `+13.64%`)  
  * **Book:** Yes Bid `2c` / No Bid `87c` | Spread `11c` | Book Depth `13076` | Expires `158.42h`  
  * **Oracle Proof:** Tail longshot bid at 2c Yes (mutually exclusive event modal peak 7c Yes across 50 slices); 11c spread.

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXWTI-26DEC0114-T85.99](https://kalshi.com/markets/kxwti-26dec0114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 13288 | +21.95% | 83.84h |
| 2 | [KXJOBLESSCLAIMS-26DEC03-200000](https://kalshi.com/markets/kxjoblessclaims-26dec03) | BUCKET_B_MACRO_ENERGY_COMMODITY | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 30168 | +19.05% | 127.32h |
| 3 | [KXWTI-26DEC0114-T86.49](https://kalshi.com/markets/kxwti-26dec0114) | BUCKET_B_MACRO_ENERGY_COMMODITY | 11c | 85c | **86c** | **11** (`$9.46`) | 4c | 13056 | +16.28% | 83.84h |
| 4 | [KXJOBLESSCLAIMS-26DEC03-205000](https://kalshi.com/markets/kxjoblessclaims-26dec03) | BUCKET_B_MACRO_ENERGY_COMMODITY | 4c | 92c | **93c** | **10** (`$9.30`) | 4c | 11053 | +7.53% | 127.32h |
| 5 | [KXXRP-26DEC0417-B0.9299500](https://kalshi.com/markets/kxxrp-26dec0417) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 87c | **88c** | **11** (`$9.68`) | 11c | 13076 | +13.64% | 158.42h |
| 6 | [KXLIGUE11HSCORE-26NOV29OLASM-OL1ASM0](https://kalshi.com/markets/kxligue11hscore-26nov29olasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 4991 | +21.95% | 39.09h |
| 7 | [KXLIGAMX1HTOTAL-26NOV29CRALEO-3](https://kalshi.com/markets/kxligamx1htotal-26nov29craleo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 84c | **85c** | **11** (`$9.35`) | 2c | 5708 | +17.65% | 47.34h |
| 8 | [KXDFBPOKALTOTAL-26DEC02LEVRBL-6](https://kalshi.com/markets/kxdfbpokaltotal-26dec02levrbl) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 82c | **83c** | **12** (`$9.96`) | 3c | 8224 | +20.48% | 109.34h |
| 9 | [KXLIGAPORTUGALSPREAD-26NOV30CASBRA-BRA3](https://kalshi.com/markets/kxligaportugalspread-26nov30casbra) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 81c | **82c** | **12** (`$9.84`) | 4c | 29037 | +21.95% | 64.59h |
| 10 | [KXLIGUE11HSCORE-26NOV29OLASM-OL0ASM1](https://kalshi.com/markets/kxligue11hscore-26nov29olasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 83c | **84c** | **11** (`$9.24`) | 4c | 5102 | +19.05% | 39.09h |
| 11 | [KXTRUMPVH-26DEC04-T36.3](https://kalshi.com/markets/kxtrumpvh-26dec04) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 38018 | +21.95% | 151.34h |
| 12 | [KXDFBPOKALGAME-26DEC01BMGD98-TIE](https://kalshi.com/markets/kxdfbpokalgame-26dec01bmgd98) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 47051 | +21.95% | 87.09h |
| 13 | [KXVALORANTGAME-26DEC011700QORC9-QOR](https://kalshi.com/markets/kxvalorantgame-26dec011700qorc9) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 81c | **82c** | **12** (`$9.84`) | 3c | 15499 | +21.95% | 90.34h |
| 14 | [KXLIGUE1TEAMTOTAL-26NOV29OLASM-OL3](https://kalshi.com/markets/kxligue1teamtotal-26nov29olasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 82c | **83c** | **12** (`$9.96`) | 6c | 9035 | +20.48% | 39.09h |
| 15 | [KXSCOTTISHPREMGAME-26DEC02RFCDUU-TIE](https://kalshi.com/markets/kxscottishpremgame-26dec02rfcduu) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 30873 | +19.05% | 111.09h |
| 16 | [KXLIGAMX1HSPREAD-26NOV29CRALEO-CRA2](https://kalshi.com/markets/kxligamx1hspread-26nov29craleo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 82c | **83c** | **12** (`$9.96`) | 6c | 1637 | +20.48% | 47.34h |
| 17 | [KXLIGAMXSPREAD-26NOV29CRALEO-CRA3](https://kalshi.com/markets/kxligamxspread-26nov29craleo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 84c | **85c** | **11** (`$9.35`) | 3c | 24642 | +17.65% | 47.34h |
| 18 | [KXF1FASTPIT-QATA26-RAC](https://kalshi.com/markets/kxf1fastpit-qata26) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 11824 | +21.95% | 38.34h |
| 19 | [KXLALIGATOTAL-26DEC02RSORMA-6](https://kalshi.com/markets/kxlaligatotal-26dec02rsorma) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 80c | **82c** | **12** (`$9.84`) | 4c | 17341 | +21.95% | 110.34h |
| 20 | [KXT20MATCH-26NOV300300MUMAP-AP](https://kalshi.com/markets/kxt20match-26nov300300mumap) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 82c | **83c** | **12** (`$9.96`) | 7c | 17440 | +20.48% | 52.34h |
| 21 | [KXBRASILEIROSCORE-26NOV29CORGPA-COR1GPA0](https://kalshi.com/markets/kxbrasileiroscore-26nov29corgpa) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 8340 | +14.94% | 40.84h |
| 22 | [KXSCOTTISHPREMGAME-26DEC02DUNCEL-TIE](https://kalshi.com/markets/kxscottishpremgame-26dec02duncel) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 29229 | +20.48% | 111.09h |
| 23 | [KXT20MATCH-26NOV300030VIDARKER-VIDAR](https://kalshi.com/markets/kxt20match-26nov300030vidarker) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 81c | **82c** | **12** (`$9.84`) | 8c | 16818 | +21.95% | 49.84h |
| 24 | [KXDFBPOKALGAME-26DEC02FCKSCF-FCK](https://kalshi.com/markets/kxdfbpokalgame-26dec02fckscf) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 80c | **82c** | **12** (`$9.84`) | 6c | 20594 | +21.95% | 108.34h |
| 25 | [KXLIGUE1TEAMTOTAL-26NOV29OLASM-ASM3](https://kalshi.com/markets/kxligue1teamtotal-26nov29olasm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 86c | **87c** | **11** (`$9.57`) | 4c | 8084 | +14.94% | 39.09h |
