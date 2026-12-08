# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T05:20:00+11:00`
- **Published (Sydney):** `2026-12-09T05:12:12.650948+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `23a0f210c43a480ddc50e0b63a2babc80b54aaef42357d3e685ff671ea8bf2e7`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **83.73** | 73.9 / 83.3 / 94.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 74.99 | **80.87** | 71.3 / 80.5 / 91.6 | +100.0 MW | +100.0 MW |
| **SA1** | 61.60 | **68.00** | 58.3 / 66.7 / 81.5 | +100.0 MW | +0.0 MW |
| **TAS1** | 52.25 | **54.24** | 47.3 / 53.4 / 64.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 54.68 | **58.81** | 49.4 / 58.0 / 70.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `206`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$36,971.88` vs AEMO Baseline `A$27,172.25` (**+9,799.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$35,501.57` vs AEMO Baseline `A$25,903.67` (**+9,597.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,981.65` vs AEMO Baseline `A$2,259.06` (**-277.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$64,967.35` (`831.9 MWh`) vs AEMO Baseline `A$50,671.04` (`779.2 MWh`) (**+14,296.31**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.98 | 8.00 | -10.9% |
| QLD1 | 7.35 | 6.24 | -15.0% |
| SA1 | 8.59 | 5.58 | -35.1% |
| TAS1 | 18.49 | 11.90 | -35.7% |
| VIC1 | 17.48 | 11.41 | -34.7% |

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
