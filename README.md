# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T07:50:00+11:00`
- **Published (Sydney):** `2026-12-23T07:43:08.623018+11:00` (**`+112s`** before interval start)
- **SHA-256 Digest:** `e6afd98991320c2bb2d836cd7dca0d9cd161d3fa4a19aa0881a268a57e31642d`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.86 | **63.24** | 48.6 / 62.6 / 80.0 | -100.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **58.57** | 45.0 / 58.1 / 73.5 | +0.0 MW | +0.0 MW |
| **SA1** | 26.78 | **-6.99** | -31.4 / -6.7 / 17.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 11.19 | **11.24** | 2.3 / 10.4 / 22.5 | -100.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **7.68** | -3.7 / 6.9 / 21.1 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3837` (`v3`: 825 · `v4`: 1516 · `v5`: 1496)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,831,734.21` vs AEMO Baseline `A$1,542,634.98` (**+289,099.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,802,782.45` vs AEMO Baseline `A$1,513,792.27` (**+288,990.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,144.28` vs AEMO Baseline `A$50,226.31` (**-6,082.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,829,509.44` (`102.4 MWh`) vs AEMO Baseline `A$1,544,743.79` (`57.6 MWh`) (**+284,765.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.80 | 10.02 | -27.4% |
| QLD1 | 11.84 | 8.79 | -25.8% |
| SA1 | 34.80 | 28.69 | -17.6% |
| TAS1 | 17.71 | 13.89 | -21.6% |
| VIC1 | 27.05 | 19.27 | -28.8% |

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
