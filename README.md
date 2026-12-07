# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T01:10:00+11:00`
- **Published (Sydney):** `2026-12-08T01:02:08.487894+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `8c023ad114be3c719c2388b2959273bc5e6cc4cfe2bed069766e0179ee871bfa`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 110.62 | **103.23** | 94.1 / 103.4 / 112.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.29 | **99.09** | 91.8 / 98.9 / 107.1 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **97.99** | 88.5 / 98.2 / 106.8 | -100.0 MW | -100.0 MW |
| **TAS1** | 98.27 | **95.79** | 89.4 / 95.7 / 102.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 106.69 | **104.17** | 96.4 / 104.0 / 112.6 | -0.0 MW | +0.0 MW |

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
