# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T04:10:00+11:00`
- **Published (Sydney):** `2026-12-08T04:02:08.174204+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `d01326937d6ec485efb9dee52b70fb254d41259b531098a28ab5c07428956001`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.24 | **91.07** | 84.0 / 90.9 / 98.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 81.42 | **89.07** | 82.1 / 89.0 / 96.4 | +0.0 MW | -100.0 MW |
| **SA1** | 75.35 | **85.28** | 74.6 / 84.8 / 97.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 79.22 | **84.12** | 77.4 / 83.1 / 94.0 | +0.0 MW | -35.3 MW |
| **VIC1** | 85.21 | **92.14** | 83.2 / 91.4 / 103.3 | -0.0 MW | -32.6 MW |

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
