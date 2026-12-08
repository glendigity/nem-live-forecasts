# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T11:20:00+11:00`
- **Published (Sydney):** `2026-12-08T11:12:12.049848+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `0d007d92f72948bbb90b7853b7b8225927adc10a8c5bfb54dbdf12108e031124`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 39.01 | **23.34** | -2.6 / 24.0 / 48.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 0.00 | **2.17** | -1.2 / 1.8 / 7.0 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **-4.93** | -11.9 / -4.6 / 0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.95** | -13.7 / -8.0 / -1.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -33.03 | **-7.45** | -27.1 / -7.5 / 12.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `21`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$6,445.78` vs AEMO Baseline `A$4,164.40` (**+2,281.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,124.23` vs AEMO Baseline `A$3,747.91` (**+2,376.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$0.00` vs AEMO Baseline `A$0.00` (**+0.00**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$5,228.71` (`274.4 MWh`) vs AEMO Baseline `A$2,658.04` (`395.0 MWh`) (**+2,570.66**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.02 | 11.05 | +10.4% |
| QLD1 | 8.76 | 6.59 | -24.7% |
| SA1 | 8.00 | 4.56 | -43.0% |
| TAS1 | 46.48 | 12.98 | -72.1% |
| VIC1 | 9.28 | 3.87 | -58.4% |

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
