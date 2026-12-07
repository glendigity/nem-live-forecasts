# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T07:25:00+11:00`
- **Published (Sydney):** `2026-12-08T07:17:08.097307+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a28da9448ba84b5e42c71594d97d07d6968298095e3990227c74205f311c1175`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0725.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.21 | **57.89** | 42.9 / 58.9 / 70.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 64.88 | **54.49** | 40.0 / 55.7 / 65.9 | +0.0 MW | +100.0 MW |
| **SA1** | 27.12 | **0.70** | -14.1 / 0.7 / 16.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 62.25 | **53.56** | 46.1 / 53.0 / 62.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 63.91 | **51.02** | 36.1 / 51.5 / 64.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `122`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$44,386.16` vs AEMO Baseline `A$20,381.34` (**+24,004.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$43,197.44` vs AEMO Baseline `A$18,754.04` (**+24,443.40**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$20,391.58` (`18.1 MWh`) vs AEMO Baseline `A$4,452.21` (`200.2 MWh`) (**+15,939.37**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.02 | 5.69 | -36.9% |
| QLD1 | 7.00 | 5.53 | -20.9% |
| SA1 | 26.64 | 12.97 | -51.3% |
| TAS1 | 8.96 | 7.72 | -13.8% |
| VIC1 | 9.93 | 7.42 | -25.3% |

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
