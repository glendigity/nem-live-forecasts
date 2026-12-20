# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T05:35:00+11:00`
- **Published (Sydney):** `2026-12-21T05:28:31.746021+11:00` (**`+89s`** before interval start)
- **SHA-256 Digest:** `e752d74c73770f4d8fbf1e28f07132deb31ed5809a11224239857b97b20866ba`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.86 | **98.53** | 89.7 / 98.6 / 107.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 84.25 | **86.88** | 79.6 / 86.7 / 94.6 | +100.0 MW | +0.0 MW |
| **SA1** | 93.64 | **99.55** | 84.9 / 98.6 / 117.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.96 | **94.12** | 84.9 / 94.1 / 103.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.87 | **94.27** | 83.8 / 94.1 / 105.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3253` (`v3`: 825 · `v4`: 1516 · `v5`: 912)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,364,024.63` vs AEMO Baseline `A$1,105,146.64` (**+258,877.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,340,854.04` vs AEMO Baseline `A$1,082,062.42` (**+258,791.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,661.06` vs AEMO Baseline `A$42,434.10` (**-5,773.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,027.47` (`391.9 MWh`) vs AEMO Baseline `A$1,131,750.21` (`575.4 MWh`) (**+235,277.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.84 | 10.60 | -28.6% |
| QLD1 | 12.74 | 9.48 | -25.6% |
| SA1 | 34.90 | 29.36 | -15.9% |
| TAS1 | 14.95 | 11.66 | -22.0% |
| VIC1 | 15.95 | 12.28 | -23.0% |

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
