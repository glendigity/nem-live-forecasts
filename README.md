# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T07:20:00+11:00`
- **Published (Sydney):** `2026-12-11T07:12:08.455564+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `97c11d1ca45fe65095a92b15d1c6c0f4dfd2a08583d2de59f8b8f7d0d37c110e`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 77.80 | **70.70** | 56.0 / 71.5 / 82.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.67 | **74.12** | 60.9 / 74.5 / 86.0 | +70.0 MW | +100.0 MW |
| **SA1** | 69.91 | **52.37** | 29.7 / 53.7 / 70.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **61.22** | 38.1 / 63.0 / 78.6 | +0.0 MW | +100.0 MW |
| **VIC1** | 69.97 | **54.27** | 30.4 / 55.1 / 75.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `804`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$285,205.88` vs AEMO Baseline `A$228,450.61` (**+56,755.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$278,982.92` vs AEMO Baseline `A$223,134.71` (**+55,848.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,526.64` vs AEMO Baseline `A$7,232.32` (**-705.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$246,926.48` (`30.1 MWh`) vs AEMO Baseline `A$213,389.04` (`287.8 MWh`) (**+33,537.44**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 11.54 | -9.9% |
| QLD1 | 12.98 | 10.51 | -19.0% |
| SA1 | 25.49 | 16.41 | -35.6% |
| TAS1 | 11.91 | 9.54 | -19.9% |
| VIC1 | 13.38 | 10.57 | -21.0% |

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
