# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T15:05:00+11:00`
- **Published (Sydney):** `2026-12-13T14:57:12.193113+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `f10cdd3cbe25257e15fa3124a7174ef291bad20ca1ae1d5f9d48fbd1d2262a1e`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.67 | **83.47** | 67.8 / 82.5 / 102.5 | -100.0 MW | -100.0 MW |
| **QLD1** | 64.07 | **78.60** | 64.1 / 77.1 / 98.1 | +0.0 MW | +0.0 MW |
| **SA1** | 229.00 | **158.29** | 62.6 / 144.8 / 302.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.90 | **86.66** | 78.4 / 86.9 / 94.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 87.00 | **88.01** | 75.2 / 88.1 / 100.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1451` (`v3`: 825 · `v4`: 626)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$561,548.07` vs AEMO Baseline `A$458,061.31` (**+103,486.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$550,348.89` vs AEMO Baseline `A$447,463.43` (**+102,885.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,106.57` vs AEMO Baseline `A$17,762.21` (**-1,655.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$547,251.94` (`352.1 MWh`) vs AEMO Baseline `A$433,449.86` (`185.3 MWh`) (**+113,802.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.74 | 11.29 | -17.8% |
| QLD1 | 14.55 | 10.93 | -24.9% |
| SA1 | 27.62 | 19.67 | -28.8% |
| TAS1 | 14.05 | 12.15 | -13.5% |
| VIC1 | 17.63 | 13.97 | -20.7% |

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
