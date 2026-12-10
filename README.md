# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T19:55:00+11:00`
- **Published (Sydney):** `2026-12-10T19:47:09.437113+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `5a6cead1e2c33aba0a3ace77e159b987d6b47bd7b84fe25a594c48d5ab48289d`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1955.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **177.62** | 158.5 / 176.0 / 202.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 163.63 | **213.62** | 182.6 / 206.8 / 264.7 | +100.0 MW | +0.0 MW |
| **SA1** | 133.52 | **142.55** | 128.1 / 141.6 / 159.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **75.20** | 70.8 / 75.0 / 80.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 128.33 | **132.87** | 113.5 / 133.3 / 150.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `666`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$182,386.84` vs AEMO Baseline `A$157,131.60` (**+25,255.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$177,047.89` vs AEMO Baseline `A$152,515.70` (**+24,532.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$5,734.99` vs AEMO Baseline `A$6,371.09` (**-636.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$239,373.21` (`905.3 MWh`) vs AEMO Baseline `A$205,293.21` (`829.7 MWh`) (**+34,080.00**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.45 | 10.95 | -4.4% |
| QLD1 | 11.36 | 9.42 | -17.1% |
| SA1 | 27.81 | 17.81 | -36.0% |
| TAS1 | 12.41 | 9.77 | -21.3% |
| VIC1 | 13.70 | 10.78 | -21.3% |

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
