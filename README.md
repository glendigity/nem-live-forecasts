# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T06:50:00+11:00`
- **Published (Sydney):** `2026-12-09T06:42:08.086881+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `ae82ca66c8727823e96da8222a61c4f67022a2c10a847532966161813259fe96`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.64 | **77.42** | 66.1 / 77.8 / 87.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 81.39 | **76.71** | 65.7 / 77.0 / 86.7 | +100.0 MW | +100.0 MW |
| **SA1** | 76.03 | **70.04** | 55.7 / 70.3 / 82.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.18 | **72.79** | 65.5 / 73.3 / 77.9 | +100.0 MW | +0.0 MW |
| **VIC1** | 76.37 | **69.80** | 58.3 / 69.9 / 80.4 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `224`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$63,562.33` vs AEMO Baseline `A$44,089.37` (**+19,472.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$61,692.03` vs AEMO Baseline `A$42,529.12` (**+19,162.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,037.92` vs AEMO Baseline `A$2,326.36` (**-288.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$54,779.84` (`398.0 MWh`) vs AEMO Baseline `A$44,692.51` (`513.0 MWh`) (**+10,087.33**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.98 | 8.20 | -8.7% |
| QLD1 | 7.34 | 6.46 | -12.0% |
| SA1 | 8.48 | 5.71 | -32.7% |
| TAS1 | 17.73 | 11.62 | -34.5% |
| VIC1 | 16.86 | 11.27 | -33.1% |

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
