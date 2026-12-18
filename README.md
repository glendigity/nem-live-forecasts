# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T23:10:00+11:00`
- **Published (Sydney):** `2026-12-18T23:02:51.256248+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `c80c84d26be8e46bccf208d4ced6cc9adaeaa73aa3189742feb5028008e54b05`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.53 | **115.34** | 105.3 / 115.5 / 125.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **105.78** | 98.3 / 105.5 / 113.9 | +0.0 MW | +100.0 MW |
| **SA1** | 80.70 | **83.49** | 67.5 / 82.6 / 102.3 | +100.0 MW | +0.0 MW |
| **TAS1** | 72.14 | **66.93** | 54.8 / 67.7 / 76.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 39.58 | **30.13** | 14.7 / 30.0 / 45.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2631` (`v3`: 825 · `v4`: 1516 · `v5`: 290)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,219,869.66` vs AEMO Baseline `A$976,191.34` (**+243,678.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,200,579.84` vs AEMO Baseline `A$956,807.50` (**+243,772.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,342.18` vs AEMO Baseline `A$36,263.67` (**-4,921.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,216,155.18` (`381.2 MWh`) vs AEMO Baseline `A$997,407.89` (`627.8 MWh`) (**+218,747.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.36 | 11.42 | -30.2% |
| QLD1 | 14.47 | 10.55 | -27.1% |
| SA1 | 40.87 | 34.42 | -15.8% |
| TAS1 | 15.43 | 12.04 | -22.0% |
| VIC1 | 15.44 | 12.51 | -19.0% |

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
