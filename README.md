# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T21:55:00+11:00`
- **Published (Sydney):** `2026-12-27T21:47:53.049362+11:00` (**`+127s`** before interval start)
- **SHA-256 Digest:** `040ddeef3915691b866c2ef36298d86762732a794f30c91fa7cabf7c6d852325`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 114.46 | **106.98** | 97.5 / 107.4 / 115.5 | +100.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **110.03** | 100.8 / 109.6 / 120.5 | +0.0 MW | +0.0 MW |
| **SA1** | 116.00 | **107.47** | 93.4 / 107.7 / 121.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 105.31 | **97.39** | 86.1 / 98.1 / 106.3 | +100.0 MW | +100.0 MW |
| **VIC1** | 112.93 | **106.07** | 95.2 / 106.4 / 116.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5082` (`v3`: 825 · `v4`: 1516 · `v5`: 2741)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,043,222.33` vs AEMO Baseline `A$1,689,552.90` (**+353,669.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,005,930.18` vs AEMO Baseline `A$1,654,089.73` (**+351,840.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,566.24` vs AEMO Baseline `A$57,100.87` (**-6,534.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,085,779.79` (`795.7 MWh`) vs AEMO Baseline `A$1,741,423.63` (`810.8 MWh`) (**+344,356.16**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.46 | -24.7% |
| QLD1 | 10.66 | 8.00 | -25.0% |
| SA1 | 28.03 | 23.27 | -17.0% |
| TAS1 | 19.08 | 13.24 | -30.6% |
| VIC1 | 22.70 | 16.37 | -27.9% |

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
