# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T10:10:00+11:00`
- **Published (Sydney):** `2026-12-23T10:02:14.269249+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `7d66211b72f72c8468fa858d3cc6db771908983b5611afbc9d7768c25e4754e3`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 62.66 | **68.70** | 58.7 / 67.8 / 81.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 53.31 | **54.77** | 45.8 / 54.3 / 65.4 | -100.0 MW | +0.0 MW |
| **SA1** | -9.15 | **-13.79** | -22.1 / -13.0 / -8.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.15 | **42.02** | 6.2 / 39.2 / 86.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 15.01 | **17.45** | 8.5 / 16.7 / 28.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3861` (`v3`: 825 · `v4`: 1516 · `v5`: 1520)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,774.07` vs AEMO Baseline `A$1,543,923.38` (**+285,850.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,530.64` vs AEMO Baseline `A$1,514,940.68` (**+285,589.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,287.93` vs AEMO Baseline `A$50,360.30` (**-6,072.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,836,234.01` (`237.5 MWh`) vs AEMO Baseline `A$1,546,533.35` (`73.0 MWh`) (**+289,700.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.00 | -27.3% |
| QLD1 | 11.82 | 8.79 | -25.7% |
| SA1 | 34.60 | 28.53 | -17.5% |
| TAS1 | 17.69 | 13.88 | -21.5% |
| VIC1 | 26.93 | 19.21 | -28.7% |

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
