# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T19:45:00+11:00`
- **Published (Sydney):** `2026-12-09T19:37:09.445796+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `b7f1b74f419af9654371f5822b9c3f5b63154d056c5d32d8c69bb73422668db5`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.54 | **126.02** | 115.8 / 126.2 / 136.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 121.12 | **130.90** | 122.2 / 130.3 / 141.8 | +0.0 MW | +0.0 MW |
| **SA1** | 14.15 | **39.39** | 15.9 / 37.8 / 67.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.40 | **-5.92** | -10.1 / -6.4 / -0.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-6.90** | -12.0 / -6.9 / -1.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `378`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,745.04` vs AEMO Baseline `A$101,235.80` (**+20,509.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,443.26` vs AEMO Baseline `A$98,331.14` (**+20,112.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,345.08` vs AEMO Baseline `A$3,883.19` (**-538.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$145,331.79` (`935.1 MWh`) vs AEMO Baseline `A$117,884.48` (`926.1 MWh`) (**+27,447.31**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.67 | 10.13 | -5.0% |
| QLD1 | 10.64 | 8.51 | -20.0% |
| SA1 | 17.18 | 12.61 | -26.6% |
| TAS1 | 14.39 | 11.30 | -21.4% |
| VIC1 | 14.90 | 11.65 | -21.8% |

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
