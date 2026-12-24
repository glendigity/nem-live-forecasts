# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T10:55:00+11:00`
- **Published (Sydney):** `2026-12-25T10:47:17.380529+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `1c41012f6cbc8546bedf06f1f96f837f1b5a7f5cf39b12d86135c0545b16002f`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 28.95 | **27.69** | 20.3 / 27.5 / 35.9 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.55 | **-9.24** | -13.5 / -9.1 / -5.6 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-32.67** | -58.1 / -29.7 / -16.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -70.52 | **-53.51** | -66.7 / -55.0 / -35.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -66.00 | **-56.14** | -65.6 / -56.9 / -44.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4426` (`v3`: 825 · `v4`: 1516 · `v5`: 2085)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,900,195.89` vs AEMO Baseline `A$1,588,663.36` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,867,491.15` vs AEMO Baseline `A$1,556,947.68` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,921.43` vs AEMO Baseline `A$53,046.63` (**-6,125.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,915,126.00` (`501.5 MWh`) vs AEMO Baseline `A$1,610,016.27` (`392.1 MWh`) (**+305,109.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.17 | 9.78 | -25.7% |
| QLD1 | 11.32 | 8.42 | -25.6% |
| SA1 | 31.15 | 25.81 | -17.1% |
| TAS1 | 19.26 | 13.73 | -28.7% |
| VIC1 | 24.80 | 17.81 | -28.2% |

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
