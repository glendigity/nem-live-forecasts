# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T05:10:00+11:00`
- **Published (Sydney):** `2026-12-17T05:02:09.605540+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `8f3e1e807f74b3a2e54307ac381acbdc25fc2ac093189fbba340bfedf9e029ea`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.51 | **109.86** | 99.8 / 109.8 / 120.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 97.47 | **104.54** | 95.7 / 104.2 / 114.3 | +0.0 MW | +0.0 MW |
| **SA1** | 90.44 | **95.80** | 83.2 / 95.1 / 110.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 51.34 | **63.08** | 50.4 / 61.0 / 82.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 25.01 | **34.55** | 22.4 / 32.7 / 51.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2140` (`v3`: 825 · `v4`: 1315)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,113,999.22` vs AEMO Baseline `A$901,359.67` (**+212,639.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,098,003.69` vs AEMO Baseline `A$885,163.07` (**+212,840.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,254.85` vs AEMO Baseline `A$30,834.47` (**-4,579.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,117,159.27` (`430.9 MWh`) vs AEMO Baseline `A$928,684.82` (`644.0 MWh`) (**+188,474.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.18 | 11.20 | -30.7% |
| QLD1 | 13.69 | 10.08 | -26.4% |
| SA1 | 48.03 | 40.44 | -15.8% |
| TAS1 | 14.69 | 12.20 | -17.0% |
| VIC1 | 16.84 | 13.46 | -20.1% |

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
