# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T06:05:00+11:00`
- **Published (Sydney):** `2026-12-08T05:57:12.007821+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `c137c8fdba67b0463757efd3a458cccc511cdd565f89e47773d5ede153c755f6`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.82 | **107.24** | 99.6 / 107.5 / 114.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **111.15** | 102.2 / 110.9 / 121.0 | +100.0 MW | +100.0 MW |
| **SA1** | 87.03 | **90.73** | 80.7 / 90.4 / 101.5 | +100.0 MW | +100.0 MW |
| **TAS1** | 87.70 | **89.16** | 84.9 / 88.6 / 95.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 95.52 | **97.75** | 89.2 / 97.6 / 107.0 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `104`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$9,845.93` vs AEMO Baseline `A$-11,679.04` (**+21,524.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$9,088.07` vs AEMO Baseline `A$-12,904.22` (**+21,992.30**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$3,935.92` (`448.1 MWh`) vs AEMO Baseline `A$-464.76` (`628.7 MWh`) (**+4,400.68**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.12 | 5.77 | -29.0% |
| QLD1 | 6.62 | 5.49 | -17.2% |
| SA1 | 30.12 | 14.39 | -52.2% |
| TAS1 | 9.23 | 8.10 | -12.2% |
| VIC1 | 9.95 | 7.74 | -22.2% |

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
