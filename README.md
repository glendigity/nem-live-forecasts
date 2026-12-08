# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T18:10:00+11:00`
- **Published (Sydney):** `2026-12-08T18:02:34.574615+11:00` (**`+146s`** before interval start)
- **SHA-256 Digest:** `49b3b4af432e5c869634a863b1884fdd3a39900e586a98eab470ee5d8d6ec2aa`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -0.51 | **34.34** | 6.8 / 32.0 / 69.9 | -100.0 MW | -100.0 MW |
| **QLD1** | -0.48 | **38.77** | 9.0 / 36.7 / 75.4 | -17.6 MW | -100.0 MW |
| **SA1** | -6.00 | **-7.85** | -16.6 / -7.3 / -1.2 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.04 | **1.39** | -3.6 / 0.8 / 8.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -1.41 | **-0.09** | -5.6 / -0.3 / 6.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `71`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$26,451.53` vs AEMO Baseline `A$19,257.47` (**+7,194.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$25,393.15` vs AEMO Baseline `A$18,222.22` (**+7,170.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,104.97` vs AEMO Baseline `A$1,169.65` (**-64.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$36,132.60` (`870.1 MWh`) vs AEMO Baseline `A$26,662.31` (`848.4 MWh`) (**+9,470.29**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 10.90 | -7.3% |
| QLD1 | 8.00 | 6.91 | -13.6% |
| SA1 | 5.96 | 5.18 | -13.2% |
| TAS1 | 38.44 | 22.91 | -40.4% |
| VIC1 | 32.54 | 20.71 | -36.4% |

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
