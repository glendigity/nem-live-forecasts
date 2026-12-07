# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T05:35:00+11:00`
- **Published (Sydney):** `2026-12-08T05:27:11.952338+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `33b4359217860a83ddb09bb9f61283437c90ee73330d0121d07fa551b42cc07a`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.49 | **105.70** | 97.5 / 106.1 / 112.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **105.45** | 99.2 / 105.5 / 111.6 | +0.0 MW | +100.0 MW |
| **SA1** | 91.79 | **90.89** | 84.5 / 91.0 / 96.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 96.99 | **93.98** | 87.6 / 94.4 / 99.3 | +100.0 MW | +100.0 MW |
| **VIC1** | 104.98 | **101.33** | 94.4 / 101.6 / 107.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `98`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$-166.38` vs AEMO Baseline `A$-26,090.84` (**+25,924.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$-805.90` vs AEMO Baseline `A$-27,149.36` (**+26,343.46**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$6,292.13` (`575.8 MWh`) vs AEMO Baseline `A$2,466.66` (`833.9 MWh`) (**+3,825.47**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.13 | 5.75 | -29.3% |
| QLD1 | 6.71 | 5.49 | -18.2% |
| SA1 | 31.51 | 14.92 | -52.7% |
| TAS1 | 9.26 | 8.12 | -12.3% |
| VIC1 | 10.06 | 7.83 | -22.1% |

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
