# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T20:30:00+11:00`
- **Published (Sydney):** `2026-12-19T20:22:12.860877+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `c5f95cb117d17fce93e17a4ac83e47e08e14e81807e9d5b4389185679f00979a`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.15 | **89.64** | 80.7 / 90.1 / 97.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 80.69 | **80.92** | 74.7 / 80.8 / 87.2 | +0.0 MW | +0.0 MW |
| **SA1** | 74.18 | **69.56** | 59.9 / 70.0 / 77.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.22 | **66.28** | 54.9 / 66.9 / 75.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 56.01 | **50.49** | 36.0 / 50.4 / 65.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2871` (`v3`: 825 · `v4`: 1516 · `v5`: 530)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,265,792.59` vs AEMO Baseline `A$1,036,378.69` (**+229,413.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,245,023.54` vs AEMO Baseline `A$1,015,255.29` (**+229,768.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,877.36` vs AEMO Baseline `A$37,832.68` (**-4,955.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,298,312.53` (`783.9 MWh`) vs AEMO Baseline `A$1,081,409.34` (`874.5 MWh`) (**+216,903.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.83 | 11.22 | -29.1% |
| QLD1 | 13.76 | 10.15 | -26.3% |
| SA1 | 38.36 | 32.36 | -15.7% |
| TAS1 | 14.94 | 11.90 | -20.3% |
| VIC1 | 15.22 | 12.50 | -17.9% |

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
