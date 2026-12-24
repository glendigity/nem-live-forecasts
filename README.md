# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T03:35:00+11:00`
- **Published (Sydney):** `2026-12-25T03:27:22.231754+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `38830ba2c4bb88c3c880d0b6978ee7fe113498f88fd6ac3d53c2de95714a86e7`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **64.13** | 56.5 / 63.9 / 72.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 60.02 | **61.44** | 53.7 / 61.3 / 69.7 | +0.0 MW | +0.0 MW |
| **SA1** | 43.03 | **33.53** | 20.4 / 34.2 / 44.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 38.75 | **13.43** | -6.5 / 15.0 / 29.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.33 | **18.65** | 3.7 / 19.1 / 32.4 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4341` (`v3`: 825 · `v4`: 1516 · `v5`: 2000)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,688.27` vs AEMO Baseline `A$1,579,680.90` (**+307,007.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,541.87` vs AEMO Baseline `A$1,548,590.21` (**+305,951.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,509.62` vs AEMO Baseline `A$52,660.38` (**-6,150.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,899,627.93` (`505.1 MWh`) vs AEMO Baseline `A$1,603,605.25` (`601.8 MWh`) (**+296,022.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.25 | 9.79 | -26.1% |
| QLD1 | 11.43 | 8.49 | -25.8% |
| SA1 | 31.65 | 26.20 | -17.2% |
| TAS1 | 19.25 | 13.71 | -28.8% |
| VIC1 | 24.84 | 17.88 | -28.0% |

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
