# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T23:40:00+11:00`
- **Published (Sydney):** `2026-12-25T23:32:10.451011+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `1f0ad7bd89d3b8cea3d663af8cf55ccd5c402cf20558965f0e5feba8cdd6d7c5`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **78.04** | 71.2 / 78.0 / 85.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.08 | **82.30** | 74.9 / 81.9 / 91.0 | +0.0 MW | +0.0 MW |
| **SA1** | 28.91 | **28.63** | 22.7 / 28.4 / 35.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.08 | **37.37** | -7.6 / 40.9 / 75.8 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.11 | **0.44** | -3.4 / 0.3 / 4.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4569` (`v3`: 825 · `v4`: 1516 · `v5`: 2228)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,391.69` vs AEMO Baseline `A$1,598,187.32` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,204.60` vs AEMO Baseline `A$1,566,003.50` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,953.98` vs AEMO Baseline `A$54,080.38` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,935,123.30` (`896.0 MWh`) vs AEMO Baseline `A$1,627,418.34` (`790.3 MWh`) (**+307,704.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.10 | 9.79 | -25.3% |
| QLD1 | 11.09 | 8.28 | -25.4% |
| SA1 | 30.36 | 25.20 | -17.0% |
| TAS1 | 19.28 | 13.67 | -29.1% |
| VIC1 | 24.54 | 17.57 | -28.4% |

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
