# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T22:15:00+11:00`
- **Published (Sydney):** `2026-12-10T22:07:10.917622+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `2e4c7bab0e2fc548024e5b0ab2dc213e11b5c7c7b1651d7ef2b41502be532065`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 200.75 | **202.89** | 182.8 / 202.8 / 223.4 | +100.0 MW | +100.0 MW |
| **QLD1** | 205.54 | **228.68** | 207.7 / 226.6 / 255.4 | +100.0 MW | +100.0 MW |
| **SA1** | 126.62 | **133.37** | 122.0 / 132.3 / 147.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.16 | **84.29** | 78.1 / 84.4 / 90.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.97 | **94.75** | 85.5 / 94.5 / 104.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `696`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$194,153.98` vs AEMO Baseline `A$163,989.64` (**+30,164.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$188,748.36` vs AEMO Baseline `A$159,332.08` (**+29,416.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,012.23` vs AEMO Baseline `A$6,655.94` (**-643.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$239,794.61` (`833.0 MWh`) vs AEMO Baseline `A$205,992.98` (`784.5 MWh`) (**+33,801.63**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.57 | 11.15 | -3.6% |
| QLD1 | 11.71 | 9.89 | -15.5% |
| SA1 | 27.24 | 17.42 | -36.0% |
| TAS1 | 12.24 | 9.69 | -20.8% |
| VIC1 | 13.61 | 10.74 | -21.1% |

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
