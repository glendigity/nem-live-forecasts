# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T19:05:00+11:00`
- **Published (Sydney):** `2026-12-08T18:57:10.399931+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `5d70df9cc3b388ec80bbd73695a038c55ddd6a4666fb2ffa8558a5d61b0c15f0`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.69 | **99.82** | 88.0 / 98.7 / 115.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.48 | **102.48** | 88.7 / 100.6 / 122.5 | +0.0 MW | +0.0 MW |
| **SA1** | 10.75 | **71.21** | 22.6 / 66.4 / 133.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 10.46 | **76.02** | 29.1 / 78.4 / 116.2 | -100.0 MW | -100.0 MW |
| **VIC1** | 10.50 | **64.62** | 25.6 / 63.9 / 104.5 | -100.0 MW | -100.0 MW |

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
