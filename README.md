# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T15:45:00+11:00`
- **Published (Sydney):** `2026-12-08T15:37:50.990669+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `37b3b8ef6af863bca158e9b4b3cc94d59cc881f389943e5d4b62bb128bf6e28f`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.51 | **-4.95** | -10.2 / -4.9 / 0.0 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.80 | **-5.13** | -8.8 / -5.5 / -0.1 | +0.0 MW | -100.0 MW |
| **SA1** | -15.46 | **-12.52** | -24.3 / -12.1 / -2.1 | +0.0 MW | -100.0 MW |
| **TAS1** | -34.43 | **-23.27** | -45.1 / -24.1 / 1.6 | -100.0 MW | +0.0 MW |
| **VIC1** | -33.03 | **-28.36** | -43.3 / -28.3 / -13.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `47`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$13,688.38` vs AEMO Baseline `A$10,988.66` (**+2,699.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$13,050.16` vs AEMO Baseline `A$10,353.42` (**+2,696.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$299.57` vs AEMO Baseline `A$304.02` (**-4.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$13,349.73` (`499.5 MWh`) vs AEMO Baseline `A$10,657.44` (`546.5 MWh`) (**+2,692.29**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.62 | 9.42 | -2.1% |
| QLD1 | 4.63 | 4.05 | -12.6% |
| SA1 | 5.45 | 3.56 | -34.7% |
| TAS1 | 39.13 | 17.99 | -54.0% |
| VIC1 | 23.12 | 9.92 | -57.1% |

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
