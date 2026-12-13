# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T17:30:00+11:00`
- **Published (Sydney):** `2026-12-13T17:22:09.005367+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `b0b503d2a8c831b83a7f069ad34843f158818f23c4843cb498d5829b806e783a`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 155.55 | **153.17** | 137.8 / 153.7 / 167.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 125.80 | **129.70** | 117.8 / 129.4 / 142.8 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **114.64** | 85.6 / 111.4 / 155.0 | -100.0 MW | -100.0 MW |
| **TAS1** | 50.19 | **61.46** | 47.2 / 59.5 / 82.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.01 | **23.71** | 2.8 / 20.6 / 53.6 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1481` (`v3`: 825 · `v4`: 656)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$539,134.80` vs AEMO Baseline `A$432,687.74` (**+106,447.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$527,468.96` vs AEMO Baseline `A$421,623.20` (**+105,845.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,778.01` vs AEMO Baseline `A$18,459.61` (**-1,681.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$568,643.67` (`715.4 MWh`) vs AEMO Baseline `A$450,033.92` (`548.7 MWh`) (**+118,609.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 11.29 | -17.7% |
| QLD1 | 14.57 | 10.95 | -24.8% |
| SA1 | 28.79 | 20.13 | -30.1% |
| TAS1 | 14.13 | 12.22 | -13.6% |
| VIC1 | 17.67 | 14.02 | -20.7% |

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
