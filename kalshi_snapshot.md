# Patroclus Kalshi Longshot-Bias Underwriting Snapshot (v3.1)
**Timestamp:** `2027-01-02T05:57:51.412541+00:00`  
**Repository:** [https://github.com/chrisdonreynolds/patroclus](https://github.com/chrisdonreynolds/patroclus)  

## 1. Liquid Bankroll & Kelly Sizing Guardrails
* **Balance Source:** `DEFAULT_SIZING_FLOOR ($200.00)`
* **Effective Sizing Bankroll:** `$200.00`
* **Max Dollar Risk Per Pick (5% Cap):** `$10.00` (auto-capped at `<=35%` of visible book depth on thin markets)
* **Max Daily Deployed Capital (15% Max):** `$30.00`
* **Dry Powder Reserve (85% Min):** `$170.00`

## 2. Scanner Diagnostics Funnel (v3.1 Per-Bucket Telemetry)
* **Open Non-Parlay Markets Scanned:** `11223`
* **In Expiration Window (8h - 168h):** `3955` (Bucket A: `88`, Bucket B: `425`, Bucket C: `3442`)
* **Passed Preliminary Two-Sided Quote Gate:** `513` (A: `15`, B: `26`, C: `472`)
* **Non-Empty Orderbooks Retrieved (`orderbook_fp`):** `513`
* **Passed Bucket Spread & Depth Gate:** `84` (A: `3`, B: `1`, C: `80`)
* **Passed Strike-vs-Oracle Tail Gate:** `83` (A: `2`, B: `1`, C: `80`)

## 3. Top 3 Orthogonal Picks (1 Per Bucket)
* **BUCKET_A_WEATHER_ATMOSPHERIC:** [`KXHIGHMIA-27JAN02-B76.5`](https://kalshi.com/markets/kxhighmia-27jan02) — Will the maximum temperature be 76-77° on Jan 2, 2027? (76° to 77°)  
  * **Action:** Buy No (Limit) @ **87c** x **11 contracts** (Risk `$9.57` to win `$1.43` / `+14.94%`)  
  * **Book:** Yes Bid `12c` / No Bid `86c` | Spread `2c` | Book Depth `41318` | Expires `38.04h`  
  * **Oracle Proof:** NWS KMIA forecast high (2027-01-02) is 71.0F; bracket 76.0F-77.0F sits +5.0F above forecast.
* **BUCKET_B_MACRO_ENERGY_COMMODITY:** [`KXPAYROLLS-26DEC-T200000`](https://kalshi.com/markets/kxpayrolls-26dec) — Will above 200,000 jobs be added in December 2026? (Above 200,000)  
  * **Action:** Buy No (Limit) @ **95c** x **10 contracts** (Risk `$9.50` to win `$0.50` / `+5.26%`)  
  * **Book:** Yes Bid `3c` / No Bid `94c` | Spread `3c` | Book Depth `86655` | Expires `153.04h`  
  * **Oracle Proof:** Independent longshot bid at 3c Yes (94c No bid, 3c two-sided spread across 13 event market(s)).
* **BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE:** [`KXSERIECGAME-27JAN04P98PES-P98`](https://kalshi.com/markets/kxseriecgame-27jan04p98pes) — Pesaro wins (Pesaro)  
  * **Action:** Buy No (Limit) @ **83c** x **12 contracts** (Risk `$9.96` to win `$2.04` / `+20.48%`)  
  * **Book:** Yes Bid `16c` / No Bid `82c` | Spread `2c` | Book Depth `26754` | Expires `64.54h`  
  * **Oracle Proof:** Independent longshot bid at 16c Yes (82c No bid, 2c two-sided spread across 3 event market(s)).

## 4. Top Uncrowded Maker 'No' Underwriting Candidates

| Rank | Ticker | Bucket | Yes Bid | No Bid | Maker No Bid | Contracts | Spread | Book Depth | Net Return % | Hours Left |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [KXHIGHMIA-27JAN02-B76.5](https://kalshi.com/markets/kxhighmia-27jan02) | BUCKET_A_WEATHER_ATMOSPHERIC | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 41318 | +14.94% | 38.04h |
| 2 | [KXLOWTCHI-27JAN02-B30.5](https://kalshi.com/markets/kxlowtchi-27jan02) | BUCKET_A_WEATHER_ATMOSPHERIC | 6c | 91c | **92c** | **10** (`$9.20`) | 3c | 4585 | +8.7% | 38.04h |
| 3 | [KXPAYROLLS-26DEC-T200000](https://kalshi.com/markets/kxpayrolls-26dec) | BUCKET_B_MACRO_ENERGY_COMMODITY | 3c | 94c | **95c** | **10** (`$9.50`) | 3c | 86655 | +5.26% | 153.04h |
| 4 | [KXSERIECGAME-27JAN04P98PES-P98](https://kalshi.com/markets/kxseriecgame-27jan04p98pes) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 26754 | +20.48% | 64.54h |
| 5 | [KXLALIGATEAMTOTAL-27JAN03MCFELC-MCF3](https://kalshi.com/markets/kxlaligateamtotal-27jan03mcfelc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 25357 | +21.95% | 38.54h |
| 6 | [KXLALIGATEAMTOTAL-27JAN03MCFELC-ELC3](https://kalshi.com/markets/kxlaligateamtotal-27jan03mcfelc) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 24420 | +19.05% | 38.54h |
| 7 | [KXLALIGATEAMTOTAL-27JAN03SANATH-SAN3](https://kalshi.com/markets/kxlaligateamtotal-27jan03sanath) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 20896 | +16.28% | 38.54h |
| 8 | [KXSERIEASPREAD-27JAN06LAZINT-INT2](https://kalshi.com/markets/kxserieaspread-27jan06lazint) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 17c | 81c | **82c** | **12** (`$9.84`) | 2c | 30481 | +21.95% | 113.79h |
| 9 | [KXSERIEA1HSCORE-27JAN03BFCJUV-BFC1JUV0](https://kalshi.com/markets/kxseriea1hscore-27jan03bfcjuv) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 85c | **86c** | **11** (`$9.46`) | 2c | 15067 | +16.28% | 40.79h |
| 10 | [KXSERIEATOTAL-27JAN05ACMFIO-5](https://kalshi.com/markets/kxserieatotal-27jan05acmfio) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 15c | 83c | **84c** | **11** (`$9.24`) | 2c | 30898 | +19.05% | 89.79h |
| 11 | [KXVTBGAME-27JAN040900MBACMO-MBA](https://kalshi.com/markets/kxvtbgame-27jan040900mbacmo) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 7231 | +12.36% | 59.04h |
| 12 | [KXSERIEASPREAD-27JAN06LAZINT-LAZ2](https://kalshi.com/markets/kxserieaspread-27jan06lazint) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 16c | 82c | **83c** | **12** (`$9.96`) | 2c | 108878 | +20.48% | 113.79h |
| 13 | [KXLIGUE11HSCORE-27JAN03PARHAC-PAR2HAC0](https://kalshi.com/markets/kxligue11hscore-27jan03parhac) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 12685 | +14.94% | 37.29h |
| 14 | [KXLIGUE11HSCORE-27JAN03LILRCS-LIL0RCS1](https://kalshi.com/markets/kxligue11hscore-27jan03lilrcs) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 12686 | +14.94% | 37.29h |
| 15 | [KXVTBGAME-27JAN050600SAMLOK-SAM](https://kalshi.com/markets/kxvtbgame-27jan050600samlok) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 13893 | +12.36% | 80.04h |
| 16 | [KXEMPLOYMENTCOMBO-26DEC-4.0-25-99K](https://kalshi.com/markets/kxemploymentcombo-26dec) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 81c | **82c** | **12** (`$9.84`) | 5c | 39167 | +21.95% | 151.52h |
| 17 | [KXLIGAPORTUGALTOTAL-27JAN04ESTCSM-5](https://kalshi.com/markets/kxligaportugaltotal-27jan04estcsm) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 13865 | +14.94% | 66.29h |
| 18 | [KXSERIEA1HSCORE-27JAN03PARNAP-PAR0NAP2](https://kalshi.com/markets/kxseriea1hscore-27jan03parnap) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 11c | 87c | **88c** | **11** (`$9.68`) | 2c | 9987 | +13.64% | 38.04h |
| 19 | [KXLIGUE11HSCORE-27JAN03RCLPSG-RCL0PSG2](https://kalshi.com/markets/kxligue11hscore-27jan03rclpsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 13578 | +12.36% | 40.79h |
| 20 | [KXSOLD-27JAN0817-T61.9999](https://kalshi.com/markets/kxsold-27jan0817) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 14c | 83c | **84c** | **11** (`$9.24`) | 3c | 30926 | +19.05% | 160.12h |
| 21 | [KXLIGUE11HSCORE-27JAN03RCLPSG-RCL1PSG1](https://kalshi.com/markets/kxligue11hscore-27jan03rclpsg) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 88c | **89c** | **11** (`$9.79`) | 2c | 13884 | +12.36% | 40.79h |
| 22 | [KXXRPD-27JAN0817-T0.7799](https://kalshi.com/markets/kxxrpd-27jan0817) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 12c | 86c | **87c** | **11** (`$9.57`) | 2c | 90665 | +14.94% | 160.12h |
| 23 | [KXVTBGAME-27JAN040430UNIDIN-DIN](https://kalshi.com/markets/kxvtbgame-27jan040430unidin) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 10c | 82c | **83c** | **12** (`$9.96`) | 8c | 5123 | +20.48% | 54.54h |
| 24 | [KXAPRPOTUS-27JAN08-38.2](https://kalshi.com/markets/kxaprpotus-27jan08) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 13c | 82c | **83c** | **12** (`$9.96`) | 5c | 41233 | +20.48% | 154.04h |
| 25 | [KXXRP-27JAN0817-B0.6499500](https://kalshi.com/markets/kxxrp-27jan0817) | BUCKET_C_CORPORATE_PROCEDURAL_ENTERTAINMENT_SPACE | 2c | 94c | **95c** | **10** (`$9.50`) | 4c | 14460 | +5.26% | 160.12h |
