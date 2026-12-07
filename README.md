# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T03:15:00+11:00`
- **Published (Sydney):** `2026-12-08T03:07:07.955656+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `ec1f7cbafc329bc865a166ec914377f074b36d868b668d2bf64f9ed40065d551`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.49 | **91.17** | 82.3 / 91.0 / 100.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **87.03** | 78.4 / 86.8 / 96.4 | +0.0 MW | +0.0 MW |
| **SA1** | 91.13 | **82.90** | 73.3 / 82.9 / 92.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 93.59 | **82.91** | 74.2 / 82.4 / 93.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 100.36 | **89.21** | 80.0 / 88.8 / 99.7 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `74`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,755.40` vs AEMO Baseline `A$-15,851.32` (**+18,606.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150.19` vs AEMO Baseline `A$-16,733.79` (**+18,883.99**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$8,973.33` (`582.1 MWh`) vs AEMO Baseline `A$5,685.75` (`775.0 MWh`) (**+3,287.58**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.38 | 5.71 | -31.9% |
| QLD1 | 6.75 | 5.47 | -18.9% |
| SA1 | 37.38 | 17.08 | -54.3% |
| TAS1 | 8.65 | 8.18 | -5.5% |
| VIC1 | 9.09 | 7.64 | -15.9% |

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
