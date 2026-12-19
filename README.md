# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T17:25:00+11:00`
- **Published (Sydney):** `2026-12-19T17:17:10.303498+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `93efc65790d0b55106560f4def552853a5d3f4183852bfffad482d40f04b32f9`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1725.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.54 | **77.18** | 65.9 / 76.3 / 91.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **72.66** | 62.5 / 71.8 / 85.4 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-7.93** | -16.5 / -7.0 / -3.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -45.22 | **-35.60** | -51.9 / -37.3 / -13.7 | +0.0 MW | -100.0 MW |
| **VIC1** | -44.23 | **-36.73** | -51.3 / -37.3 / -20.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2836` (`v3`: 825 · `v4`: 1516 · `v5`: 495)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,261,052.95` vs AEMO Baseline `A$1,035,622.57` (**+225,430.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,240,625.56` vs AEMO Baseline `A$1,014,845.51` (**+225,780.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,603.78` vs AEMO Baseline `A$37,510.29` (**-4,906.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,273,332.61` (`552.5 MWh`) vs AEMO Baseline `A$1,054,847.01` (`605.4 MWh`) (**+218,485.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.95 | 11.26 | -29.4% |
| QLD1 | 13.85 | 10.20 | -26.4% |
| SA1 | 38.76 | 32.71 | -15.6% |
| TAS1 | 14.97 | 11.91 | -20.5% |
| VIC1 | 15.32 | 12.56 | -18.0% |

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
