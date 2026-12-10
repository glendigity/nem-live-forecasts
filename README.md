# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T12:25:00+11:00`
- **Published (Sydney):** `2026-12-10T12:17:08.824307+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `f2fce0519c2f5c660ab8a13d926ae844aa60cfea2f372932b801d7a3a78efd0d`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 54.96 | **59.34** | 50.0 / 59.5 / 68.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.55 | **57.85** | 49.6 / 57.3 / 68.1 | -100.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-5.15** | -14.7 / -4.6 / 2.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.16 | **12.18** | -9.8 / 8.8 / 45.8 | +0.0 MW | +100.0 MW |
| **VIC1** | -18.62 | **-14.16** | -21.9 / -14.3 / -5.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `576`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$173,836.13` vs AEMO Baseline `A$161,815.87` (**+12,020.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$169,524.40` vs AEMO Baseline `A$158,168.60` (**+11,355.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,150.86` vs AEMO Baseline `A$4,711.49` (**-560.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$167,709.94` (`326.1 MWh`) vs AEMO Baseline `A$154,731.69` (`321.3 MWh`) (**+12,978.24**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.11 | 9.43 | -6.8% |
| QLD1 | 9.72 | 7.76 | -20.2% |
| SA1 | 29.84 | 18.60 | -37.7% |
| TAS1 | 11.24 | 9.11 | -18.9% |
| VIC1 | 11.43 | 9.71 | -15.1% |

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
