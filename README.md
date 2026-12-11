# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T17:45:00+11:00`
- **Published (Sydney):** `2026-12-11T17:37:08.742439+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `6e3e9f23816b67610b13c758d9a874f9ff6dc451d2432763044568a275bd8487`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1745.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 160.00 | **164.72** | 141.4 / 164.4 / 188.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 157.62 | **171.96** | 151.1 / 170.4 / 197.3 | +0.0 MW | +0.0 MW |
| **SA1** | 106.44 | **202.48** | 87.1 / 185.9 / 359.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.12 | **17.36** | -7.9 / 14.8 / 52.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 72.64 | **21.81** | -3.5 / 19.0 / 57.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `105`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$37,035.73` vs AEMO Baseline `A$25,576.89` (**+11,458.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$35,874.44` vs AEMO Baseline `A$24,269.63` (**+11,604.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,034.86` vs AEMO Baseline `A$2,051.10` (**-16.24**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$38,625.99` (`742.5 MWh`) vs AEMO Baseline `A$23,122.92` (`703.4 MWh`) (**+15,503.08**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.18 | 10.13 | -16.8% |
| QLD1 | 16.47 | 11.64 | -29.4% |
| SA1 | 21.23 | 17.46 | -17.8% |
| TAS1 | 20.51 | 13.64 | -33.5% |
| VIC1 | 46.03 | 28.82 | -37.4% |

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
