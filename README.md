# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T16:00:00+11:00`
- **Published (Sydney):** `2026-12-22T15:52:08.296390+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `91b805f15770cf0774fddd535836b58298fd2999c94f41399c8678ba61b22795`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1600.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.05 | **99.13** | 85.5 / 99.3 / 112.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.13 | **91.00** | 80.0 / 90.7 / 103.1 | +0.0 MW | +0.0 MW |
| **SA1** | 186.66 | **123.78** | -0.3 / 122.5 / 271.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.07 | **67.11** | 25.2 / 70.2 / 101.1 | -100.0 MW | -100.0 MW |
| **VIC1** | -398.38 | **-50.41** | -231.4 / -55.9 / 120.8 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3652` (`v3`: 825 · `v4`: 1516 · `v5`: 1311)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,566,930.81` vs AEMO Baseline `A$1,313,929.19` (**+253,001.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,540,162.06` vs AEMO Baseline `A$1,287,105.99` (**+253,056.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$40,137.78` vs AEMO Baseline `A$46,091.51` (**-5,953.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,559,137.60` (`527.0 MWh`) vs AEMO Baseline `A$1,304,701.07` (`426.9 MWh`) (**+254,436.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.18 | 10.24 | -27.8% |
| QLD1 | 12.12 | 8.99 | -25.9% |
| SA1 | 34.96 | 28.78 | -17.7% |
| TAS1 | 16.79 | 12.90 | -23.2% |
| VIC1 | 19.45 | 14.15 | -27.2% |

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
