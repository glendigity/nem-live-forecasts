# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T19:15:00+11:00`
- **Published (Sydney):** `2026-12-11T19:07:08.259790+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `318cdf7017b8ae5fe3d122321f6e9f7ed59ff355984c287112af74acfb7e5e2f`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **174.07** | 157.9 / 173.2 / 192.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **196.29** | 177.9 / 193.9 / 221.6 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **204.63** | 145.0 / 194.4 / 291.0 | -100.0 MW | -100.0 MW |
| **TAS1** | 76.39 | **91.24** | 73.5 / 88.7 / 116.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 82.68 | **102.26** | 81.5 / 100.4 / 127.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `122`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$35,053.09` vs AEMO Baseline `A$4,251.70` (**+30,801.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$33,657.00` vs AEMO Baseline `A$2,569.45` (**+31,087.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,213.85` vs AEMO Baseline `A$2,220.57` (**-6.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$64,396.36` (`741.6 MWh`) vs AEMO Baseline `A$47,576.60` (`781.6 MWh`) (**+16,819.76**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 10.83 | -11.5% |
| QLD1 | 16.76 | 12.23 | -27.1% |
| SA1 | 23.99 | 19.03 | -20.7% |
| TAS1 | 21.37 | 14.94 | -30.1% |
| VIC1 | 43.69 | 28.33 | -35.2% |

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
