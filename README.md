# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T03:55:00+11:00`
- **Published (Sydney):** `2026-12-14T03:47:35.519902+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `75fcb295f65702418dc6e2bc5cd73e9e0934e6ff1edd559e9bc49c1008ed773e`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.87 | **150.48** | 136.1 / 151.1 / 163.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **130.63** | 119.7 / 130.8 / 140.9 | +0.0 MW | +0.0 MW |
| **SA1** | 135.72 | **134.63** | 114.2 / 134.4 / 155.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 118.41 | **109.05** | 88.8 / 109.6 / 127.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 132.86 | **121.71** | 101.6 / 122.4 / 139.5 | +0.0 MW | +100.0 MW |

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
