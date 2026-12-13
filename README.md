# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T13:35:00+11:00`
- **Published (Sydney):** `2026-12-13T13:27:27.178121+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `405efb507a35fe82f78bbe7b5c465865aefc0395d887f3a465becdc1183698b9`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.11 | **72.94** | 61.7 / 72.8 / 85.2 | -100.0 MW | +0.0 MW |
| **QLD1** | 98.76 | **100.78** | 86.1 / 100.9 / 115.6 | +0.0 MW | +0.0 MW |
| **SA1** | 60.01 | **64.51** | 32.8 / 62.2 / 104.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.82 | **70.70** | 59.2 / 71.4 / 79.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 68.77 | **68.09** | 54.5 / 68.5 / 80.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1433` (`v3`: 825 · `v4`: 608)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$573,792.51` vs AEMO Baseline `A$465,060.91` (**+108,731.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$562,881.26` vs AEMO Baseline `A$454,686.78` (**+108,194.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,897.33` vs AEMO Baseline `A$17,369.06` (**-1,471.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$546,109.58` (`146.0 MWh`) vs AEMO Baseline `A$435,487.45` (`76.8 MWh`) (**+110,622.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.74 | 11.30 | -17.7% |
| QLD1 | 14.44 | 10.88 | -24.7% |
| SA1 | 27.47 | 19.70 | -28.3% |
| TAS1 | 14.06 | 12.10 | -14.0% |
| VIC1 | 17.73 | 14.05 | -20.7% |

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
