# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T12:35:00+11:00`
- **Published (Sydney):** `2026-12-19T12:27:22.801950+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `5d31bacf6deda325930c9ef00cd9ead15da469e1bdf69222f20c93b6005d3a75`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **103.61** | 92.4 / 103.5 / 115.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.22 | **90.89** | 82.1 / 90.7 / 100.3 | +0.0 MW | +0.0 MW |
| **SA1** | -85.02 | **-78.80** | -92.6 / -79.4 / -63.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -46.83 | **-48.57** | -61.5 / -48.3 / -36.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-45.04** | -55.1 / -44.6 / -36.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2780` (`v3`: 825 · `v4`: 1516 · `v5`: 439)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,252,602.71` vs AEMO Baseline `A$1,030,151.65` (**+222,451.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,232,575.58` vs AEMO Baseline `A$1,009,833.19` (**+222,742.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,086.93` vs AEMO Baseline `A$36,997.37` (**-4,910.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,251,193.48` (`183.5 MWh`) vs AEMO Baseline `A$1,032,274.67` (`182.6 MWh`) (**+218,918.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.09 | 11.27 | -29.9% |
| QLD1 | 13.98 | 10.24 | -26.7% |
| SA1 | 39.32 | 33.12 | -15.7% |
| TAS1 | 15.12 | 12.00 | -20.7% |
| VIC1 | 15.49 | 12.66 | -18.3% |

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
