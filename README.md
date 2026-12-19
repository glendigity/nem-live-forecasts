# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T14:15:00+11:00`
- **Published (Sydney):** `2026-12-19T14:07:27.292222+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `0efb565d7edbdda8e0e6bb8d745d398c4da1a1dc70f6621c64c4f7831d4160a2`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1415.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.09 | **83.13** | 71.4 / 82.5 / 97.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.58 | **72.04** | 62.6 / 71.5 / 83.1 | +0.0 MW | +0.0 MW |
| **SA1** | -85.02 | **-76.11** | -98.6 / -75.8 / -54.2 | -100.0 MW | -100.0 MW |
| **TAS1** | -26.92 | **-33.08** | -47.1 / -32.2 / -22.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -25.13 | **-31.01** | -42.7 / -30.0 / -22.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2802` (`v3`: 825 · `v4`: 1516 · `v5`: 461)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,265,109.79` vs AEMO Baseline `A$1,042,067.06` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,244,907.67` vs AEMO Baseline `A$1,021,565.27` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,280.77` vs AEMO Baseline `A$37,190.50` (**-4,909.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,267,155.74` (`344.8 MWh`) vs AEMO Baseline `A$1,048,485.39` (`351.6 MWh`) (**+218,670.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.01 | 11.24 | -29.8% |
| QLD1 | 13.90 | 10.20 | -26.7% |
| SA1 | 39.11 | 32.96 | -15.7% |
| TAS1 | 15.07 | 11.96 | -20.6% |
| VIC1 | 15.43 | 12.63 | -18.2% |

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
