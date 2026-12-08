# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T04:25:00+11:00`
- **Published (Sydney):** `2026-12-09T04:17:12.324359+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `9fe37636b5c065c5d62e63d08b8c99380dd4c8063f2df89405d5ee014ef4d7b3`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.93 | **79.73** | 74.1 / 79.6 / 85.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.47 | **75.64** | 70.5 / 75.4 / 81.3 | +0.0 MW | +0.0 MW |
| **SA1** | 71.59 | **73.88** | 68.2 / 73.4 / 80.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 69.71 | **70.89** | 66.3 / 71.1 / 74.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 70.28 | **71.01** | 65.1 / 71.0 / 76.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `196`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$33,140.77` vs AEMO Baseline `A$27,172.25` (**+5,968.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$31,728.80` vs AEMO Baseline `A$25,903.67` (**+5,825.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,945.54` vs AEMO Baseline `A$2,215.56` (**-270.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$62,115.49` (`895.2 MWh`) vs AEMO Baseline `A$47,992.37` (`779.2 MWh`) (**+14,123.12**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.89 | 7.90 | -11.2% |
| QLD1 | 7.27 | 6.15 | -15.5% |
| SA1 | 8.46 | 5.38 | -36.4% |
| TAS1 | 18.92 | 12.00 | -36.6% |
| VIC1 | 17.83 | 11.48 | -35.7% |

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
