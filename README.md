# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T05:25:00+11:00`
- **Published (Sydney):** `2026-12-09T05:17:08.195665+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `4b6c02adec42d923ebf5a200de8bb120a88e7aee1b972d5dc22fc756f283becd`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0525.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.89 | **80.23** | 70.5 / 79.7 / 91.8 | +100.0 MW | +0.0 MW |
| **QLD1** | 70.99 | **77.72** | 68.2 / 77.3 / 88.8 | +100.0 MW | +100.0 MW |
| **SA1** | 51.98 | **63.34** | 51.7 / 61.2 / 81.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 39.82 | **45.49** | 37.3 / 43.4 / 60.7 | +0.0 MW | -100.0 MW |
| **VIC1** | 41.21 | **50.39** | 40.0 / 48.7 / 65.8 | +0.0 MW | +0.0 MW |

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
