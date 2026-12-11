# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T11:10:00+11:00`
- **Published (Sydney):** `2026-12-11T11:02:30.764048+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `ab5971a249d78bc04904c51ed4ec2492e7165ab8d92e9b466d5cb6ca74e41ad8`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.21 | **70.59** | 60.7 / 71.0 / 79.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 66.98 | **68.11** | 60.5 / 67.7 / 77.3 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-1.71** | -7.8 / -2.0 / 5.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -13.54 | **-11.81** | -15.5 / -12.4 / -5.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -13.45 | **-10.78** | -16.6 / -10.9 / -4.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `27`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-2,947.15` vs AEMO Baseline `A$8,377.30` (**-11,324.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-3,247.68` vs AEMO Baseline `A$7,985.64` (**-11,233.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$284.50` vs AEMO Baseline `A$272.51` (**+11.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$372.20` (`324.5 MWh`) vs AEMO Baseline `A$-1,764.65` (`259.1 MWh`) (**+2,136.85**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.49 | 4.63 | +3.2% |
| QLD1 | 8.14 | 6.65 | -18.3% |
| SA1 | 6.88 | 5.01 | -27.1% |
| TAS1 | 6.54 | 4.99 | -23.7% |
| VIC1 | 7.11 | 6.25 | -12.1% |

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
