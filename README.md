# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T21:30:00+11:00`
- **Published (Sydney):** `2026-12-29T21:23:17.541111+11:00` (**`+103s`** before interval start)
- **SHA-256 Digest:** `c0a0a995ad1c5cef9d24a329e5eac0223e75fa83c50d85ba5de9e8c036e52f31`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-2130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 132.65 | **120.64** | 100.6 / 121.4 / 139.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 252.58 | **257.36** | 190.5 / 257.4 / 325.8 | -100.0 MW | +0.0 MW |
| **SA1** | -8.00 | **12.57** | -15.6 / 9.9 / 50.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 50.07 | **12.75** | -14.5 / 14.0 / 38.8 | -100.0 MW | -100.0 MW |
| **VIC1** | -385.66 | **8.87** | -38.3 / 3.2 / 49.0 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5623` (`v3`: 825 · `v4`: 1516 · `v5`: 3282)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,332,171.13` vs AEMO Baseline `A$1,915,073.09` (**+417,098.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,289,925.96` vs AEMO Baseline `A$1,875,492.27` (**+414,433.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,729.31` vs AEMO Baseline `A$63,683.95` (**-7,954.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,308,100.83` (`286.6 MWh`) vs AEMO Baseline `A$1,936,959.47` (`489.7 MWh`) (**+371,141.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.8% |
| QLD1 | 10.74 | 8.05 | -25.0% |
| SA1 | 27.73 | 22.38 | -19.3% |
| TAS1 | 19.62 | 13.59 | -30.8% |
| VIC1 | 24.16 | 17.41 | -28.0% |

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
