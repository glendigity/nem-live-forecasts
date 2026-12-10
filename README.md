# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T15:10:00+11:00`
- **Published (Sydney):** `2026-12-10T15:03:19.624263+11:00` (**`+101s`** before interval start)
- **SHA-256 Digest:** `edce876458036cc146b17b25b62684c9913f3fcd9cf572854a2e0dbaec44635d`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 0.00 | **12.65** | -1.0 / 10.2 / 34.7 | -100.0 MW | -100.0 MW |
| **QLD1** | 0.00 | **6.21** | -3.2 / 4.0 / 23.4 | -100.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-6.27** | -16.9 / -5.4 / 1.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-27.52** | -52.9 / -26.3 / -5.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.00 | **-56.62** | -78.8 / -55.4 / -38.4 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `612`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$170,441.48` vs AEMO Baseline `A$159,638.31` (**+10,803.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$165,787.82` vs AEMO Baseline `A$155,696.92` (**+10,090.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,638.24` vs AEMO Baseline `A$5,197.80` (**-559.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$174,316.52` (`624.6 MWh`) vs AEMO Baseline `A$162,068.99` (`592.4 MWh`) (**+12,247.53**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.06 | 9.56 | -5.0% |
| QLD1 | 9.67 | 7.84 | -19.0% |
| SA1 | 28.20 | 17.67 | -37.3% |
| TAS1 | 11.76 | 9.13 | -22.3% |
| VIC1 | 11.04 | 9.50 | -14.0% |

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
