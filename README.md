# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T07:40:00+11:00`
- **Published (Sydney):** `2026-12-08T07:32:10.667645+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4818930f8d0508f0f0f952765fe8d14660276c2449a228ef5a5782aa62e1c122`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0740.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 58.11 | **58.19** | 40.7 / 57.8 / 77.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 52.02 | **47.35** | 35.1 / 48.1 / 57.4 | +0.0 MW | +0.0 MW |
| **SA1** | 23.50 | **-33.43** | -57.5 / -38.2 / 4.5 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **69.98** | 59.6 / 70.6 / 78.5 | +100.0 MW | +100.0 MW |
| **VIC1** | 75.33 | **69.88** | 50.3 / 71.3 / 85.0 | +0.0 MW | +100.0 MW |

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
