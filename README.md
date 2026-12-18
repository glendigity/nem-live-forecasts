# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T01:45:00+11:00`
- **Published (Sydney):** `2026-12-19T01:37:09.875361+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `25d94117be15b760df26c6912ade5b2d7d712b30045384c37d6544fa078dec96`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.35 | **127.51** | 117.7 / 127.0 / 138.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 110.05 | **115.26** | 107.0 / 114.5 / 125.6 | +0.0 MW | +0.0 MW |
| **SA1** | 209.82 | **143.91** | 87.1 / 146.6 / 194.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 122.72 | **115.92** | 100.8 / 117.4 / 125.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 124.30 | **114.40** | 97.4 / 115.5 / 127.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2660` (`v3`: 825 · `v4`: 1516 · `v5`: 319)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,239,182.32` vs AEMO Baseline `A$1,001,076.16` (**+238,106.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,219,617.92` vs AEMO Baseline `A$981,375.66` (**+238,242.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,407.09` vs AEMO Baseline `A$36,326.42` (**-4,919.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,478.43` (`100.1 MWh`) vs AEMO Baseline `A$998,764.47` (`301.0 MWh`) (**+215,713.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.31 | 11.36 | -30.3% |
| QLD1 | 14.36 | 10.48 | -27.0% |
| SA1 | 40.66 | 34.15 | -16.0% |
| TAS1 | 15.41 | 12.01 | -22.0% |
| VIC1 | 15.51 | 12.52 | -19.2% |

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
