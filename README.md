# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T13:55:00+11:00`
- **Published (Sydney):** `2026-12-11T13:47:09.043852+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `f58568e52d71d1fec792ea614758741493c9ce82bce9524d4c808bce000da6d5`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.24 | **84.54** | 72.2 / 85.1 / 95.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 80.64 | **83.89** | 72.8 / 83.3 / 96.9 | +0.0 MW | +0.0 MW |
| **SA1** | 25.01 | **22.02** | 5.8 / 24.0 / 31.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -46.08 | **-33.52** | -51.0 / -35.0 / -10.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-31.99** | -49.7 / -31.5 / -15.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `57`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-1,906.52` vs AEMO Baseline `A$10,801.05` (**-12,707.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-2,320.50` vs AEMO Baseline `A$10,317.19` (**-12,637.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$644.63` vs AEMO Baseline `A$681.67` (**-37.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$445.81` (`318.5 MWh`) vs AEMO Baseline `A$-3,436.42` (`209.3 MWh`) (**+3,882.23**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 3.42 | 3.41 | -0.5% |
| QLD1 | 8.01 | 5.81 | -27.5% |
| SA1 | 5.67 | 5.29 | -6.6% |
| TAS1 | 14.98 | 8.57 | -42.8% |
| VIC1 | 10.81 | 8.16 | -24.5% |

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
