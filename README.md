# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T09:15:00+11:00`
- **Published (Sydney):** `2026-12-09T09:07:45.557930+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `1304f627e11b3e278ea31b2793a06973a05c3267c5cae25ee763715142201766`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 50.01 | **46.92** | 28.2 / 47.8 / 63.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.75 | **45.36** | 25.1 / 46.2 / 63.3 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.82** | -15.0 / -7.5 / -2.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.12 | **1.03** | -1.8 / 0.7 / 5.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-41.68** | -48.0 / -41.9 / -34.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `254`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$78,034.17` vs AEMO Baseline `A$53,709.77` (**+24,324.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$75,839.25` vs AEMO Baseline `A$51,871.97` (**+23,967.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,145.95` vs AEMO Baseline `A$2,488.03` (**-342.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$73,630.44` (`129.5 MWh`) vs AEMO Baseline `A$50,710.28` (`293.6 MWh`) (**+22,920.16**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.07 | -12.2% |
| QLD1 | 8.19 | 6.95 | -15.1% |
| SA1 | 8.71 | 6.48 | -25.6% |
| TAS1 | 16.59 | 11.67 | -29.6% |
| VIC1 | 15.97 | 10.73 | -32.8% |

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
