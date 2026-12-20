# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T11:00:00+11:00`
- **Published (Sydney):** `2026-12-21T10:52:55.771291+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `d3257a5d624aa8508c5489bb9badd99403d5463b0353b6f5704f2bcfa5a5f7f0`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **52.84** | 42.9 / 53.1 / 61.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.00 | **5.67** | -2.7 / 3.8 / 19.8 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-4.75** | -11.6 / -4.9 / 2.5 | -100.0 MW | +0.0 MW |
| **TAS1** | -5.81 | **16.34** | 1.1 / 13.6 / 39.7 | +0.0 MW | -100.0 MW |
| **VIC1** | -16.43 | **12.28** | -2.4 / 11.0 / 30.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3318` (`v3`: 825 · `v4`: 1516 · `v5`: 977)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,825.38` vs AEMO Baseline `A$1,132,353.05` (**+253,472.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,108.96` vs AEMO Baseline `A$1,108,810.69` (**+253,298.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,079.39` vs AEMO Baseline `A$42,889.67` (**-5,810.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,265.32` (`217.9 MWh`) vs AEMO Baseline `A$1,150,329.94` (`145.3 MWh`) (**+247,935.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.75 | 10.56 | -28.4% |
| QLD1 | 12.66 | 9.41 | -25.7% |
| SA1 | 34.43 | 28.95 | -15.9% |
| TAS1 | 14.85 | 11.58 | -22.0% |
| VIC1 | 15.75 | 12.13 | -23.0% |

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
