# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T14:40:00+11:00`
- **Published (Sydney):** `2026-12-13T14:32:08.806521+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `b8727a62dc511addd884011427dabf79a86d3bd1b6a2900479cb8ed847be0932`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1440.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.84 | **81.78** | 68.6 / 81.9 / 94.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.00 | **72.56** | 63.0 / 72.3 / 83.2 | -100.0 MW | +0.0 MW |
| **SA1** | 103.00 | **96.79** | 67.6 / 98.0 / 121.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 81.07 | **72.15** | 50.2 / 74.1 / 88.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.17 | **77.28** | 57.9 / 78.5 / 92.7 | -100.0 MW | +0.0 MW |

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
