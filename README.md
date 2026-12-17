# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T08:35:00+11:00`
- **Published (Sydney):** `2026-12-18T08:28:21.305731+11:00` (**`+99s`** before interval start)
- **SHA-256 Digest:** `6ee276791c6d09c7021c3fd374056dd5aace2b22f055606dcdc2a525fe2d76c5`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.27 | **91.21** | 79.0 / 89.3 / 109.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.95 | **77.64** | 69.4 / 77.0 / 88.1 | +0.0 MW | +0.0 MW |
| **SA1** | -14.22 | **-16.41** | -25.7 / -15.6 / -10.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.41 | **-8.67** | -15.5 / -8.1 / -3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.09 | **-7.09** | -12.8 / -6.8 / -2.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2457` (`v3`: 825 · `v4`: 1516 · `v5`: 116)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,912.30` vs AEMO Baseline `A$953,123.61` (**+225,788.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,865.17` vs AEMO Baseline `A$934,770.03` (**+226,095.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,913.35` vs AEMO Baseline `A$34,771.87` (**-4,858.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,174,833.58` (`77.1 MWh`) vs AEMO Baseline `A$958,588.79` (`189.6 MWh`) (**+216,244.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.52 | 11.31 | -31.6% |
| QLD1 | 14.42 | 10.58 | -26.6% |
| SA1 | 43.26 | 36.37 | -15.9% |
| TAS1 | 15.66 | 12.08 | -22.9% |
| VIC1 | 15.91 | 12.78 | -19.7% |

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
