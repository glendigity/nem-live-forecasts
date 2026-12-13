# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T13:50:00+11:00`
- **Published (Sydney):** `2026-12-13T13:42:07.052692+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `32796846dfd96201d683d9d7e8323a8c764bfffbee173997bdfdbeca8315ae61`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.73 | **75.73** | 62.6 / 75.8 / 89.3 | -100.0 MW | -100.0 MW |
| **QLD1** | 62.60 | **70.20** | 52.6 / 68.5 / 94.2 | -100.0 MW | -100.0 MW |
| **SA1** | 29.96 | **57.79** | 22.4 / 50.6 / 117.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 65.17 | **66.65** | 59.2 / 66.4 / 75.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 66.82 | **70.24** | 55.5 / 70.4 / 84.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1439` (`v3`: 825 · `v4`: 614)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$572,569.55` vs AEMO Baseline `A$467,522.35` (**+105,047.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$561,591.63` vs AEMO Baseline `A$457,091.14` (**+104,500.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,973.31` vs AEMO Baseline `A$17,441.31` (**-1,468.00**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$552,975.45` (`174.0 MWh`) vs AEMO Baseline `A$440,511.71` (`48.4 MWh`) (**+112,463.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 11.29 | -17.9% |
| QLD1 | 14.47 | 10.90 | -24.6% |
| SA1 | 27.53 | 19.73 | -28.3% |
| TAS1 | 14.04 | 12.07 | -14.0% |
| VIC1 | 17.70 | 14.02 | -20.8% |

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
