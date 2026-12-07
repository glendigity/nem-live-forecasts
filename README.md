# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T04:00:00+11:00`
- **Published (Sydney):** `2026-12-08T03:52:10.981876+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `53d8ca45f6157c4737d5d4b04db457f43786bbd758e1bb709fa08023a9cc6f08`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.41 | **94.30** | 85.5 / 94.5 / 102.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **92.51** | 84.5 / 92.8 / 99.9 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **90.38** | 78.7 / 90.3 / 102.4 | +0.0 MW | -0.0 MW |
| **TAS1** | 100.55 | **89.92** | 80.4 / 89.5 / 100.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 108.49 | **96.79** | 86.9 / 96.4 / 108.2 | -0.0 MW | +97.7 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `80`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,755.40` vs AEMO Baseline `A$-15,851.32` (**+18,606.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150.19` vs AEMO Baseline `A$-16,733.79` (**+18,883.99**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$9,200.34` (`589.4 MWh`) vs AEMO Baseline `A$6,008.23` (`790.4 MWh`) (**+3,192.12**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.84 | 5.95 | -32.8% |
| QLD1 | 6.89 | 5.64 | -18.1% |
| SA1 | 35.44 | 16.47 | -53.5% |
| TAS1 | 9.10 | 8.35 | -8.2% |
| VIC1 | 9.52 | 7.84 | -17.7% |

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
