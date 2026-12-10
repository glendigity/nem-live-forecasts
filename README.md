# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T14:50:00+11:00`
- **Published (Sydney):** `2026-12-10T14:42:51.344525+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `f1d560a4f1124147f5475ec2390075770d4ceb74bc5617900f55d3d7d8aab9f9`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 0.02 | **12.16** | -1.4 / 10.1 / 32.3 | -100.0 MW | -100.0 MW |
| **QLD1** | 0.02 | **8.65** | -3.3 / 5.6 / 30.9 | -100.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-8.85** | -24.7 / -6.8 / -0.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -45.85 | **-45.86** | -65.0 / -46.1 / -25.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -59.03 | **-54.34** | -69.3 / -54.1 / -40.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `606`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$166,566.61` vs AEMO Baseline `A$158,343.23` (**+8,223.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$162,063.21` vs AEMO Baseline `A$154,535.17` (**+7,528.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,569.96` vs AEMO Baseline `A$5,130.12` (**-560.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$166,633.54` (`502.8 MWh`) vs AEMO Baseline `A$159,664.69` (`469.5 MWh`) (**+6,968.84**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.93 | 9.40 | -5.3% |
| QLD1 | 9.63 | 7.73 | -19.7% |
| SA1 | 28.47 | 17.82 | -37.4% |
| TAS1 | 11.75 | 9.09 | -22.6% |
| VIC1 | 11.05 | 9.46 | -14.4% |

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
