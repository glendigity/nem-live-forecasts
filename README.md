# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T16:55:00+11:00`
- **Published (Sydney):** `2026-12-08T16:47:56.573035+11:00` (**`+124s`** before interval start)
- **SHA-256 Digest:** `52547809b542b91a8d3f90beeccfaba2994914fd70a96a6c6e78387ba90f96de`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -2.87 | **8.85** | -2.3 / 6.1 / 29.4 | -100.0 MW | +0.0 MW |
| **QLD1** | -3.00 | **12.61** | -3.6 / 7.3 / 45.8 | +0.0 MW | -100.0 MW |
| **SA1** | -9.15 | **-7.30** | -15.7 / -7.1 / 0.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -4.03 | **-5.86** | -18.1 / -5.4 / 5.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -3.86 | **-8.87** | -22.1 / -7.5 / 0.2 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `59`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$20,936.79` vs AEMO Baseline `A$15,635.69` (**+5,301.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$20,098.57` vs AEMO Baseline `A$14,825.44` (**+5,273.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$618.54` vs AEMO Baseline `A$614.87` (**+3.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$20,717.11` (`683.9 MWh`) vs AEMO Baseline `A$15,440.31` (`707.8 MWh`) (**+5,276.79**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.51 | 8.65 | +1.6% |
| QLD1 | 4.42 | 4.10 | -7.3% |
| SA1 | 5.01 | 3.48 | -30.6% |
| TAS1 | 39.15 | 21.15 | -46.0% |
| VIC1 | 29.55 | 17.22 | -41.7% |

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
