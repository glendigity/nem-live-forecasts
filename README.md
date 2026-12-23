# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T23:50:00+11:00`
- **Published (Sydney):** `2026-12-23T23:43:05.619692+11:00` (**`+115s`** before interval start)
- **SHA-256 Digest:** `4a2735fd3d40f634417a5243044838b68c263f79bf5573cdbb2e4c2e019acb59`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.76 | **87.66** | 80.1 / 87.6 / 95.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **98.09** | 89.8 / 97.5 / 108.0 | +0.0 MW | +0.0 MW |
| **SA1** | 32.17 | **30.75** | 24.1 / 30.8 / 37.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.13 | **13.38** | -10.7 / 11.0 / 48.4 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **0.66** | -3.3 / 0.5 / 5.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4023` (`v3`: 825 · `v4`: 1516 · `v5`: 1682)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,837,385.28` vs AEMO Baseline `A$1,542,837.13` (**+294,548.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,807,093.82` vs AEMO Baseline `A$1,512,813.53` (**+294,280.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,978.84` vs AEMO Baseline `A$51,076.63` (**-6,097.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,361.88` (`690.4 MWh`) vs AEMO Baseline `A$1,566,625.22` (`602.9 MWh`) (**+290,736.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.64 | 10.02 | -26.5% |
| QLD1 | 11.72 | 8.73 | -25.5% |
| SA1 | 33.44 | 27.60 | -17.5% |
| TAS1 | 18.61 | 13.83 | -25.7% |
| VIC1 | 26.07 | 18.67 | -28.4% |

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
