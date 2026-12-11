# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T17:10:00+11:00`
- **Published (Sydney):** `2026-12-11T17:02:19.640198+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `4e37d50a29f25e0be227129571ffefa2d15776241e71f51c1a966e184cba4432`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 159.99 | **160.92** | 135.7 / 161.3 / 185.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 153.62 | **157.60** | 139.0 / 156.8 / 179.0 | +0.0 MW | +0.0 MW |
| **SA1** | 139.99 | **233.08** | 101.2 / 189.7 / 511.4 | +0.0 MW | -100.0 MW |
| **TAS1** | -41.65 | **-18.21** | -43.0 / -18.8 / 8.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-21.03** | -43.1 / -22.3 / 4.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `93`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$26,167.48` vs AEMO Baseline `A$30,122.17` (**-3,954.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$25,153.15` vs AEMO Baseline `A$28,956.58` (**-3,803.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,663.01` vs AEMO Baseline `A$1,698.89` (**-35.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$35,891.53` (`724.0 MWh`) vs AEMO Baseline `A$26,828.99` (`639.6 MWh`) (**+9,062.54**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.13 | 7.90 | -13.4% |
| QLD1 | 13.13 | 9.74 | -25.8% |
| SA1 | 10.69 | 10.07 | -5.8% |
| TAS1 | 20.20 | 13.09 | -35.2% |
| VIC1 | 49.31 | 30.30 | -38.5% |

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
