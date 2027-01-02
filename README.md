# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-03T00:40:00+11:00`
- **Published (Sydney):** `2027-01-03T00:32:33.116581+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `d65cbaa00329362813a451626d75d66fb01f95d3f4e1ab47c291207a894841e9`
- **DigiCert Timestamp Proof:** `receipts/20270103/seal-20270103-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.78 | **88.75** | 81.2 / 89.1 / 95.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 78.62 | **79.57** | 73.2 / 79.5 / 86.0 | +0.0 MW | +0.0 MW |
| **SA1** | 94.83 | **92.06** | 82.5 / 92.0 / 101.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.32 | **85.46** | 78.5 / 85.8 / 91.2 | +100.0 MW | +100.0 MW |
| **VIC1** | 95.00 | **92.39** | 84.4 / 92.4 / 100.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6712` (`v3`: 825 · `v4`: 1516 · `v5`: 4371)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,643,175.64` vs AEMO Baseline `A$2,149,663.63` (**+493,512.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,593,309.64` vs AEMO Baseline `A$2,103,641.62` (**+489,668.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,901.12` vs AEMO Baseline `A$75,130.43` (**-9,229.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,680,611.35` (`757.1 MWh`) vs AEMO Baseline `A$2,204,887.13` (`833.0 MWh`) (**+475,724.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.47 | 8.89 | -22.5% |
| QLD1 | 10.49 | 7.83 | -25.4% |
| SA1 | 26.05 | 21.31 | -18.2% |
| TAS1 | 18.89 | 13.21 | -30.1% |
| VIC1 | 21.77 | 15.51 | -28.8% |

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
