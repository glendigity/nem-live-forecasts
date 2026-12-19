# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T03:55:00+11:00`
- **Published (Sydney):** `2026-12-20T03:47:08.100416+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `aa2ebe4c9b8b4fd95baa09d9e0d27a7f3d3cd057af087dce3b16cffb26f94c06`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **80.10** | 73.3 / 80.4 / 86.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 73.65 | **73.95** | 68.2 / 74.0 / 79.6 | -100.0 MW | +0.0 MW |
| **SA1** | 66.21 | **66.47** | 58.3 / 66.7 / 73.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 71.83 | **71.67** | 64.4 / 71.9 / 78.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 60.80 | **66.71** | 56.8 / 66.6 / 76.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2961` (`v3`: 825 · `v4`: 1516 · `v5`: 620)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,297,137.06` vs AEMO Baseline `A$1,054,058.84` (**+243,078.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,275,842.17` vs AEMO Baseline `A$1,032,643.78` (**+243,198.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,084.16` vs AEMO Baseline `A$38,204.42` (**-5,120.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,289,525.05` (`247.0 MWh`) vs AEMO Baseline `A$1,077,779.38` (`591.6 MWh`) (**+211,745.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.56 | 11.00 | -29.3% |
| QLD1 | 13.44 | 9.93 | -26.1% |
| SA1 | 37.39 | 31.53 | -15.7% |
| TAS1 | 14.75 | 11.72 | -20.5% |
| VIC1 | 15.24 | 12.41 | -18.6% |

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
