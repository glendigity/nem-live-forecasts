# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T20:55:00+11:00`
- **Published (Sydney):** `2026-12-21T20:47:12.750002+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `2b8f3b621d42b8fa1c34acfddfd322bf863f0627e28e9cf0cdabfd8b56ec8ebd`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **102.77** | 91.1 / 103.2 / 113.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.88 | **97.27** | 88.6 / 96.9 / 107.1 | +0.0 MW | +0.0 MW |
| **SA1** | 264.01 | **203.61** | 123.9 / 206.2 / 280.4 | +100.0 MW | +100.0 MW |
| **TAS1** | 103.08 | **124.00** | 96.0 / 121.0 / 161.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 58.12 | **154.35** | 77.3 / 151.3 / 232.1 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3435` (`v3`: 825 · `v4`: 1516 · `v5`: 1094)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,467,716.57` vs AEMO Baseline `A$1,224,140.96` (**+243,575.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,442,691.60` vs AEMO Baseline `A$1,199,277.15` (**+243,414.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,588.20` vs AEMO Baseline `A$44,533.92` (**-5,945.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,478,664.89` (`545.6 MWh`) vs AEMO Baseline `A$1,226,514.12` (`478.6 MWh`) (**+252,150.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.63 | 10.58 | -27.7% |
| QLD1 | 12.66 | 9.34 | -26.2% |
| SA1 | 34.68 | 28.63 | -17.4% |
| TAS1 | 16.48 | 12.63 | -23.3% |
| VIC1 | 17.64 | 13.10 | -25.7% |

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
