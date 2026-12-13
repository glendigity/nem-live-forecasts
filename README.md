# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T03:50:00+11:00`
- **Published (Sydney):** `2026-12-14T03:42:09.276297+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `292abd3ba6b111079ab51e02094f23302c9a9e2b9232ed10b13f3243245b5dfd`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.87 | **150.32** | 136.0 / 150.7 / 163.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.08 | **130.11** | 119.2 / 130.2 / 140.5 | +0.0 MW | +0.0 MW |
| **SA1** | 136.65 | **136.67** | 120.5 / 136.5 / 153.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 118.52 | **111.02** | 94.9 / 111.7 / 125.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 133.81 | **125.08** | 109.4 / 125.7 / 138.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1605` (`v3`: 825 · `v4`: 780)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$626,849.01` vs AEMO Baseline `A$494,674.14` (**+132,174.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$614,268.69` vs AEMO Baseline `A$482,461.39` (**+131,807.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,634.06` vs AEMO Baseline `A$19,435.28` (**-1,801.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$584,512.08` (`137.2 MWh`) vs AEMO Baseline `A$455,852.55` (`145.8 MWh`) (**+128,659.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.04 | 11.23 | -20.0% |
| QLD1 | 14.48 | 10.80 | -25.4% |
| SA1 | 27.93 | 19.48 | -30.3% |
| TAS1 | 14.07 | 12.10 | -14.0% |
| VIC1 | 17.57 | 13.78 | -21.6% |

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
