# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T23:30:00+11:00`
- **Published (Sydney):** `2027-01-02T23:22:05.452941+11:00` (**`+175s`** before interval start)
- **SHA-256 Digest:** `31eff2b7543c04ded59e964bc443aa7fa531e5c620a2295d8b7873755b1ee5c6`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-2330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.65 | **81.68** | 73.4 / 81.6 / 90.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.54 | **75.19** | 67.5 / 75.0 / 83.6 | +0.0 MW | +0.0 MW |
| **SA1** | 81.26 | **83.52** | 73.7 / 83.1 / 95.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 78.31 | **79.36** | 72.3 / 79.2 / 87.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **82.02** | 73.4 / 81.8 / 91.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6701` (`v3`: 825 · `v4`: 1516 · `v5`: 4360)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,641,375.70` vs AEMO Baseline `A$2,149,663.63` (**+491,712.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,591,534.70` vs AEMO Baseline `A$2,103,641.62` (**+487,893.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,877.04` vs AEMO Baseline `A$75,109.22` (**-9,232.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,558.92` (`784.2 MWh`) vs AEMO Baseline `A$2,206,340.74` (`833.0 MWh`) (**+475,218.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.48 | 8.90 | -22.5% |
| QLD1 | 10.50 | 7.83 | -25.4% |
| SA1 | 26.08 | 21.34 | -18.2% |
| TAS1 | 18.91 | 13.23 | -30.1% |
| VIC1 | 21.80 | 15.53 | -28.8% |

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
