# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T18:35:00+11:00`
- **Published (Sydney):** `2026-12-11T18:27:40.645939+11:00` (**`+140s`** before interval start)
- **SHA-256 Digest:** `62c44063ce98540c6187671473d3efcac5d85baad6ae33efb98277078640be0f`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 155.75 | **169.38** | 146.5 / 168.0 / 197.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 160.50 | **193.98** | 167.2 / 190.0 / 233.3 | +0.0 MW | +0.0 MW |
| **SA1** | 170.70 | **196.39** | 140.7 / 191.4 / 267.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 0.08 | **30.57** | 4.4 / 26.2 / 69.5 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.00 | **44.24** | 10.4 / 43.5 / 78.1 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `111`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$33,383.34` vs AEMO Baseline `A$13,555.88` (**+19,827.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$32,155.38` vs AEMO Baseline `A$12,106.96` (**+20,048.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,124.74` vs AEMO Baseline `A$2,134.31` (**-9.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$50,541.87` (`753.8 MWh`) vs AEMO Baseline `A$31,642.90` (`733.7 MWh`) (**+18,898.97**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.87 | 10.18 | -14.3% |
| QLD1 | 16.09 | 11.34 | -29.6% |
| SA1 | 22.01 | 17.40 | -21.0% |
| TAS1 | 20.85 | 14.07 | -32.5% |
| VIC1 | 45.00 | 28.42 | -36.8% |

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
