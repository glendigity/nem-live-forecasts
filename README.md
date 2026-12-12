# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T10:30:00+11:00`
- **Published (Sydney):** `2026-12-13T10:22:11.173455+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8e41efea770ac955295a00863e1ebd4bd8ff0ce5aff3d5cf55947baefab626a3`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.57 | **78.60** | 65.9 / 79.4 / 89.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.76 | **69.17** | 59.4 / 69.5 / 78.3 | +0.0 MW | -100.0 MW |
| **SA1** | 23.50 | **60.24** | 22.8 / 55.0 / 112.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.16 | **73.80** | 68.4 / 73.8 / 79.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 71.74 | **70.75** | 58.0 / 71.3 / 82.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1397` (`v3`: 825 · `v4`: 572)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,252.32` vs AEMO Baseline `A$469,848.88` (**+110,403.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,455.23` vs AEMO Baseline `A$459,550.28` (**+109,904.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,319.36` vs AEMO Baseline `A$16,784.62` (**-1,465.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$549,702.86` (`69.1 MWh`) vs AEMO Baseline `A$437,643.59` (`25.0 MWh`) (**+112,059.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.92 | 11.45 | -17.8% |
| QLD1 | 14.65 | 11.01 | -24.9% |
| SA1 | 27.56 | 19.86 | -27.9% |
| TAS1 | 14.14 | 12.14 | -14.1% |
| VIC1 | 17.90 | 14.16 | -20.9% |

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
