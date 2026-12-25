# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T21:05:00+11:00`
- **Published (Sydney):** `2026-12-25T20:57:52.423346+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `26cdc0d04f3e192ab3574f26006468e35bc9ffce24700000e275c286656493f6`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.54 | **71.35** | 65.0 / 71.4 / 77.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.83 | **78.68** | 72.2 / 78.3 / 86.2 | +0.0 MW | +0.0 MW |
| **SA1** | 24.50 | **26.32** | 19.7 / 25.9 / 34.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.60 | **-0.81** | -8.2 / -1.9 / 10.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.25 | **0.92** | -6.4 / 0.2 / 10.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4539` (`v3`: 825 · `v4`: 1516 · `v5`: 2198)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,915.77` vs AEMO Baseline `A$1,598,187.32` (**+307,728.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,745.34` vs AEMO Baseline `A$1,566,003.50` (**+306,741.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,847.84` vs AEMO Baseline `A$53,974.19` (**-6,126.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,934,772.82` (`914.1 MWh`) vs AEMO Baseline `A$1,627,095.87` (`790.3 MWh`) (**+307,676.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.83 | -25.2% |
| QLD1 | 11.14 | 8.31 | -25.4% |
| SA1 | 30.54 | 25.34 | -17.0% |
| TAS1 | 19.40 | 13.75 | -29.1% |
| VIC1 | 24.70 | 17.68 | -28.4% |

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
