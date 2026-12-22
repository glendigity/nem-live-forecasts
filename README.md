# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T10:00:00+11:00`
- **Published (Sydney):** `2026-12-23T09:52:50.422916+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `cc48e720af29141325d30af57ef176f909334a274eacbf1564b9fe874a42b406`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 58.20 | **65.49** | 55.4 / 64.3 / 79.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.83 | **52.42** | 45.4 / 51.7 / 62.0 | -100.0 MW | +0.0 MW |
| **SA1** | -9.14 | **-11.02** | -17.5 / -10.7 / -5.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.15 | **32.49** | 1.2 / 29.1 / 75.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 9.20 | **13.16** | 1.1 / 11.3 / 30.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3861` (`v3`: 825 · `v4`: 1516 · `v5`: 1520)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,774.07` vs AEMO Baseline `A$1,543,923.38` (**+285,850.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,530.64` vs AEMO Baseline `A$1,514,940.68` (**+285,589.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,287.93` vs AEMO Baseline `A$50,360.30` (**-6,072.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,836,234.01` (`237.5 MWh`) vs AEMO Baseline `A$1,546,533.35` (`73.0 MWh`) (**+289,700.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.00 | -27.3% |
| QLD1 | 11.82 | 8.79 | -25.7% |
| SA1 | 34.60 | 28.53 | -17.5% |
| TAS1 | 17.69 | 13.88 | -21.5% |
| VIC1 | 26.93 | 19.21 | -28.7% |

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
