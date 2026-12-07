# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T06:45:00+11:00`
- **Published (Sydney):** `2026-12-08T06:37:07.222354+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `91bdfe8b08b7867946517dcd8e8f444ce35de12694a0e9f8c6ebd7560eb549c6`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.46 | **76.39** | 61.8 / 77.8 / 87.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **77.59** | 64.9 / 78.4 / 88.4 | +0.0 MW | +100.0 MW |
| **SA1** | 84.75 | **71.65** | 58.1 / 72.3 / 83.2 | +0.0 MW | +100.0 MW |
| **TAS1** | 74.12 | **73.74** | 70.0 / 73.8 / 77.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 91.44 | **76.78** | 64.6 / 77.5 / 87.0 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `116`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$40,718.25` vs AEMO Baseline `A$16,886.34` (**+23,831.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$39,593.09` vs AEMO Baseline `A$15,324.46` (**+24,268.63**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$3,318.00` (`54.2 MWh`) vs AEMO Baseline `A$1,652.07` (`334.4 MWh`) (**+1,665.93**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.39 | 5.67 | -32.5% |
| QLD1 | 6.57 | 5.48 | -16.6% |
| SA1 | 27.41 | 13.28 | -51.6% |
| TAS1 | 8.97 | 7.79 | -13.2% |
| VIC1 | 9.65 | 7.45 | -22.8% |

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
