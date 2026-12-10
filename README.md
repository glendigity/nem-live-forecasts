# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T20:15:00+11:00`
- **Published (Sydney):** `2026-12-10T20:07:09.646246+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `401a20a59d90af3b25a60af0475a44fdf412c5532ef150d5bbed8a793234c96c`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 169.24 | **178.39** | 161.5 / 177.6 / 198.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 180.37 | **209.61** | 188.1 / 206.1 / 241.8 | +100.0 MW | +0.0 MW |
| **SA1** | 138.00 | **147.96** | 133.7 / 146.9 / 165.4 | +100.0 MW | +0.0 MW |
| **TAS1** | 73.96 | **102.27** | 76.9 / 100.4 / 132.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 82.68 | **121.54** | 91.5 / 120.4 / 153.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `672`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$182,386.84` vs AEMO Baseline `A$157,131.60` (**+25,255.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$177,047.89` vs AEMO Baseline `A$152,515.70` (**+24,532.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,755.72` vs AEMO Baseline `A$6,398.19` (**-642.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$238,146.66` (`905.3 MWh`) vs AEMO Baseline `A$204,798.14` (`829.7 MWh`) (**+33,348.52**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 10.97 | -4.3% |
| QLD1 | 11.46 | 9.58 | -16.4% |
| SA1 | 27.71 | 17.72 | -36.0% |
| TAS1 | 12.30 | 9.71 | -21.0% |
| VIC1 | 13.70 | 10.82 | -21.1% |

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
