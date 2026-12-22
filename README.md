# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T19:45:00+11:00`
- **Published (Sydney):** `2026-12-22T19:37:46.809165+11:00` (**`+134s`** before interval start)
- **SHA-256 Digest:** `f6042e186ee59bbba9cefb13d1f1226c7b577128593dc8a6e6281ecec10c689a`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **125.83** | 111.2 / 125.1 / 142.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.69 | **115.90** | 103.0 / 115.3 / 130.5 | +0.0 MW | +0.0 MW |
| **SA1** | 23.47 | **119.22** | 22.7 / 118.2 / 207.8 | +100.0 MW | -100.0 MW |
| **TAS1** | 73.18 | **269.82** | 122.0 / 254.8 / 438.9 | +100.0 MW | +0.0 MW |
| **VIC1** | -6.67 | **389.73** | 90.2 / 278.1 / 870.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3698` (`v3`: 825 · `v4`: 1516 · `v5`: 1357)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,740,048.18` vs AEMO Baseline `A$1,461,197.14` (**+278,851.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,712,217.28` vs AEMO Baseline `A$1,433,441.32` (**+278,775.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,634.08` vs AEMO Baseline `A$48,616.68` (**-5,982.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,772,963.66` (`699.4 MWh`) vs AEMO Baseline `A$1,484,646.13` (`601.1 MWh`) (**+288,317.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.09 | 10.22 | -27.5% |
| QLD1 | 12.06 | 8.96 | -25.7% |
| SA1 | 35.39 | 29.12 | -17.7% |
| TAS1 | 17.85 | 13.84 | -22.5% |
| VIC1 | 26.44 | 18.89 | -28.6% |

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
