# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T04:40:00+11:00`
- **Published (Sydney):** `2026-12-09T04:32:11.658531+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8c5a177f6428f559072a1083c2b6d4b541e850249045a45431f263a4ea3c976c`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0440.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.93 | **79.19** | 73.1 / 79.1 / 85.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.10 | **73.23** | 67.7 / 73.1 / 79.0 | +0.0 MW | +0.0 MW |
| **SA1** | 71.83 | **74.67** | 68.1 / 74.0 / 83.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 67.38 | **68.11** | 62.9 / 68.4 / 72.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 69.80 | **70.45** | 63.9 / 70.3 / 77.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `200`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$34,164.25` vs AEMO Baseline `A$27,172.25` (**+6,992.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$32,735.62` vs AEMO Baseline `A$25,903.67` (**+6,831.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,957.82` vs AEMO Baseline `A$2,231.04` (**-273.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$63,313.68` (`877.1 MWh`) vs AEMO Baseline `A$48,960.69` (`779.2 MWh`) (**+14,352.99**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.90 | 7.91 | -11.1% |
| QLD1 | 7.28 | 6.17 | -15.3% |
| SA1 | 8.50 | 5.44 | -36.0% |
| TAS1 | 18.71 | 11.92 | -36.3% |
| VIC1 | 17.65 | 11.41 | -35.3% |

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
