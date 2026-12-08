# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T19:10:00+11:00`
- **Published (Sydney):** `2026-12-08T19:02:07.811591+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `653ad024b9dc45ab823355ac27dbf149e371dd13bb04eefbdc188a025963e521`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 98.95 | **100.80** | 92.0 / 100.2 / 112.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.21 | **102.01** | 92.8 / 100.7 / 115.6 | +0.0 MW | +0.0 MW |
| **SA1** | 62.81 | **80.99** | 59.0 / 77.7 / 114.0 | -100.0 MW | -100.0 MW |
| **TAS1** | 40.77 | **47.45** | 30.5 / 46.1 / 69.4 | -100.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **71.99** | 33.9 / 73.2 / 105.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `83`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$27,460.09` vs AEMO Baseline `A$23,425.92` (**+4,034.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$26,192.73` vs AEMO Baseline `A$22,232.34` (**+3,960.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,384.92` vs AEMO Baseline `A$1,607.84` (**-222.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$45,662.41` (`995.9 MWh`) vs AEMO Baseline `A$32,538.95` (`827.1 MWh`) (**+13,123.45**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.59 | 12.39 | -15.1% |
| QLD1 | 11.66 | 8.95 | -23.2% |
| SA1 | 5.71 | 4.92 | -13.8% |
| TAS1 | 33.71 | 20.25 | -39.9% |
| VIC1 | 28.38 | 18.12 | -36.1% |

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
