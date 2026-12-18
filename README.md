# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T03:05:00+11:00`
- **Published (Sydney):** `2026-12-19T02:57:17.002752+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `312f78ebdbf4e24103462a2bb074c475f17338befb7294d0968bfcb2fbfa533f`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **116.30** | 106.4 / 116.9 / 124.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **104.77** | 97.8 / 104.8 / 111.6 | +0.0 MW | +0.0 MW |
| **SA1** | 83.19 | **75.14** | 55.6 / 76.4 / 90.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 51.17 | **49.88** | 42.7 / 50.1 / 56.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **25.93** | 12.1 / 24.2 / 43.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2670` (`v3`: 825 · `v4`: 1516 · `v5`: 329)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,169.14` vs AEMO Baseline `A$1,009,584.42` (**+232,584.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,514.52` vs AEMO Baseline `A$989,803.50` (**+232,711.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,437.73` vs AEMO Baseline `A$36,375.09` (**-4,937.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,219,505.87` (`69.1 MWh`) vs AEMO Baseline `A$1,001,799.20` (`213.8 MWh`) (**+217,706.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.28 | 11.34 | -30.3% |
| QLD1 | 14.33 | 10.46 | -27.0% |
| SA1 | 40.64 | 34.07 | -16.2% |
| TAS1 | 15.40 | 12.01 | -22.0% |
| VIC1 | 15.53 | 12.54 | -19.2% |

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
