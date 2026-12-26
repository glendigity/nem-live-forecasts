# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T04:05:00+11:00`
- **Published (Sydney):** `2026-12-27T03:57:12.477761+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `db68a7f3668310d879acc88ce369c0acb8ccfcfd934451c23d3ac907316a15cb`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.43 | **101.15** | 90.5 / 101.1 / 112.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.03 | **88.30** | 79.5 / 87.9 / 98.4 | +0.0 MW | +0.0 MW |
| **SA1** | 99.36 | **113.37** | 94.8 / 111.7 / 137.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.22 | **93.44** | 82.5 / 93.0 / 105.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.69 | **100.69** | 88.2 / 100.1 / 115.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4878` (`v3`: 825 · `v4`: 1516 · `v5`: 2537)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,960,117.85` vs AEMO Baseline `A$1,623,799.97` (**+336,317.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,925,068.67` vs AEMO Baseline `A$1,590,243.60` (**+334,825.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,294.25` vs AEMO Baseline `A$55,513.64` (**-6,219.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,997,945.81` (`696.0 MWh`) vs AEMO Baseline `A$1,677,927.10` (`784.8 MWh`) (**+320,018.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.69 | 9.52 | -25.0% |
| QLD1 | 10.74 | 8.03 | -25.2% |
| SA1 | 28.83 | 23.93 | -17.0% |
| TAS1 | 19.49 | 13.39 | -31.3% |
| VIC1 | 23.31 | 16.74 | -28.2% |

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
