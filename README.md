# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T08:25:00+11:00`
- **Published (Sydney):** `2026-12-10T08:17:07.709868+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `155b689ae8aea705c0799397a1c4aac9e9cd22a4df2b5d33be36a2db18c93584`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.60 | **69.46** | 58.2 / 69.4 / 81.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 63.80 | **68.09** | 55.1 / 67.7 / 82.3 | +0.0 MW | +0.0 MW |
| **SA1** | 330.01 | **553.70** | 192.0 / 430.3 / 1319.7 | +85.0 MW | +100.0 MW |
| **TAS1** | -6.97 | **-6.71** | -10.2 / -6.8 / -2.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-7.05** | -11.7 / -7.3 / -1.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `528`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$173,255.12` vs AEMO Baseline `A$148,094.54` (**+25,160.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$169,233.81` vs AEMO Baseline `A$144,629.99` (**+24,603.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,859.07` vs AEMO Baseline `A$4,443.36` (**-584.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$132,315.57` (`373.6 MWh`) vs AEMO Baseline `A$113,057.92` (`402.4 MWh`) (**+19,257.65**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.43 | 9.56 | -8.4% |
| QLD1 | 9.99 | 7.89 | -20.9% |
| SA1 | 19.11 | 14.05 | -26.5% |
| TAS1 | 11.49 | 9.30 | -19.0% |
| VIC1 | 11.98 | 10.14 | -15.4% |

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
