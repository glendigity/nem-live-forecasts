# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T02:00:00+11:00`
- **Published (Sydney):** `2026-12-08T01:52:09.024444+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `aaa3a4bd6cc7407d9b39f81b528b3a9c96266ff97ae77eb0d9384d7f5d74f312`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.38 | **95.74** | 87.3 / 96.1 / 103.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **93.85** | 86.0 / 94.2 / 101.0 | +0.0 MW | +0.0 MW |
| **SA1** | 99.87 | **94.24** | 84.5 / 94.6 / 102.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.08 | **89.12** | 81.0 / 89.4 / 96.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.36 | **96.39** | 87.8 / 96.7 / 104.2 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `56`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$9,780.79` vs AEMO Baseline `A$-5,067.28` (**+14,848.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$9,257.71` vs AEMO Baseline `A$-5,824.75` (**+15,082.46**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$10,008.03` (`506.4 MWh`) vs AEMO Baseline `A$8,847.57` (`659.8 MWh`) (**+1,160.46**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.64 | 5.97 | -30.9% |
| QLD1 | 7.05 | 5.73 | -18.6% |
| SA1 | 45.99 | 20.52 | -55.4% |
| TAS1 | 10.17 | 9.80 | -3.6% |
| VIC1 | 9.89 | 8.47 | -14.3% |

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
