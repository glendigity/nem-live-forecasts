# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T16:50:00+11:00`
- **Published (Sydney):** `2026-12-11T16:42:08.734100+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `efaba615f56297a1c9e6a97d6d43ee42d831f7c3deb9f2d23602d488cd75f6dd`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.65 | **127.34** | 104.6 / 125.0 / 157.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 105.10 | **142.14** | 111.3 / 139.2 / 182.3 | +0.0 MW | -100.0 MW |
| **SA1** | 153.00 | **190.75** | 88.0 / 181.3 / 325.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 0.06 | **-20.05** | -51.5 / -16.9 / 2.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-15.21** | -38.3 / -13.5 / 3.0 | +0.0 MW | +0.0 MW |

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
