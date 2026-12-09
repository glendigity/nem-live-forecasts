# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T06:50:00+11:00`
- **Published (Sydney):** `2026-12-10T06:42:08.449116+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `4091746e02aaed95252d07151e1b4c22f93d3a43802e6b9668d5c9a5c7bc1d40`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **107.79** | 92.6 / 108.4 / 120.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 114.70 | **108.36** | 92.4 / 108.7 / 122.5 | +100.0 MW | +100.0 MW |
| **SA1** | 55.38 | **58.63** | 47.4 / 58.1 / 70.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 13.95 | **16.41** | 11.2 / 15.5 / 24.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **21.05** | 12.5 / 19.7 / 33.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `510`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$164,976.90` vs AEMO Baseline `A$125,551.50` (**+39,425.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$161,107.71` vs AEMO Baseline `A$122,313.51` (**+38,794.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,770.35` vs AEMO Baseline `A$4,346.87` (**-576.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,401.51` (`538.6 MWh`) vs AEMO Baseline `A$123,571.97` (`648.1 MWh`) (**+24,829.54**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.53 | -7.7% |
| QLD1 | 9.96 | 7.85 | -21.2% |
| SA1 | 17.69 | 12.14 | -31.4% |
| TAS1 | 11.73 | 9.50 | -19.0% |
| VIC1 | 12.25 | 10.33 | -15.7% |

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
