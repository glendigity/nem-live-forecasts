# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T08:55:00+11:00`
- **Published (Sydney):** `2026-12-13T08:47:10.757677+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `a71408717ec70f172d55890ec6044bb691ca772eea571ee99157b23800577abd`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.92 | **70.08** | 58.4 / 70.6 / 80.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.88 | **57.32** | 48.7 / 57.2 / 66.6 | -100.0 MW | +0.0 MW |
| **SA1** | 40.51 | **58.38** | 35.7 / 54.7 / 93.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 70.46 | **71.88** | 65.1 / 71.7 / 79.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 64.31 | **64.15** | 52.0 / 64.6 / 75.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1379` (`v3`: 825 · `v4`: 554)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$581,139.92` vs AEMO Baseline `A$467,115.41` (**+114,024.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$570,359.49` vs AEMO Baseline `A$456,855.98` (**+113,503.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,044.72` vs AEMO Baseline `A$16,533.90` (**-1,489.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$556,387.23` (`53.8 MWh`) vs AEMO Baseline `A$445,326.81` (`67.5 MWh`) (**+111,060.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.05 | 11.54 | -17.9% |
| QLD1 | 14.75 | 11.07 | -25.0% |
| SA1 | 27.64 | 19.96 | -27.8% |
| TAS1 | 14.20 | 12.19 | -14.1% |
| VIC1 | 18.02 | 14.22 | -21.1% |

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
