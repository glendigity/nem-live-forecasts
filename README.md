# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T05:05:00+11:00`
- **Published (Sydney):** `2026-12-21T04:57:14.688139+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `535d14b3eb27506699ddbc91e4fcb049aa7c51b235dcf04960d44e05853c7eb7`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.29 | **94.14** | 86.4 / 94.4 / 101.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 84.25 | **85.12** | 79.0 / 85.0 / 91.5 | +0.0 MW | +0.0 MW |
| **SA1** | 97.06 | **97.23** | 87.2 / 96.9 / 108.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.13 | **87.12** | 79.2 / 86.6 / 96.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 93.73 | **91.49** | 83.7 / 91.5 / 99.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3247` (`v3`: 825 · `v4`: 1516 · `v5`: 906)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,364,024.63` vs AEMO Baseline `A$1,105,146.64` (**+258,877.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,340,854.04` vs AEMO Baseline `A$1,082,062.42` (**+258,791.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,596.32` vs AEMO Baseline `A$42,369.37` (**-5,773.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,655.93` (`391.9 MWh`) vs AEMO Baseline `A$1,131,630.98` (`575.4 MWh`) (**+236,024.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.87 | 10.61 | -28.6% |
| QLD1 | 12.76 | 9.50 | -25.6% |
| SA1 | 34.95 | 29.40 | -15.9% |
| TAS1 | 14.97 | 11.68 | -22.0% |
| VIC1 | 15.97 | 12.30 | -23.0% |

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
