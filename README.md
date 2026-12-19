# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T23:40:00+11:00`
- **Published (Sydney):** `2026-12-19T23:32:11.330443+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `02eb2dcfcd5ff5ae75aa4c318404a980f5044a64616ba7713f4bc579382a3d19`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 87.23 | **82.48** | 74.3 / 82.8 / 90.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.08 | **79.72** | 73.0 / 79.7 / 86.5 | +0.0 MW | +0.0 MW |
| **SA1** | 61.82 | **61.87** | 50.8 / 62.2 / 71.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.38 | **49.70** | 37.1 / 48.7 / 65.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 9.04 | **33.73** | 14.8 / 32.8 / 54.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2907` (`v3`: 825 · `v4`: 1516 · `v5`: 566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,274,882.63` vs AEMO Baseline `A$1,037,267.35` (**+237,615.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,253,980.24` vs AEMO Baseline `A$1,016,127.29` (**+237,852.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,965.50` vs AEMO Baseline `A$37,932.26` (**-4,966.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,888.77` (`639.3 MWh`) vs AEMO Baseline `A$1,076,650.37` (`856.5 MWh`) (**+215,238.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.74 | 11.14 | -29.2% |
| QLD1 | 13.64 | 10.07 | -26.2% |
| SA1 | 37.97 | 32.02 | -15.7% |
| TAS1 | 14.85 | 11.82 | -20.4% |
| VIC1 | 15.16 | 12.44 | -17.9% |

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
