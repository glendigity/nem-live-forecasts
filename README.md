# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T15:10:00+11:00`
- **Published (Sydney):** `2026-12-08T15:02:34.406487+11:00` (**`+146s`** before interval start)
- **SHA-256 Digest:** `635a116d902f354c9c2178342cfe6d1666c0dc453c9f16072211cf5509b7bb42`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-1510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -10.50 | **-6.30** | -11.4 / -6.9 / 0.7 | +0.0 MW | -100.0 MW |
| **QLD1** | -7.01 | **-5.62** | -9.4 / -5.9 / -0.9 | -100.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-9.21** | -20.6 / -8.3 / -1.2 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **48.13** | 2.2 / 45.8 / 101.5 | +0.0 MW | +100.0 MW |
| **VIC1** | -9.76 | **-20.94** | -38.1 / -19.6 / -7.6 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `35`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$7,377.03` vs AEMO Baseline `A$4,456.69` (**+2,920.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,997.14` vs AEMO Baseline `A$4,009.19` (**+2,987.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$196.04` vs AEMO Baseline `A$194.34` (**+1.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$7,193.18` (`328.2 MWh`) vs AEMO Baseline `A$4,203.54` (`423.5 MWh`) (**+2,989.64**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.19 | 10.38 | -7.3% |
| QLD1 | 5.80 | 4.81 | -17.1% |
| SA1 | 6.08 | 3.49 | -42.6% |
| TAS1 | 36.92 | 11.50 | -68.8% |
| VIC1 | 24.46 | 7.87 | -67.8% |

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
