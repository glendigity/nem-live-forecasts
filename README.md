# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T07:05:00+11:00`
- **Published (Sydney):** `2026-12-10T06:57:11.130211+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `50e1ba3b1c5dc8e2d172bca8a2b2011983b1cca67d923404d67c1457b7092a50`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.38 | **83.31** | 67.5 / 84.6 / 95.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 99.17 | **84.24** | 65.9 / 84.9 / 100.3 | +0.0 MW | +0.0 MW |
| **SA1** | 60.01 | **41.09** | 12.6 / 39.2 / 74.1 | +100.0 MW | +100.0 MW |
| **TAS1** | 33.22 | **18.32** | 1.3 / 17.8 / 36.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.85 | **18.24** | 5.0 / 17.6 / 32.8 | +0.0 MW | +100.0 MW |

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
