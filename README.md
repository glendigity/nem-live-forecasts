# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T04:30:00+11:00`
- **Published (Sydney):** `2026-12-29T04:22:40.406478+11:00` (**`+140s`** before interval start)
- **SHA-256 Digest:** `e2febd13464bd2a88e2971ac0a637c9ba1e11aa853c845ef7f7d5408ed629b0b`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 112.29 | **106.16** | 98.2 / 106.4 / 113.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **106.38** | 98.8 / 106.0 / 114.8 | +0.0 MW | +0.0 MW |
| **SA1** | 46.78 | **46.53** | 38.7 / 46.5 / 54.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 11.08 | **14.98** | 6.5 / 13.2 / 29.2 | -100.0 MW | -100.0 MW |
| **VIC1** | 10.50 | **7.98** | 3.0 / 8.0 / 12.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5434` (`v3`: 825 · `v4`: 1516 · `v5`: 3093)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,778.54` vs AEMO Baseline `A$1,814,285.95` (**+376,492.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,935.12` vs AEMO Baseline `A$1,776,898.97` (**+374,036.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,127.46` vs AEMO Baseline `A$59,438.70` (**-7,311.24**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,169,193.84` (`20.3 MWh`) vs AEMO Baseline `A$1,807,910.74` (`64.9 MWh`) (**+361,283.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.29 | 9.33 | -24.1% |
| QLD1 | 10.50 | 7.93 | -24.5% |
| SA1 | 27.91 | 22.51 | -19.3% |
| TAS1 | 18.56 | 12.94 | -30.3% |
| VIC1 | 22.15 | 15.96 | -27.9% |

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
