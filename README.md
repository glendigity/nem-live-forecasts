# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T18:40:00+11:00`
- **Published (Sydney):** `2026-12-25T18:32:45.155763+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `d3083a30719c9268ba0728efbb7450277d36fecc3d3aefdda1aa02e97e3777dc`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **55.75** | 48.1 / 55.6 / 63.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 53.34 | **57.44** | 50.9 / 57.0 / 65.5 | +0.0 MW | -100.0 MW |
| **SA1** | -15.42 | **-11.58** | -18.0 / -12.1 / -3.5 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-30.26** | -51.3 / -30.0 / -9.6 | +0.0 MW | -100.0 MW |
| **VIC1** | -19.99 | **-30.18** | -41.1 / -29.5 / -21.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4519` (`v3`: 825 · `v4`: 1516 · `v5`: 2178)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,318.65` vs AEMO Baseline `A$1,595,798.74` (**+309,519.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,264.89` vs AEMO Baseline `A$1,563,789.92` (**+308,474.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,769.73` vs AEMO Baseline `A$53,896.16` (**-6,126.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,929,355.37` (`823.3 MWh`) vs AEMO Baseline `A$1,621,747.08` (`645.6 MWh`) (**+307,608.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.85 | -25.1% |
| QLD1 | 11.15 | 8.33 | -25.3% |
| SA1 | 30.66 | 25.44 | -17.0% |
| TAS1 | 19.43 | 13.76 | -29.2% |
| VIC1 | 24.76 | 17.72 | -28.4% |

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
