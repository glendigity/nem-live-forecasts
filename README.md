# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T00:20:00+11:00`
- **Published (Sydney):** `2026-12-23T00:12:08.522237+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `5f333d3aa370d2f02763f7fe210f1b9544d05e8b805de02f2439cdf40e2715ab`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0020.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 132.01 | **118.37** | 106.0 / 118.7 / 130.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 118.17 | **115.71** | 105.3 / 115.6 / 126.2 | +0.0 MW | +0.0 MW |
| **SA1** | 105.44 | **98.12** | 84.0 / 98.8 / 110.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 108.82 | **97.85** | 83.1 / 98.9 / 109.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 118.15 | **109.59** | 95.9 / 109.8 / 122.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3750` (`v3`: 825 · `v4`: 1516 · `v5`: 1409)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,818,921.67` vs AEMO Baseline `A$1,520,122.05` (**+298,799.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,790,282.43` vs AEMO Baseline `A$1,491,691.23` (**+298,591.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,986.24` vs AEMO Baseline `A$49,001.55` (**-6,015.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,803,057.32` (`173.8 MWh`) vs AEMO Baseline `A$1,520,881.66` (`287.0 MWh`) (**+282,175.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.97 | 10.13 | -27.5% |
| QLD1 | 11.97 | 8.88 | -25.8% |
| SA1 | 35.44 | 29.14 | -17.8% |
| TAS1 | 17.99 | 14.05 | -21.9% |
| VIC1 | 27.55 | 19.58 | -28.9% |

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
