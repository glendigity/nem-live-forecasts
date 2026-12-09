# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T13:50:00+11:00`
- **Published (Sydney):** `2026-12-09T13:42:55.948710+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `93c03b2f8dd4754e3db5e4dbe25ed769bed6596fe1e822978d7a6e10af928b75`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.28 | **25.55** | 16.9 / 25.4 / 34.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 24.81 | **45.12** | 26.0 / 42.7 / 72.1 | +0.0 MW | +0.0 MW |
| **SA1** | -178.00 | **-149.95** | -220.2 / -145.3 / -90.4 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.04 | **0.08** | -5.5 / 0.5 / 4.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.32 | **-57.41** | -66.7 / -56.9 / -49.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `307`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$99,386.95` vs AEMO Baseline `A$78,244.37` (**+21,142.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$96,818.28` vs AEMO Baseline `A$76,048.24` (**+20,770.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,413.42` vs AEMO Baseline `A$2,774.10` (**-360.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$98,491.31` (`443.2 MWh`) vs AEMO Baseline `A$76,232.68` (`523.7 MWh`) (**+22,258.62**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.07 | 9.24 | -8.2% |
| QLD1 | 8.13 | 6.93 | -14.7% |
| SA1 | 13.10 | 9.17 | -30.0% |
| TAS1 | 14.22 | 10.38 | -27.0% |
| VIC1 | 14.79 | 10.35 | -30.0% |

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
