# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T03:20:00+11:00`
- **Published (Sydney):** `2026-12-29T03:13:35.152364+11:00` (**`+85s`** before interval start)
- **SHA-256 Digest:** `2eb17a59580b405f7ee2d17ea3aeca8d3ebc3c606b2f037d7ab8b4a7cc1a5194`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **117.67** | 107.0 / 118.2 / 126.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 120.63 | **119.88** | 109.6 / 119.7 / 130.6 | +0.0 MW | +0.0 MW |
| **SA1** | 84.99 | **76.31** | 54.9 / 78.2 / 91.7 | +0.0 MW | +37.7 MW |
| **TAS1** | 64.27 | **62.49** | 55.3 / 62.4 / 69.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **27.74** | 21.3 / 26.8 / 37.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5422` (`v3`: 825 · `v4`: 1516 · `v5`: 3081)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,188,795.88` vs AEMO Baseline `A$1,813,353.88` (**+375,442.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,148,984.55` vs AEMO Baseline `A$1,775,993.78` (**+372,990.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,103.69` vs AEMO Baseline `A$59,412.57` (**-7,308.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,161,890.81` (`38.4 MWh`) vs AEMO Baseline `A$1,799,824.07` (`77.3 MWh`) (**+362,066.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.30 | 9.34 | -24.1% |
| QLD1 | 10.50 | 7.93 | -24.5% |
| SA1 | 27.95 | 22.53 | -19.4% |
| TAS1 | 18.59 | 12.96 | -30.3% |
| VIC1 | 22.17 | 15.98 | -27.9% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
