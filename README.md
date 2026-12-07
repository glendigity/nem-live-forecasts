# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T10:35:00+11:00`
- **Published (Sydney):** `2026-12-08T10:27:09.727273+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `acc9046c37cd1c335fdfd5b411be1b59a049a39a76d20ff610d92838dc23f0d4`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.21 | **20.93** | 11.6 / 21.1 / 29.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -1.28 | **2.49** | -1.4 / 1.5 / 9.8 | +0.0 MW | +0.0 MW |
| **SA1** | -9.15 | **-7.20** | -13.8 / -7.4 / 0.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 71.71 | **8.03** | -10.8 / 3.7 / 42.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **1.16** | -4.6 / 1.2 / 6.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `20`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$6,445.78` vs AEMO Baseline `A$4,164.40` (**+2,281.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,124.23` vs AEMO Baseline `A$3,747.91` (**+2,376.31**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$5,224.81` (`274.4 MWh`) vs AEMO Baseline `A$2,653.40` (`395.0 MWh`) (**+2,571.41**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.01 | 11.11 | +11.0% |
| QLD1 | 8.59 | 6.50 | -24.3% |
| SA1 | 8.25 | 4.73 | -42.7% |
| TAS1 | 45.17 | 13.18 | -70.8% |
| VIC1 | 9.70 | 3.96 | -59.2% |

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
