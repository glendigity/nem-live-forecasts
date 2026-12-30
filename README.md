# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T21:40:00+11:00`
- **Published (Sydney):** `2026-12-30T21:32:09.755985+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `ee9ce7bbf4f4f4492e48daaf06396412edc89e74c7051df7ac293bf0ce0c4bf4`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.70 | **112.08** | 103.0 / 111.5 / 123.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 127.94 | **143.41** | 127.5 / 141.7 / 164.5 | +0.0 MW | +0.0 MW |
| **SA1** | 97.28 | **101.04** | 89.9 / 100.7 / 113.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 93.73 | **107.35** | 90.3 / 105.3 / 130.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 96.23 | **97.85** | 89.0 / 97.7 / 107.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5894` (`v3`: 825 · `v4`: 1516 · `v5`: 3553)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,345,628.67` vs AEMO Baseline `A$1,950,249.14` (**+395,379.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,301,609.72` vs AEMO Baseline `A$1,909,056.79` (**+392,552.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,632.94` vs AEMO Baseline `A$67,245.46` (**-8,612.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,390,101.53` (`803.6 MWh`) vs AEMO Baseline `A$1,996,077.06` (`726.3 MWh`) (**+394,024.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 9.33 | -23.1% |
| QLD1 | 10.97 | 8.14 | -25.8% |
| SA1 | 27.06 | 21.89 | -19.1% |
| TAS1 | 19.97 | 13.70 | -31.4% |
| VIC1 | 23.38 | 16.80 | -28.2% |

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
