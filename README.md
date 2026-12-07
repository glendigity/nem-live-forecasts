# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T04:30:00+11:00`
- **Published (Sydney):** `2026-12-08T04:22:09.196874+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `8acbd69c2533b360cb2c8b3b21db6a1c956d0c8b40e81e49d3d2f35f65f7fab1`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.18 | **86.47** | 78.5 / 86.1 / 96.0 | +0.0 MW | -86.7 MW |
| **QLD1** | 75.83 | **82.66** | 75.3 / 82.2 / 91.8 | -100.0 MW | -100.0 MW |
| **SA1** | 101.02 | **90.51** | 76.4 / 91.1 / 103.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 94.38 | **88.24** | 76.9 / 88.6 / 98.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 102.47 | **94.78** | 83.0 / 94.9 / 106.6 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `86`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,025.28` vs AEMO Baseline `A$-15,375.90` (**+17,401.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,412.23` vs AEMO Baseline `A$-16,303.40` (**+17,715.63**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$8,868.14` (`589.4 MWh`) vs AEMO Baseline `A$7,876.13` (`795.6 MWh`) (**+992.01**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.91 | 6.04 | -32.2% |
| QLD1 | 7.03 | 5.74 | -18.3% |
| SA1 | 34.00 | 15.86 | -53.3% |
| TAS1 | 9.33 | 8.28 | -11.3% |
| VIC1 | 9.92 | 7.85 | -20.8% |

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
