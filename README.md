# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T18:25:00+11:00`
- **Published (Sydney):** `2026-12-29T18:17:43.782140+11:00` (**`+137s`** before interval start)
- **SHA-256 Digest:** `4627421fdb2344c3dff0f666dab76a2def2ea334f57596be4780daea00d8c539`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.01 | **112.76** | 93.5 / 111.7 / 136.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **218.55** | 166.7 / 213.2 / 289.3 | +0.0 MW | +0.0 MW |
| **SA1** | -39.02 | **-15.71** | -35.7 / -16.4 / 5.7 | -100.0 MW | +0.0 MW |
| **TAS1** | 34.36 | **52.93** | 29.4 / 46.9 / 97.7 | +100.0 MW | +0.0 MW |
| **VIC1** | -86.84 | **53.14** | -3.6 / 50.8 / 103.9 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5591` (`v3`: 825 · `v4`: 1516 · `v5`: 3250)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,274,085.85` vs AEMO Baseline `A$1,887,164.20` (**+386,921.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,232,479.70` vs AEMO Baseline `A$1,848,066.97` (**+384,412.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,768.57` vs AEMO Baseline `A$62,382.86` (**-7,614.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,275,904.63` (`527.7 MWh`) vs AEMO Baseline `A$1,929,491.24` (`629.1 MWh`) (**+346,413.39**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.29 | -23.8% |
| QLD1 | 10.64 | 7.98 | -25.0% |
| SA1 | 27.78 | 22.43 | -19.2% |
| TAS1 | 19.46 | 13.55 | -30.4% |
| VIC1 | 23.63 | 17.18 | -27.3% |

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
