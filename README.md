# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T12:40:00+11:00`
- **Published (Sydney):** `2026-12-19T12:32:23.331359+11:00` (**`+157s`** before interval start)
- **SHA-256 Digest:** `46d7a7643759f7b7d01559bb9fbd97bc690902946d4edf74d81bc259e66dbcd7`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **103.21** | 92.0 / 103.1 / 114.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.65 | **90.17** | 81.3 / 90.0 / 99.6 | +0.0 MW | +0.0 MW |
| **SA1** | -85.02 | **-84.52** | -100.4 / -84.1 / -70.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -46.68 | **-47.45** | -59.0 / -47.4 / -35.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-44.83** | -54.2 / -44.5 / -36.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2786` (`v3`: 825 · `v4`: 1516 · `v5`: 445)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,255,269.88` vs AEMO Baseline `A$1,032,818.82` (**+222,451.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,235,209.42` vs AEMO Baseline `A$1,012,467.03` (**+222,742.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,122.48` vs AEMO Baseline `A$37,032.74` (**-4,910.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,254,073.06` (`214.2 MWh`) vs AEMO Baseline `A$1,035,181.99` (`213.3 MWh`) (**+218,891.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.08 | 11.27 | -29.9% |
| QLD1 | 13.96 | 10.23 | -26.7% |
| SA1 | 39.28 | 33.09 | -15.8% |
| TAS1 | 15.12 | 11.99 | -20.7% |
| VIC1 | 15.48 | 12.65 | -18.3% |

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
