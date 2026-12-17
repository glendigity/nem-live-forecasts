# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T01:05:00+11:00`
- **Published (Sydney):** `2026-12-18T00:57:14.488348+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `859f56c20f9c36f3f153018521afd8b4adc1f60e8beacff36cada057d89223ea`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 167.56 | **137.44** | 120.1 / 138.4 / 151.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 149.99 | **134.33** | 119.1 / 134.9 / 147.4 | +0.0 MW | +0.0 MW |
| **SA1** | 123.67 | **107.49** | 79.9 / 109.8 / 127.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 90.06 | **69.68** | 51.8 / 71.2 / 82.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 41.19 | **25.39** | 10.2 / 24.4 / 42.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2369` (`v3`: 825 · `v4`: 1516 · `v5`: 28)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,965.84` vs AEMO Baseline `A$934,753.49` (**+233,212.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,150,462.89` vs AEMO Baseline `A$916,891.58` (**+233,571.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,321.61` vs AEMO Baseline `A$34,111.72` (**-4,790.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,147,872.50` (`282.7 MWh`) vs AEMO Baseline `A$945,228.97` (`488.8 MWh`) (**+202,643.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.66 | 10.71 | -26.9% |
| SA1 | 44.34 | 37.33 | -15.8% |
| TAS1 | 15.74 | 12.14 | -22.9% |
| VIC1 | 15.99 | 12.84 | -19.7% |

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
