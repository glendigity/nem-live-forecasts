# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T00:15:00+11:00`
- **Published (Sydney):** `2026-12-21T00:07:10.671597+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `84e37ac81254f53a2136e0c01e52911986a4f056cc2f7cd44ddc12067162ee26`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.55 | **87.88** | 80.4 / 88.3 / 94.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.08 | **76.60** | 71.0 / 76.7 / 81.8 | +0.0 MW | +0.0 MW |
| **SA1** | 86.78 | **83.72** | 75.3 / 83.7 / 92.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.02 | **85.14** | 79.0 / 85.4 / 90.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 91.19 | **86.56** | 79.0 / 86.7 / 93.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3196` (`v3`: 825 · `v4`: 1516 · `v5`: 855)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,357,228.44` vs AEMO Baseline `A$1,103,773.64` (**+253,454.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,334,156.60` vs AEMO Baseline `A$1,080,706.09` (**+253,450.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,244.77` vs AEMO Baseline `A$41,845.30` (**-5,600.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,299.91` (`482.3 MWh`) vs AEMO Baseline `A$1,130,027.40` (`593.5 MWh`) (**+238,272.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.99 | 10.70 | -28.6% |
| QLD1 | 12.89 | 9.59 | -25.7% |
| SA1 | 35.39 | 29.77 | -15.9% |
| TAS1 | 15.15 | 11.82 | -22.0% |
| VIC1 | 16.14 | 12.43 | -23.0% |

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
