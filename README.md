# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T15:10:00+11:00`
- **Published (Sydney):** `2026-12-24T15:02:11.718727+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `adace2fc78f8e4edeb45a9788122ec522d928eb9277b52579e8ebe536abcf5f0`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 55.16 | **60.44** | 52.9 / 59.7 / 70.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 50.97 | **54.85** | 48.2 / 54.1 / 63.8 | +0.0 MW | +0.0 MW |
| **SA1** | -15.46 | **-14.18** | -21.9 / -14.5 / -5.6 | +0.0 MW | -100.0 MW |
| **TAS1** | -21.44 | **-34.73** | -49.7 / -33.8 / -22.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-30.24** | -40.9 / -29.2 / -23.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4203` (`v3`: 825 · `v4`: 1516 · `v5`: 1862)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,893.74` vs AEMO Baseline `A$1,565,732.12` (**+292,161.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,826,502.50` vs AEMO Baseline `A$1,535,157.26` (**+291,345.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,922.31` vs AEMO Baseline `A$52,060.79` (**-6,138.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,881,349.45` (`695.1 MWh`) vs AEMO Baseline `A$1,581,656.91` (`356.2 MWh`) (**+299,692.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.49 | 9.95 | -26.3% |
| QLD1 | 11.57 | 8.61 | -25.6% |
| SA1 | 32.51 | 26.90 | -17.2% |
| TAS1 | 19.40 | 13.69 | -29.4% |
| VIC1 | 25.20 | 18.08 | -28.2% |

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
