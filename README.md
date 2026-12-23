# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T18:40:00+11:00`
- **Published (Sydney):** `2026-12-23T18:32:14.101206+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `a3ce5cfe47e603a14376b26178e48420414bac6c3c5b771fa5fec6cc94c5d51d`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 49.52 | **79.07** | 60.3 / 78.5 / 99.1 | +0.0 MW | -100.0 MW |
| **QLD1** | 93.09 | **92.43** | 79.7 / 92.4 / 104.9 | +0.0 MW | +0.0 MW |
| **SA1** | -21.01 | **-17.81** | -25.3 / -18.0 / -9.7 | -100.0 MW | -100.0 MW |
| **TAS1** | 73.14 | **17.70** | -20.3 / 16.2 / 62.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-7.53** | -17.0 / -6.8 / -0.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3964` (`v3`: 825 · `v4`: 1516 · `v5`: 1623)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,831,752.61` vs AEMO Baseline `A$1,537,299.21` (**+294,453.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,577.81` vs AEMO Baseline `A$1,507,383.94` (**+294,193.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,806.08` vs AEMO Baseline `A$50,899.35` (**-6,093.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,859,483.20` (`733.3 MWh`) vs AEMO Baseline `A$1,569,111.05` (`687.0 MWh`) (**+290,372.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.12 | -26.6% |
| QLD1 | 11.81 | 8.78 | -25.6% |
| SA1 | 33.89 | 27.94 | -17.6% |
| TAS1 | 18.05 | 13.85 | -23.3% |
| VIC1 | 26.44 | 18.93 | -28.4% |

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
