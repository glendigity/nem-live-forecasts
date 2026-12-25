# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T08:35:00+11:00`
- **Published (Sydney):** `2026-12-26T08:27:16.598101+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `0c6927e8039b751907e0370477b23e91d89c4b0b35ec42b300f0d797c435eea0`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **22.90** | 18.0 / 22.6 / 28.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-7.76** | -11.2 / -7.6 / -4.7 | +0.0 MW | +0.0 MW |
| **SA1** | -2.32 | **7.97** | -2.6 / 6.0 / 25.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.44 | **-10.24** | -19.5 / -10.4 / -0.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-19.49** | -24.4 / -19.5 / -14.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4671` (`v3`: 825 · `v4`: 1516 · `v5`: 2330)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,076.70` vs AEMO Baseline `A$1,610,028.57` (**+321,048.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,315.21` vs AEMO Baseline `A$1,577,394.75` (**+319,920.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,251.00` vs AEMO Baseline `A$54,378.47` (**-6,127.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,944,187.62` (`406.8 MWh`) vs AEMO Baseline `A$1,631,531.92` (`452.7 MWh`) (**+312,655.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.95 | 9.66 | -25.4% |
| QLD1 | 10.99 | 8.19 | -25.5% |
| SA1 | 29.77 | 24.71 | -17.0% |
| TAS1 | 19.28 | 13.55 | -29.7% |
| VIC1 | 24.03 | 17.22 | -28.3% |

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
