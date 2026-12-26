# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T12:30:00+11:00`
- **Published (Sydney):** `2026-12-26T12:23:34.049580+11:00` (**`+86s`** before interval start)
- **SHA-256 Digest:** `f1ed742681832e1fa01521f0b790300a6dda827c2a8d7a2b8fc155e622e299e3`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.65 | **-6.95** | -10.7 / -7.1 / -2.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.55 | **-7.50** | -10.8 / -7.5 / -4.3 | +0.0 MW | +0.0 MW |
| **SA1** | -20.10 | **-17.16** | -25.3 / -17.6 / -7.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 40.08 | **-18.19** | -44.5 / -19.2 / 14.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-16.93** | -22.9 / -16.8 / -11.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4711` (`v3`: 825 · `v4`: 1516 · `v5`: 2370)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,374.52` vs AEMO Baseline `A$1,612,054.45` (**+321,320.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,432.20` vs AEMO Baseline `A$1,579,320.62` (**+320,111.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,403.39` vs AEMO Baseline `A$54,535.87` (**-6,132.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,835.59` (`494.9 MWh`) vs AEMO Baseline `A$1,633,856.49` (`427.8 MWh`) (**+313,979.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.89 | 9.64 | -25.2% |
| QLD1 | 10.90 | 8.13 | -25.4% |
| SA1 | 29.57 | 24.55 | -17.0% |
| TAS1 | 19.43 | 13.58 | -30.1% |
| VIC1 | 23.89 | 17.14 | -28.3% |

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
