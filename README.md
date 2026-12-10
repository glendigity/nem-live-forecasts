# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T13:55:00+11:00`
- **Published (Sydney):** `2026-12-10T13:47:08.113727+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `bd7e64b732f4863d573e4dc0a871c4bc39a2e3a76a21955abd8ac66a22944d6c`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.02 | **64.20** | 54.3 / 64.1 / 74.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 64.30 | **69.23** | 59.2 / 67.9 / 83.6 | -100.0 MW | +0.0 MW |
| **SA1** | -9.13 | **-9.64** | -21.4 / -8.7 / -1.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-20.85** | -41.8 / -19.0 / -5.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.20 | **-31.08** | -41.7 / -30.7 / -21.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `594`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$166,962.05` vs AEMO Baseline `A$159,699.23` (**+7,262.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$162,525.32` vs AEMO Baseline `A$155,985.29` (**+6,540.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,372.23` vs AEMO Baseline `A$4,933.66` (**-561.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$166,824.76` (`441.4 MWh`) vs AEMO Baseline `A$153,825.36` (`382.7 MWh`) (**+12,999.40**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.97 | 9.37 | -6.0% |
| QLD1 | 9.61 | 7.68 | -20.1% |
| SA1 | 29.01 | 18.11 | -37.6% |
| TAS1 | 11.51 | 9.05 | -21.4% |
| VIC1 | 11.19 | 9.52 | -14.9% |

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
