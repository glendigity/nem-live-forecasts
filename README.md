# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-03T01:25:00+11:00`
- **Published (Sydney):** `2027-01-03T01:17:07.629054+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `93629a7764c8a7883ce6d10aa6b56c12a571088e3593d7925636e5d58b4204d4`
- **DigiCert Timestamp Proof:** `receipts/20270103/seal-20270103-0125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.79 | **89.86** | 79.4 / 90.6 / 98.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **80.13** | 71.8 / 80.4 / 87.4 | +0.0 MW | +0.0 MW |
| **SA1** | 98.00 | **92.80** | 81.6 / 92.8 / 103.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 91.09 | **85.35** | 76.6 / 86.0 / 91.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 99.21 | **91.90** | 81.9 / 92.3 / 100.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6724` (`v3`: 825 · `v4`: 1516 · `v5`: 4383)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,646,421.72` vs AEMO Baseline `A$2,149,663.63` (**+496,758.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,596,514.06` vs AEMO Baseline `A$2,103,641.62` (**+492,872.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,934.43` vs AEMO Baseline `A$75,164.21` (**-9,229.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,265.62` (`711.9 MWh`) vs AEMO Baseline `A$2,207,446.83` (`833.0 MWh`) (**+474,818.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.89 | -22.5% |
| QLD1 | 10.49 | 7.82 | -25.4% |
| SA1 | 26.01 | 21.28 | -18.2% |
| TAS1 | 18.86 | 13.19 | -30.1% |
| VIC1 | 21.74 | 15.49 | -28.8% |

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
