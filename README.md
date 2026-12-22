# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T05:30:00+11:00`
- **Published (Sydney):** `2026-12-23T05:22:09.691422+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `559b3995eae4b29a17f6ebc1885462e352789bbc9d8f16d2c46530acd60729d4`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 95.72 | **93.22** | 86.5 / 93.1 / 100.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **95.85** | 89.2 / 95.5 / 103.5 | +0.0 MW | +0.0 MW |
| **SA1** | 72.42 | **70.63** | 61.5 / 71.1 / 78.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.71 | **84.62** | 78.0 / 84.6 / 91.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.72 | **78.17** | 69.4 / 78.2 / 86.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3808` (`v3`: 825 · `v4`: 1516 · `v5`: 1467)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,672.13` vs AEMO Baseline `A$1,540,305.96` (**+294,366.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,829.75` vs AEMO Baseline `A$1,511,551.40` (**+294,278.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,943.92` vs AEMO Baseline `A$50,016.31` (**-6,072.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,813,552.45` (`20.4 MWh`) vs AEMO Baseline `A$1,530,687.20` (`86.4 MWh`) (**+282,865.25**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.85 | 10.05 | -27.4% |
| QLD1 | 11.89 | 8.82 | -25.8% |
| SA1 | 35.01 | 28.84 | -17.6% |
| TAS1 | 17.78 | 13.94 | -21.6% |
| VIC1 | 27.21 | 19.37 | -28.8% |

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
