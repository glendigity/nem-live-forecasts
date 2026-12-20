# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T23:10:00+11:00`
- **Published (Sydney):** `2026-12-20T23:03:26.534423+11:00` (**`+94s`** before interval start)
- **SHA-256 Digest:** `07c2d126bc34a0d44169e7916818f103887be6528320871e32a446052b7ca391`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 91.37 | **84.98** | 78.2 / 85.3 / 90.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.60 | **76.80** | 71.7 / 76.8 / 81.9 | +0.0 MW | +0.0 MW |
| **SA1** | 79.20 | **80.79** | 66.6 / 80.9 / 94.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.20 | **83.81** | 78.6 / 84.0 / 88.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 84.10 | **81.38** | 74.9 / 81.5 / 87.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3184` (`v3`: 825 · `v4`: 1516 · `v5`: 843)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,357,953.03` vs AEMO Baseline `A$1,103,773.64` (**+254,179.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,334,889.53` vs AEMO Baseline `A$1,080,706.09` (**+254,183.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,190.08` vs AEMO Baseline `A$41,782.78` (**-5,592.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,365,076.91` (`474.6 MWh`) vs AEMO Baseline `A$1,129,268.78` (`593.5 MWh`) (**+235,808.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.02 | 10.73 | -28.6% |
| QLD1 | 12.94 | 9.62 | -25.7% |
| SA1 | 35.50 | 29.85 | -15.9% |
| TAS1 | 15.20 | 11.86 | -22.0% |
| VIC1 | 16.20 | 12.47 | -23.0% |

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
