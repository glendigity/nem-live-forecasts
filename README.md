# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T21:00:00+11:00`
- **Published (Sydney):** `2026-12-24T20:52:09.641307+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `c757f1906bd04d6bb6c2d10cf3489f55ba193d83d3bef56ae899c91a6943f1ff`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-2100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.52 | **62.96** | 56.7 / 62.9 / 69.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 67.67 | **69.98** | 63.6 / 69.7 / 77.1 | +0.0 MW | +0.0 MW |
| **SA1** | 40.36 | **39.68** | 31.3 / 39.7 / 48.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 31.80 | **34.48** | 23.9 / 33.6 / 48.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **25.61** | 14.3 / 23.5 / 42.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4266` (`v3`: 825 · `v4`: 1516 · `v5`: 1925)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,876,496.19` vs AEMO Baseline `A$1,576,695.82` (**+299,800.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,844,599.79` vs AEMO Baseline `A$1,545,663.47` (**+298,936.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,255.67` vs AEMO Baseline `A$52,409.36` (**-6,153.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,894,531.80` (`776.3 MWh`) vs AEMO Baseline `A$1,593,834.37` (`665.1 MWh`) (**+300,697.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.41 | 9.90 | -26.2% |
| QLD1 | 11.55 | 8.58 | -25.7% |
| SA1 | 32.09 | 26.57 | -17.2% |
| TAS1 | 19.42 | 13.79 | -29.0% |
| VIC1 | 25.13 | 18.05 | -28.1% |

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
