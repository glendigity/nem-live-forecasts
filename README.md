# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T01:40:00+11:00`
- **Published (Sydney):** `2026-12-11T01:32:09.009581+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `b39eac93192e99866184c69f0a00897e5955c8b386506f18ee13c62cbb19b5fe`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **159.44** | 143.7 / 159.9 / 174.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **147.23** | 134.9 / 146.7 / 160.9 | +100.0 MW | +0.0 MW |
| **SA1** | 108.92 | **115.16** | 104.1 / 114.1 / 129.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 76.56 | **78.12** | 71.3 / 77.8 / 86.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 87.05 | **93.42** | 81.3 / 92.8 / 107.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `738`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$244,001.09` vs AEMO Baseline `A$192,208.70` (**+51,792.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$238,237.14` vs AEMO Baseline `A$187,392.80` (**+50,844.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,196.83` vs AEMO Baseline `A$6,875.68` (**-678.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,619.50` (`444.3 MWh`) vs AEMO Baseline `A$203,719.65` (`612.8 MWh`) (**+30,899.84**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.92 | 11.47 | -3.8% |
| QLD1 | 12.31 | 10.33 | -16.1% |
| SA1 | 26.55 | 17.03 | -35.9% |
| TAS1 | 12.08 | 9.62 | -20.3% |
| VIC1 | 13.56 | 10.74 | -20.8% |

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
