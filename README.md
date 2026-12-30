# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T09:10:00+11:00`
- **Published (Sydney):** `2026-12-31T09:02:24.285858+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `a40251f5dcc4866f227d454f10e55bad123161a713cd617e8af77a8f3e8b333a`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **79.55** | 67.8 / 78.2 / 95.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 59.03 | **58.41** | 50.4 / 58.1 / 67.6 | +0.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-8.82** | -46.4 / -9.9 / 31.1 | +85.0 MW | -100.0 MW |
| **TAS1** | 50.10 | **58.25** | 34.2 / 55.6 / 91.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 27.03 | **7.37** | -7.5 / 7.1 / 23.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6035` (`v3`: 825 · `v4`: 1516 · `v5`: 3694)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,404,610.22` vs AEMO Baseline `A$2,009,061.65` (**+395,548.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,359,680.94` vs AEMO Baseline `A$1,967,095.10` (**+392,585.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,879.66` vs AEMO Baseline `A$69,689.23` (**-8,809.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,427,896.62` (`335.6 MWh`) vs AEMO Baseline `A$2,029,156.37` (`103.9 MWh`) (**+398,740.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.24 | -23.2% |
| QLD1 | 10.95 | 8.13 | -25.7% |
| SA1 | 26.74 | 21.64 | -19.1% |
| TAS1 | 19.76 | 13.58 | -31.2% |
| VIC1 | 23.08 | 16.58 | -28.2% |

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
