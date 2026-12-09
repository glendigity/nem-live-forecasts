# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T06:20:00+11:00`
- **Published (Sydney):** `2026-12-10T06:12:12.483059+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `2d229fbec74a4691e0e4b6ba70dcb9948274c8e50bbadac24d6c0ef33cd8a091`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 138.20 | **137.56** | 121.2 / 137.6 / 153.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 128.81 | **133.59** | 119.5 / 133.5 / 147.8 | +100.0 MW | +0.0 MW |
| **SA1** | 60.01 | **68.69** | 57.7 / 66.8 / 85.4 | +100.0 MW | +0.0 MW |
| **TAS1** | 13.09 | **14.88** | 10.9 / 14.1 / 21.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **20.10** | 11.4 / 17.7 / 36.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `504`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$152,854.47` vs AEMO Baseline `A$121,303.59` (**+31,550.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$149,118.61` vs AEMO Baseline `A$118,115.60` (**+31,003.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,754.17` vs AEMO Baseline `A$4,317.60` (**-563.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$150,093.16` (`683.2 MWh`) vs AEMO Baseline `A$124,175.93` (`702.4 MWh`) (**+25,917.22**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.55 | -7.5% |
| QLD1 | 10.02 | 7.89 | -21.3% |
| SA1 | 17.87 | 12.21 | -31.7% |
| TAS1 | 11.82 | 9.56 | -19.1% |
| VIC1 | 12.38 | 10.34 | -16.4% |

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
