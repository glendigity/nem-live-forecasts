# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T17:10:00+11:00`
- **Published (Sydney):** `2026-12-30T17:02:24.583976+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `58520605501846395bb0235a44a952e351aaf8dfc1ac1b54df88b326cc165fc7`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 77.06 | **96.49** | 78.3 / 94.9 / 119.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 99.00 | **144.47** | 107.7 / 140.2 / 193.9 | +0.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-15.57** | -22.5 / -16.5 / -5.6 | +0.0 MW | -100.0 MW |
| **TAS1** | 49.44 | **35.39** | 9.5 / 38.5 / 51.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-7.27** | -14.1 / -7.4 / -0.2 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5849` (`v3`: 825 · `v4`: 1516 · `v5`: 3508)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,317,153.11` vs AEMO Baseline `A$1,936,903.55` (**+380,249.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,273,608.97` vs AEMO Baseline `A$1,896,186.96` (**+377,422.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,196.62` vs AEMO Baseline `A$66,783.61` (**-8,586.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,353,625.66` (`750.5 MWh`) vs AEMO Baseline `A$1,963,424.35` (`622.1 MWh`) (**+390,201.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.29 | -22.8% |
| QLD1 | 10.84 | 8.08 | -25.5% |
| SA1 | 27.21 | 22.00 | -19.1% |
| TAS1 | 20.00 | 13.66 | -31.7% |
| VIC1 | 23.49 | 16.86 | -28.2% |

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
