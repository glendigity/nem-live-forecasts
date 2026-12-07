# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T03:00:00+11:00`
- **Published (Sydney):** `2026-12-08T02:52:10.889878+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `de9d1b3d2d5aaad5acf7e99f4b53f9717bfb0b015f8b457fa7f95752a921ea15`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.27 | **83.86** | 78.8 / 84.0 / 88.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 77.38 | **81.11** | 76.3 / 81.1 / 86.2 | -100.0 MW | -100.0 MW |
| **SA1** | 71.61 | **75.05** | 69.0 / 75.1 / 80.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.25 | **73.99** | 71.5 / 74.0 / 76.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.53 | **81.73** | 76.8 / 81.6 / 87.0 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `68`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$5,623.03` vs AEMO Baseline `A$-8,775.13` (**+14,398.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$5,051.64` vs AEMO Baseline `A$-9,574.27` (**+14,625.91**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$10,109.77` (`566.8 MWh`) vs AEMO Baseline `A$7,490.54` (`721.2 MWh`) (**+2,619.23**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.63 | 5.77 | -33.1% |
| QLD1 | 6.60 | 5.49 | -16.9% |
| SA1 | 39.83 | 18.07 | -54.6% |
| TAS1 | 9.31 | 8.77 | -5.8% |
| VIC1 | 9.24 | 7.85 | -15.1% |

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
