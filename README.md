# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T19:10:00+11:00`
- **Published (Sydney):** `2026-12-09T19:02:10.298516+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `2f75f1599acb55f4ac1ac6b8c1b60fbca0f140c381cf047daf5bcc2251dcf57f`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **123.37** | 112.5 / 122.6 / 137.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 115.90 | **135.60** | 122.9 / 133.7 / 154.6 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **0.07** | -13.1 / -2.7 / 23.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.39 | **-14.21** | -19.2 / -14.9 / -6.5 | -100.0 MW | -100.0 MW |
| **VIC1** | -16.43 | **-14.74** | -19.4 / -14.8 / -9.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `372`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,456.73` vs AEMO Baseline `A$100,947.49` (**+20,509.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,171.62` vs AEMO Baseline `A$98,059.50` (**+20,112.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,315.11` vs AEMO Baseline `A$3,850.47` (**-535.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$143,909.64` (`919.8 MWh`) vs AEMO Baseline `A$116,906.19` (`910.7 MWh`) (**+27,003.45**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.77 | 10.17 | -5.6% |
| QLD1 | 10.68 | 8.51 | -20.3% |
| SA1 | 17.43 | 12.71 | -27.1% |
| TAS1 | 14.54 | 11.40 | -21.6% |
| VIC1 | 15.14 | 11.81 | -22.0% |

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
