# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T14:30:00+11:00`
- **Published (Sydney):** `2026-12-13T14:22:09.459600+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `b2041a592a04151045acfcb957a441519c5f6c29e187b08839e7fc7150cb8516`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.10 | **79.63** | 62.8 / 78.6 / 99.8 | -100.0 MW | -100.0 MW |
| **QLD1** | 56.81 | **76.65** | 57.7 / 75.7 / 98.8 | -100.0 MW | -100.0 MW |
| **SA1** | 63.66 | **71.00** | 44.2 / 70.1 / 100.7 | -100.0 MW | +0.0 MW |
| **TAS1** | 160.20 | **77.46** | 35.8 / 72.6 / 139.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 61.38 | **59.89** | 37.5 / 60.6 / 80.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1445` (`v3`: 825 · `v4`: 620)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$566,912.13` vs AEMO Baseline `A$461,792.03` (**+105,120.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$555,842.53` vs AEMO Baseline `A$451,269.15` (**+104,573.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,056.06` vs AEMO Baseline `A$17,516.99` (**-1,460.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$556,942.64` (`258.5 MWh`) vs AEMO Baseline `A$445,593.28` (`132.9 MWh`) (**+111,349.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.74 | 11.29 | -17.8% |
| QLD1 | 14.52 | 10.92 | -24.8% |
| SA1 | 27.61 | 19.71 | -28.6% |
| TAS1 | 14.02 | 12.06 | -14.0% |
| VIC1 | 17.68 | 14.01 | -20.7% |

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
