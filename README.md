# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T08:25:00+11:00`
- **Published (Sydney):** `2026-12-08T08:17:10.473537+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `7df4ee376077fa1ef3c30699b037d5927deb6b1cb865a147de264baf2bf41285`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 49.10 | **52.75** | 38.3 / 51.2 / 73.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **43.12** | 30.9 / 43.8 / 52.9 | +0.0 MW | +0.0 MW |
| **SA1** | -15.46 | **-16.79** | -21.7 / -16.7 / -12.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 43.49 | **45.22** | 42.4 / 44.7 / 50.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 42.66 | **42.95** | 34.4 / 43.3 / 50.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `133`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$46,224.34` vs AEMO Baseline `A$27,877.57` (**+18,346.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$45,010.62` vs AEMO Baseline `A$26,033.60` (**+18,977.02**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$25,749.29` (`9.0 MWh`) vs AEMO Baseline `A$8,059.01` (`68.2 MWh`) (**+17,690.28**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.85 | 5.70 | -35.6% |
| QLD1 | 7.00 | 5.59 | -20.1% |
| SA1 | 28.75 | 14.30 | -50.3% |
| TAS1 | 9.16 | 7.73 | -15.6% |
| VIC1 | 10.08 | 7.44 | -26.1% |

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
