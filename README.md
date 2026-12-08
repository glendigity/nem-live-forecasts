# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T07:15:00+11:00`
- **Published (Sydney):** `2026-12-09T07:07:10.573395+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `b7157d4db7daf7f5c2d7913492bdd2ff22181d8b86841d97604b87660b69a7a5`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.53 | **42.28** | 26.4 / 43.1 / 56.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 58.70 | **36.47** | 16.8 / 37.1 / 55.2 | +0.0 MW | +0.0 MW |
| **SA1** | 58.01 | **28.03** | 4.0 / 26.9 / 55.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 54.59 | **44.32** | 25.4 / 44.7 / 61.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **29.99** | 14.4 / 28.9 / 48.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `230`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$71,690.92` vs AEMO Baseline `A$48,127.73` (**+23,563.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$69,678.95` vs AEMO Baseline `A$46,492.49` (**+23,186.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,049.93` vs AEMO Baseline `A$2,343.86` (**-293.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$56,244.38` (`244.4 MWh`) vs AEMO Baseline `A$46,063.65` (`431.7 MWh`) (**+10,180.73**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.23 | 8.33 | -9.8% |
| QLD1 | 7.46 | 6.54 | -12.3% |
| SA1 | 8.53 | 5.78 | -32.2% |
| TAS1 | 17.54 | 11.63 | -33.7% |
| VIC1 | 16.79 | 11.24 | -33.0% |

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
