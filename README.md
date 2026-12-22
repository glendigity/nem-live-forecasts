# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T04:10:00+11:00`
- **Published (Sydney):** `2026-12-23T04:02:11.010983+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ca26f6ab9c0a8d20fd0cba1a11d4b48cc6f7077cf720c42fac6bf2fe2e865c94`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 86.87 | **85.44** | 78.9 / 85.2 / 93.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 80.79 | **84.95** | 78.5 / 84.4 / 93.2 | +0.0 MW | +0.0 MW |
| **SA1** | 67.60 | **64.93** | 54.5 / 65.5 / 73.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 79.18 | **76.95** | 70.5 / 77.2 / 82.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 75.66 | **74.50** | 66.2 / 74.4 / 82.9 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3797` (`v3`: 825 · `v4`: 1516 · `v5`: 1456)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,012.10` vs AEMO Baseline `A$1,539,179.60` (**+294,832.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,176.81` vs AEMO Baseline `A$1,510,455.86` (**+294,720.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,741.40` vs AEMO Baseline `A$49,799.13` (**-6,057.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,809,659.96` (`28.1 MWh`) vs AEMO Baseline `A$1,527,435.19` (`103.1 MWh`) (**+282,224.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.89 | 10.08 | -27.4% |
| QLD1 | 11.91 | 8.85 | -25.7% |
| SA1 | 35.09 | 28.90 | -17.7% |
| TAS1 | 17.83 | 13.97 | -21.7% |
| VIC1 | 27.28 | 19.42 | -28.8% |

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
