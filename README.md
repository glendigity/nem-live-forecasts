# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T02:20:00+11:00`
- **Published (Sydney):** `2026-12-08T02:12:10.354169+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `d69c4c05bc495705f3f23145270832dfd2ddbc3d6e8430694c738672f0bfdf87`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.44 | **86.23** | 80.5 / 86.6 / 91.0 | -100.0 MW | -100.0 MW |
| **QLD1** | 84.25 | **85.48** | 80.3 / 85.7 / 90.2 | -100.0 MW | -100.0 MW |
| **SA1** | 85.99 | **82.56** | 74.2 / 83.0 / 89.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 77.82 | **77.58** | 74.4 / 77.7 / 80.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 84.76 | **84.00** | 78.8 / 84.2 / 88.5 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `62`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$9,735.16` vs AEMO Baseline `A$-5,843.03` (**+15,578.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$9,211.59` vs AEMO Baseline `A$-6,608.83` (**+15,820.42**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$9,952.89` (`506.9 MWh`) vs AEMO Baseline `A$8,612.61` (`667.5 MWh`) (**+1,340.27**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.50 | 5.79 | -31.9% |
| QLD1 | 6.69 | 5.53 | -17.3% |
| SA1 | 42.60 | 19.11 | -55.1% |
| TAS1 | 9.59 | 9.24 | -3.7% |
| VIC1 | 9.35 | 8.03 | -14.1% |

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
