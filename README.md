# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T05:55:00+11:00`
- **Published (Sydney):** `2026-12-10T05:47:11.462918+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `a011e76bcd1800bc061b369e8c0b469ad551232f9053b984e308e365e5e9b495`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **130.97** | 117.8 / 131.0 / 144.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 116.49 | **124.78** | 113.8 / 124.4 / 136.6 | +0.0 MW | +100.0 MW |
| **SA1** | 60.01 | **63.67** | 56.3 / 62.6 / 74.4 | +100.0 MW | +100.0 MW |
| **TAS1** | 16.08 | **15.84** | 11.2 / 15.6 / 21.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 17.24 | **19.07** | 13.6 / 18.6 / 26.0 | +0.0 MW | +0.0 MW |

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
