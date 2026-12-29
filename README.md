# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T20:35:00+11:00`
- **Published (Sydney):** `2026-12-29T20:28:25.873165+11:00` (**`+95s`** before interval start)
- **SHA-256 Digest:** `f46fe4613c9076966fe2ca1776cb0bd478537f7de50274933d9dd3a8f3422a3b`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-2035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **125.76** | 104.9 / 125.9 / 147.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 246.63 | **238.33** | 198.0 / 237.4 / 281.4 | +100.0 MW | +0.0 MW |
| **SA1** | -29.02 | **-69.37** | -118.4 / -69.0 / -15.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -157.83 | **14.94** | -52.6 / -4.0 / 118.0 | +100.0 MW | -100.0 MW |
| **VIC1** | -442.07 | **-3.57** | -73.1 / -9.4 / 54.6 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5611` (`v3`: 825 · `v4`: 1516 · `v5`: 3270)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,305,100.17` vs AEMO Baseline `A$1,906,326.12` (**+398,774.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,263,102.51` vs AEMO Baseline `A$1,866,920.29` (**+396,182.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,489.14` vs AEMO Baseline `A$63,378.60` (**-7,889.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,290,134.95` (`371.1 MWh`) vs AEMO Baseline `A$1,918,093.84` (`495.6 MWh`) (**+372,041.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.31 | -23.8% |
| QLD1 | 10.71 | 8.00 | -25.3% |
| SA1 | 27.73 | 22.38 | -19.3% |
| TAS1 | 19.60 | 13.59 | -30.7% |
| VIC1 | 23.98 | 17.33 | -27.7% |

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
