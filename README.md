# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T19:35:00+11:00`
- **Published (Sydney):** `2026-12-21T19:27:30.819206+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `c43840a978834d48db99d7b8bc938932eba3c0ca55dade5589ad125be7eeedb2`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.30 | **106.15** | 96.3 / 106.4 / 115.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.40 | **96.07** | 88.2 / 95.9 / 104.3 | +0.0 MW | +0.0 MW |
| **SA1** | 169.97 | **182.49** | 156.2 / 180.2 / 216.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 249.41 | **320.49** | 204.2 / 299.5 / 503.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 284.01 | **556.20** | 263.8 / 484.7 / 1028.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3417` (`v3`: 825 · `v4`: 1516 · `v5`: 1076)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,373,589.86` vs AEMO Baseline `A$1,092,489.59` (**+281,100.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,348,794.47` vs AEMO Baseline `A$1,067,916.00` (**+280,878.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,514.01` vs AEMO Baseline `A$44,458.07` (**-5,944.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,426,566.71` (`794.6 MWh`) vs AEMO Baseline `A$1,151,210.31` (`793.4 MWh`) (**+275,356.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.65 | 10.60 | -27.6% |
| QLD1 | 12.71 | 9.37 | -26.3% |
| SA1 | 34.68 | 28.61 | -17.5% |
| TAS1 | 15.08 | 11.65 | -22.7% |
| VIC1 | 16.01 | 12.37 | -22.8% |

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
