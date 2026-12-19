# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T01:30:00+11:00`
- **Published (Sydney):** `2026-12-20T01:22:10.711053+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `940954b9b1e19033aa8415494de9ddecc2144a788140ec302a7a5a8d2010d75b`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 86.34 | **80.24** | 73.7 / 80.6 / 85.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.83 | **75.67** | 70.1 / 75.7 / 81.1 | +100.0 MW | +100.0 MW |
| **SA1** | 67.29 | **65.76** | 57.9 / 65.8 / 73.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 69.27 | **66.56** | 59.8 / 67.0 / 71.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 58.68 | **56.59** | 49.4 / 56.7 / 63.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2931` (`v3`: 825 · `v4`: 1516 · `v5`: 590)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,289,144.98` vs AEMO Baseline `A$1,049,639.88` (**+239,505.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,268,009.26` vs AEMO Baseline `A$1,028,316.49` (**+239,692.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,030.41` vs AEMO Baseline `A$38,026.14` (**-4,995.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,478.15` (`386.2 MWh`) vs AEMO Baseline `A$1,076,198.12` (`657.6 MWh`) (**+215,280.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.67 | 11.09 | -29.3% |
| QLD1 | 13.56 | 10.01 | -26.1% |
| SA1 | 37.72 | 31.79 | -15.7% |
| TAS1 | 14.80 | 11.77 | -20.5% |
| VIC1 | 15.20 | 12.42 | -18.3% |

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
