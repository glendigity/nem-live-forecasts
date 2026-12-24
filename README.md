# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T02:20:00+11:00`
- **Published (Sydney):** `2026-12-25T02:12:10.333214+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `1ea99e5621dcab4e82f97c668701ebc07d639404c8df4e575f54605bba5c0386`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **64.38** | 58.6 / 64.3 / 70.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 61.17 | **62.19** | 56.9 / 62.1 / 67.6 | +0.0 MW | +0.0 MW |
| **SA1** | 30.01 | **34.01** | 24.1 / 33.7 / 44.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 12.25 | **18.88** | 3.4 / 18.1 / 37.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **23.61** | 7.0 / 22.7 / 42.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4329` (`v3`: 825 · `v4`: 1516 · `v5`: 1988)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,389.69` vs AEMO Baseline `A$1,579,680.90` (**+306,708.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,268.28` vs AEMO Baseline `A$1,548,590.21` (**+305,678.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,459.49` vs AEMO Baseline `A$52,610.42` (**-6,150.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,826.54` (`532.2 MWh`) vs AEMO Baseline `A$1,595,395.72` (`601.8 MWh`) (**+300,430.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.28 | 9.81 | -26.1% |
| QLD1 | 11.46 | 8.51 | -25.8% |
| SA1 | 31.71 | 26.26 | -17.2% |
| TAS1 | 19.26 | 13.71 | -28.8% |
| VIC1 | 24.87 | 17.89 | -28.1% |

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
