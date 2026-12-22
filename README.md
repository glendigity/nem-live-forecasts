# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T17:55:00+11:00`
- **Published (Sydney):** `2026-12-22T17:47:09.696255+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a878a46366f8ce4d273ce5f0d8ea640edda8d24982bd242f78fe313e128b269e`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.36 | **116.06** | 101.0 / 115.7 / 132.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.10 | **106.41** | 92.4 / 105.5 / 123.5 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-1.31** | -8.8 / -4.0 / 16.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **194.26** | 68.4 / 164.8 / 410.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 78.65 | **291.13** | 60.1 / 215.8 / 730.2 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3675` (`v3`: 825 · `v4`: 1516 · `v5`: 1334)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,612,328.92` vs AEMO Baseline `A$1,328,704.45` (**+283,624.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,584,998.02` vs AEMO Baseline `A$1,301,306.97` (**+283,691.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$41,548.32` vs AEMO Baseline `A$47,534.00` (**-5,985.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,660,741.87` (`790.3 MWh`) vs AEMO Baseline `A$1,375,520.54` (`789.1 MWh`) (**+285,221.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.14 | 10.24 | -27.6% |
| QLD1 | 12.08 | 8.98 | -25.7% |
| SA1 | 35.33 | 29.14 | -17.5% |
| TAS1 | 17.12 | 13.32 | -22.2% |
| VIC1 | 21.54 | 16.04 | -25.5% |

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
