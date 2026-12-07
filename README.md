# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T00:40:00+11:00`
- **Published (Sydney):** `2026-12-08T00:32:09.716996+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `e79802b2eff3ba248166bddbbe11770d63617ec4bebf1eac60e2299d7458187f`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.49 | **111.91** | 102.4 / 112.6 / 119.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **111.64** | 102.0 / 111.8 / 120.9 | +0.0 MW | +0.0 MW |
| **SA1** | 100.49 | **105.19** | 94.7 / 104.5 / 117.7 | +0.0 MW | -100.0 MW |
| **TAS1** | 98.89 | **101.68** | 93.3 / 101.5 / 110.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 107.38 | **110.50** | 100.0 / 110.6 / 120.8 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `44`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$9,306.91` vs AEMO Baseline `A$-1,359.54` (**+10,666.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$8,824.36` vs AEMO Baseline `A$-1,993.48` (**+10,817.84**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$8,245.62` (`498.9 MWh`) vs AEMO Baseline `A$6,005.12` (`590.6 MWh`) (**+2,240.50**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.05 | 6.12 | -32.5% |
| QLD1 | 7.72 | 5.91 | -23.4% |
| SA1 | 56.24 | 24.70 | -56.1% |
| TAS1 | 11.26 | 11.21 | -0.4% |
| VIC1 | 10.74 | 9.38 | -12.7% |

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
