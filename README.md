# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T03:40:00+11:00`
- **Published (Sydney):** `2026-12-14T03:32:09.877661+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `31243629725a6e8fbb144c49363e5bda9c747b9257c066778acca4b3e52b05b8`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.87 | **153.23** | 137.2 / 153.4 / 168.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **133.22** | 120.7 / 133.2 / 145.5 | +0.0 MW | +0.0 MW |
| **SA1** | 136.20 | **138.87** | 123.2 / 138.6 / 155.2 | +100.0 MW | +0.0 MW |
| **TAS1** | 119.20 | **114.03** | 98.2 / 114.7 / 128.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 133.75 | **127.89** | 112.3 / 128.5 / 141.6 | +100.0 MW | +0.0 MW |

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
