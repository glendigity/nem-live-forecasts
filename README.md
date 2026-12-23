# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T11:10:00+11:00`
- **Published (Sydney):** `2026-12-23T11:02:25.603886+11:00` (**`+155s`** before interval start)
- **SHA-256 Digest:** `ca198b689a651c00fe57ccca15c409d9e037887ceaaaf0cb878758f088343d32`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **71.42** | 59.0 / 70.7 / 86.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 59.52 | **59.99** | 50.0 / 59.6 / 71.0 | +0.0 MW | +0.0 MW |
| **SA1** | -17.52 | **-12.99** | -23.4 / -14.0 / 0.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.15 | **11.01** | -6.5 / 11.0 / 27.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 20.68 | **0.67** | -14.2 / 0.4 / 16.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3873` (`v3`: 825 · `v4`: 1516 · `v5`: 1532)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,823,137.74` vs AEMO Baseline `A$1,542,784.97` (**+280,352.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,793,640.92` vs AEMO Baseline `A$1,513,671.43` (**+279,969.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,349.49` vs AEMO Baseline `A$50,424.33` (**-6,074.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,841,658.67` (`442.7 MWh`) vs AEMO Baseline `A$1,555,007.80` (`165.2 MWh`) (**+286,650.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 10.01 | -27.2% |
| QLD1 | 11.81 | 8.77 | -25.7% |
| SA1 | 34.52 | 28.46 | -17.6% |
| TAS1 | 17.82 | 13.92 | -21.9% |
| VIC1 | 26.90 | 19.18 | -28.7% |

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
