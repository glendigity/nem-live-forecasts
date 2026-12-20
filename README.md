# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T01:50:00+11:00`
- **Published (Sydney):** `2026-12-21T01:42:14.851768+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `e81e48195bd3f5af711e4221f2ed819dc607d41f1b29847111f87cbdce17529c`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **95.66** | 87.7 / 96.0 / 102.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.62 | **83.11** | 77.3 / 83.1 / 88.7 | +0.0 MW | +0.0 MW |
| **SA1** | 94.25 | **93.13** | 84.3 / 92.9 / 102.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 96.17 | **93.59** | 85.9 / 93.9 / 100.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.49 | **92.19** | 84.4 / 92.3 / 99.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3212` (`v3`: 825 · `v4`: 1516 · `v5`: 871)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,359,948.00` vs AEMO Baseline `A$1,103,773.64` (**+256,174.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,336,842.83` vs AEMO Baseline `A$1,080,706.09` (**+256,136.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,363.08` vs AEMO Baseline `A$41,967.18` (**-5,604.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,169.86` (`446.1 MWh`) vs AEMO Baseline `A$1,130,562.29` (`593.5 MWh`) (**+237,607.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.95 | 10.67 | -28.6% |
| QLD1 | 12.85 | 9.55 | -25.6% |
| SA1 | 35.26 | 29.66 | -15.9% |
| TAS1 | 15.08 | 11.77 | -22.0% |
| VIC1 | 16.08 | 12.39 | -23.0% |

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
