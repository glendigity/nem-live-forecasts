# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T01:30:00+11:00`
- **Published (Sydney):** `2026-12-08T01:22:09.965388+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `f1c2ab36224874b1614e6dd869e08f8688ff636bd8a4b680409eacffc4bd2cb6`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.50 | **102.47** | 94.4 / 102.6 / 110.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **98.12** | 91.8 / 98.0 / 104.8 | +0.0 MW | -100.0 MW |
| **SA1** | 101.02 | **99.91** | 91.1 / 100.1 / 108.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 92.82 | **93.79** | 89.8 / 93.7 / 98.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 100.78 | **102.42** | 95.9 / 102.3 / 109.5 | -0.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `50`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$11,401.99` vs AEMO Baseline `A$2,120.43` (**+9,281.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$10,895.58` vs AEMO Baseline `A$1,437.96` (**+9,457.62**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$11,999.14` (`506.4 MWh`) vs AEMO Baseline `A$11,683.90` (`606.0 MWh`) (**+315.24**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.02 | 6.22 | -31.0% |
| QLD1 | 7.35 | 6.03 | -17.9% |
| SA1 | 51.05 | 22.55 | -55.8% |
| TAS1 | 10.90 | 10.57 | -3.1% |
| VIC1 | 10.54 | 9.06 | -14.0% |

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
