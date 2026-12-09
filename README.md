# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T05:50:00+11:00`
- **Published (Sydney):** `2026-12-10T05:42:09.813497+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `185d9d5dae0ba06f93c6e63a2a129e17d5a710c60f7167921033f86a5b2ba809`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0550.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **138.41** | 123.1 / 138.7 / 153.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 124.81 | **128.64** | 116.4 / 128.7 / 140.8 | +0.0 MW | +100.0 MW |
| **SA1** | 59.44 | **67.33** | 57.1 / 65.3 / 84.1 | +100.0 MW | +100.0 MW |
| **TAS1** | 6.54 | **9.28** | 4.8 / 8.2 / 17.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 7.06 | **14.17** | 7.6 / 12.6 / 25.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `498`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$144,428.47` vs AEMO Baseline `A$110,804.93` (**+33,623.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$140,792.61` vs AEMO Baseline `A$107,725.27` (**+33,067.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,739.62` vs AEMO Baseline `A$4,302.09` (**-562.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$151,035.97` (`791.7 MWh`) vs AEMO Baseline `A$126,151.35` (`819.9 MWh`) (**+24,884.62**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.36 | 9.57 | -7.6% |
| QLD1 | 10.06 | 7.93 | -21.1% |
| SA1 | 18.03 | 12.31 | -31.7% |
| TAS1 | 11.91 | 9.63 | -19.1% |
| VIC1 | 12.47 | 10.39 | -16.7% |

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
