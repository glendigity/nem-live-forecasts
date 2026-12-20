# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T01:25:00+11:00`
- **Published (Sydney):** `2026-12-21T01:17:09.104141+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `618f076530db44ed2c57d22af1ce679f80f64d2b3740f3a0c68709861c6a0d71`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.67 | **94.38** | 86.1 / 94.9 / 101.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.92 | **81.18** | 75.2 / 81.4 / 86.2 | +0.0 MW | +0.0 MW |
| **SA1** | 96.52 | **92.92** | 84.3 / 92.9 / 101.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 94.66 | **91.71** | 84.1 / 92.0 / 98.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 98.28 | **92.99** | 85.3 / 93.2 / 99.8 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3206` (`v3`: 825 · `v4`: 1516 · `v5`: 865)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,359,270.53` vs AEMO Baseline `A$1,103,773.64` (**+255,496.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,336,173.69` vs AEMO Baseline `A$1,080,706.09` (**+255,467.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,316.51` vs AEMO Baseline `A$41,920.47` (**-5,603.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,162.13` (`455.1 MWh`) vs AEMO Baseline `A$1,130,278.17` (`593.5 MWh`) (**+237,883.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.96 | 10.68 | -28.6% |
| QLD1 | 12.86 | 9.57 | -25.6% |
| SA1 | 35.31 | 29.70 | -15.9% |
| TAS1 | 15.10 | 11.79 | -22.0% |
| VIC1 | 16.10 | 12.41 | -23.0% |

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
