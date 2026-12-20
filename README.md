# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T03:25:00+11:00`
- **Published (Sydney):** `2026-12-21T03:17:12.825145+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `13977df04798ab57d2ffdf51ceb0ade601396bd3940f9b674b40faf744cebc9a`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **94.16** | 83.8 / 94.5 / 103.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.31 | **86.72** | 78.8 / 86.7 / 94.4 | +0.0 MW | +0.0 MW |
| **SA1** | 99.17 | **97.46** | 88.3 / 97.2 / 107.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 96.90 | **92.19** | 83.8 / 92.7 / 98.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.52 | **92.11** | 84.0 / 92.3 / 99.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3230` (`v3`: 825 · `v4`: 1516 · `v5`: 889)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,362,714.86` vs AEMO Baseline `A$1,104,492.05` (**+258,222.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,339,577.60` vs AEMO Baseline `A$1,081,416.17` (**+258,161.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,421.44` vs AEMO Baseline `A$42,122.57` (**-5,701.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,208.80` (`411.3 MWh`) vs AEMO Baseline `A$1,130,716.19` (`584.4 MWh`) (**+237,492.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.91 | 10.64 | -28.6% |
| QLD1 | 12.81 | 9.53 | -25.6% |
| SA1 | 35.11 | 29.53 | -15.9% |
| TAS1 | 15.02 | 11.72 | -22.0% |
| VIC1 | 16.03 | 12.35 | -22.9% |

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
