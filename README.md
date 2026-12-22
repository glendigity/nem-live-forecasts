# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T17:05:00+11:00`
- **Published (Sydney):** `2026-12-22T16:57:55.574737+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `b19018e7ab27131bee30110aa94865ee588a0f9544da3f3e3e55017a0c40c588`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.65 | **89.68** | 73.3 / 87.6 / 113.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 62.53 | **77.84** | 65.1 / 75.1 / 99.7 | +0.0 MW | -100.0 MW |
| **SA1** | 80.05 | **80.61** | 38.3 / 76.7 / 137.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.18 | **222.04** | 59.5 / 179.0 / 514.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 365.18 | **376.56** | 288.8 / 371.5 / 481.9 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3663` (`v3`: 825 · `v4`: 1516 · `v5`: 1322)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,588,389.08` vs AEMO Baseline `A$1,323,204.49` (**+265,184.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,561,314.78` vs AEMO Baseline `A$1,296,097.95` (**+265,216.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$40,969.49` vs AEMO Baseline `A$46,935.86` (**-5,966.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,592,342.48` (`718.4 MWh`) vs AEMO Baseline `A$1,335,379.68` (`637.9 MWh`) (**+256,962.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.16 | 10.24 | -27.7% |
| QLD1 | 12.10 | 8.98 | -25.8% |
| SA1 | 35.12 | 29.02 | -17.4% |
| TAS1 | 16.80 | 12.94 | -23.0% |
| VIC1 | 20.83 | 15.45 | -25.8% |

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
